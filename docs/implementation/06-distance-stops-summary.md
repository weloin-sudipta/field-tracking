# Step 6 — Distance, Stops and Daily Summary (Cron)

Turn raw location points into the numbers the admin sees: total distance, moving time, stops (count, duration, longest, address), max speed, fake-GPS count.

**Prerequisite:** Step 5 done (points arriving in `locations`). Step 3 migration includes the `received_at` index (InnoDB secondary index carries the `(employee_id, recorded_at)` PK, so the incremental query below reads only that index).

---

## 6.1 Flow

```
every 5 min (cron → Laravel scheduler)
│
├── tracker:summarize
│     find employees with points received since last run
│     for each affected employee + local day:
│        load day's points (ordered)
│        DayAnalyzer → jump filter → stop detection → distance/time
│        upsert daily_summaries row
│        replace that day's stops (keep already-fetched addresses,
│          name stops from visit reports, else match customer geofence)
│
└── tracker:geocode
      stops without address:
        at a customer → customer name/address (no API call)
        else → Nominatim reverse geocode, 1 request/second
```

Each run **recomputes the whole day** for affected employees. Idempotent: running it twice gives the same result, late uploads are handled automatically, changing a setting and re-running with `--date` fixes old days.

**Stop IDs are not stable**: every recompute deletes and recreates the day's stops. Anything that refers to a stop (reports, live map, exports, links) must key on `(employee_id, start_at)`, never `stops.id`.

---

## 6.2 Algorithm

### 1. Drop fake GPS and jumps
- `is_mock` points: skipped, counted in `mock_points`.
- Speed between a point and the previous kept point > `max_speed_kmh` (150) → skip point.
- **Recovery:** if 3 points in a row are rejected, the previous kept point was the bad one → remove it and continue from the current point.

### 2. Detect stops (stay-point algorithm)
- Start from point *i*, extend while next points stay within `stop_radius_m` (75 m) of point *i*.
- If that run lasts ≥ `stop_min_minutes` (5) → one stop: center = average position, start/end/duration.
- Otherwise move to *i+1*.

### 3. Distance and time
- **Distance** = sum of point-to-point distances (Haversine), **excluding pairs inside the same stop**. Without this, GPS jitter while standing still adds fake kilometers (±10 m jitter for 1 hour ≈ 7 km).
- **Moving time** = time between consecutive points outside stops, ignoring gaps > 10 min (phone off / no signal = unknown time).
- **Stopped time** = sum of stop durations.
- **Max speed** = highest GPS-reported speed (more accurate than computed speed), capped at `max_speed_kmh`.

### Day boundary
Days are **local days** (`Asia/Kolkata`): 2026-12-04 = `2026-12-03 18:30 UTC` → `2026-12-04 18:29:59 UTC`. A stop crossing midnight is split into two.

---

## 6.3 Config

`config/app.php` — add:

```php
'display_timezone' => env('DISPLAY_TIMEZONE', 'Asia/Kolkata'),
```

Uses `stop_radius_m`, `stop_min_minutes`, `max_speed_kmh` from `config/tracker.php` (Step 4).

---

## 6.4 DayAnalyzer (pure logic, no database)

`app/Tracking/DayAnalyzer.php`:

```php
<?php

namespace App\Tracking;

/**
 * Analyzes one employee's day. No DB, no framework → easy to test.
 *
 * Input points sorted by ts:
 *   ['lat' => float, 'lng' => float, 'speed' => ?float (m/s), 'is_mock' => bool, 'ts' => int (unix seconds)]
 */
class DayAnalyzer
{
    public function __construct(
        private float $maxSpeedKmh = 150,
        private float $stopRadiusM = 75,
        private int $stopMinSec = 300,
        private int $maxGapSec = 600,
    ) {}

    public function analyze(array $points): array
    {
        // 1. Drop mock points and GPS jumps
        $mock = 0;
        $kept = [];
        $rejectStreak = 0;

        foreach ($points as $p) {
            if (! empty($p['is_mock'])) {
                $mock++;
                continue;
            }

            $prev = end($kept);

            // Keep-alive fix (09 §9.9): the phone only sends it when it has NOT moved, and its
            // position may be a 100 m Wi-Fi guess. Re-use the last real position with the new time:
            // stops keep growing, distance adds 0, the jump filter never sees the noisy fix.
            if (! empty($p['is_heartbeat'])) {
                if ($prev && $p['ts'] > $prev['ts']) {
                    $kept[] = ['lat' => $prev['lat'], 'lng' => $prev['lng'], 'speed' => 0.0, 'ts' => $p['ts']];
                }
                continue;
            }

            if ($prev) {
                $dt = $p['ts'] - $prev['ts'];
                if ($dt <= 0) {
                    continue;
                }

                if (self::distance($prev, $p) / $dt * 3.6 > $this->maxSpeedKmh) {
                    if (++$rejectStreak < 3) {
                        continue;
                    }
                    array_pop($kept); // 3 points in a row disagree → previous point was the bad one
                }
            }

            $rejectStreak = 0;
            $kept[] = $p;
        }

        // 2. Stay-point stop detection
        $n = count($kept);
        $stops = [];
        $stopOf = []; // kept index => stop index

        for ($i = 0; $i < $n;) {
            $j = $i + 1;
            while ($j < $n && self::distance($kept[$i], $kept[$j]) <= $this->stopRadiusM) {
                $j++;
            }

            $duration = $kept[$j - 1]['ts'] - $kept[$i]['ts'];

            if ($duration >= $this->stopMinSec) {
                $slice = array_slice($kept, $i, $j - $i);
                $stops[] = [
                    'lat' => array_sum(array_column($slice, 'lat')) / count($slice),
                    'lng' => array_sum(array_column($slice, 'lng')) / count($slice),
                    'start_ts' => $kept[$i]['ts'],
                    'end_ts' => $kept[$j - 1]['ts'],
                    'duration_sec' => $duration,
                ];
                for ($k = $i; $k < $j; $k++) {
                    $stopOf[$k] = count($stops) - 1;
                }
                $i = $j;
            } else {
                $i++;
            }
        }

        // 3. Distance + moving time, skipping jitter inside stops
        $distance = 0.0;
        $moving = 0;

        for ($k = 1; $k < $n; $k++) {
            if (isset($stopOf[$k], $stopOf[$k - 1]) && $stopOf[$k] === $stopOf[$k - 1]) {
                continue;
            }

            $distance += self::distance($kept[$k - 1], $kept[$k]);

            $dt = $kept[$k]['ts'] - $kept[$k - 1]['ts'];
            if ($dt <= $this->maxGapSec) {
                $moving += $dt;
            }
        }

        $maxSpeed = 0.0;
        foreach ($kept as $p) {
            $maxSpeed = max($maxSpeed, min($p['speed'] ?? 0, $this->maxSpeedKmh / 3.6));
        }

        $durations = array_column($stops, 'duration_sec');

        return [
            'distance_m' => (int) round($distance),
            'moving_sec' => $moving,
            'stopped_sec' => array_sum($durations),
            'stop_count' => count($stops),
            'longest_stop_sec' => $durations ? max($durations) : 0,
            'max_speed' => round($maxSpeed, 2),
            'mock_points' => $mock,
            'first_ts' => $n ? $kept[0]['ts'] : null,
            'last_ts' => $n ? $kept[$n - 1]['ts'] : null,
            'stops' => $stops,
        ];
    }

    /** Haversine distance in meters. */
    public static function distance(array $a, array $b): float
    {
        $dLat = deg2rad($b['lat'] - $a['lat']);
        $dLng = deg2rad($b['lng'] - $a['lng']);
        $h = sin($dLat / 2) ** 2
            + cos(deg2rad($a['lat'])) * cos(deg2rad($b['lat'])) * sin($dLng / 2) ** 2;

        return 2 * 6371000 * asin(sqrt($h));
    }
}
```

Performance: ~3,000 points/day → well under 100 ms per employee-day.

---

## 6.5 Summarize command

```bash
php artisan make:command SummarizeTracking
```

`app/Console/Commands/SummarizeTracking.php`:

```php
<?php

namespace App\Console\Commands;

use App\Models\Customer;
use App\Models\DailySummary;
use App\Models\Employee;
use App\Models\Location;
use App\Models\Stop;
use App\Models\Visit;
use App\Tracking\DayAnalyzer;
use Illuminate\Console\Command;
use Illuminate\Support\Arr;
use Illuminate\Support\Carbon;
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;

class SummarizeTracking extends Command
{
    protected $signature = 'tracker:summarize {--date= : Recompute this local date (Y-m-d) for all employees}';

    protected $description = 'Compute distance, stops and daily summaries from location points';

    private ?Collection $customers = null;

    public function handle(): void
    {
        if ($date = $this->option('date')) {
            // Per employee: each exists() uses the (employee_id, recorded_at) PK; a plain
            // whereBetween('recorded_at') across all employees would scan the whole table.
            $range = $this->dayRange($date);
            $count = 0;

            foreach (Employee::pluck('id') as $id) {
                if (Location::where('employee_id', $id)->whereBetween('recorded_at', $range)->exists()) {
                    $this->summarize($id, $date);
                    $count++;
                }
            }
            $this->info("Recomputed {$date} for {$count} employees");

            return;
        }

        $startedAt = now();
        $since = Carbon::createFromTimestamp(
            Cache::get('tracker:summarized_until', now()->subDay()->timestamp) - 60 // 1 min overlap: rows committed while the previous run was querying
        );

        $changed = Location::where('received_at', '>=', $since)
            ->selectRaw('employee_id, MIN(recorded_at) AS first_at, MAX(recorded_at) AS last_at')
            ->groupBy('employee_id')
            ->toBase()
            ->get();

        $tz = config('app.display_timezone');
        $days = []; // "employeeId|Y-m-d" => true

        foreach ($changed as $row) {
            $day = Carbon::parse($row->first_at, 'UTC')->tz($tz)->startOfDay();
            $lastDay = Carbon::parse($row->last_at, 'UTC')->tz($tz)->startOfDay();

            for (; $day->lte($lastDay); $day->addDay()) {
                $days[$row->employee_id.'|'.$day->toDateString()] = true;
            }
        }

        // Visit reports uploaded late (offline) rename stops of an already-summarized day → recompute it
        Visit::where('created_at', '>=', $since)->get(['employee_id', 'started_at'])
            ->each(function (Visit $visit) use (&$days, $tz) {
                $days[$visit->employee_id.'|'.$visit->started_at->copy()->tz($tz)->toDateString()] = true;
            });

        foreach (array_keys($days) as $key) {
            [$employeeId, $date] = explode('|', $key);
            $this->summarize((int) $employeeId, $date);
        }

        Cache::forever('tracker:summarized_until', $startedAt->timestamp);
        $this->info('Summarized '.count($days).' employee-days');
    }

    private function summarize(int $employeeId, string $date): void
    {
        $range = $this->dayRange($date);

        $points = Location::where('employee_id', $employeeId)
            ->whereBetween('recorded_at', $range)
            ->orderBy('recorded_at')
            ->toBase()
            ->get(['lat', 'lng', 'speed', 'is_mock', 'is_heartbeat', 'recorded_at'])
            ->map(fn ($p) => [
                'lat' => (float) $p->lat,
                'lng' => (float) $p->lng,
                'speed' => $p->speed === null ? null : (float) $p->speed,
                'is_mock' => (bool) $p->is_mock,
                'is_heartbeat' => (bool) $p->is_heartbeat,
                'ts' => strtotime($p->recorded_at.' UTC'),
            ])
            ->all();

        $cfg = config('tracker');
        $result = (new DayAnalyzer($cfg['max_speed_kmh'], $cfg['stop_radius_m'], $cfg['stop_min_minutes'] * 60))
            ->analyze($points);

        $at = fn (?int $ts) => $ts ? Carbon::createFromTimestamp($ts, 'UTC') : null;

        DB::transaction(function () use ($employeeId, $date, $range, $result, $at) {
            DailySummary::updateOrCreate(
                ['employee_id' => $employeeId, 'date' => $date],
                Arr::except($result, ['stops', 'first_ts', 'last_ts']) + [
                    'first_at' => $at($result['first_ts']),
                    'last_at' => $at($result['last_ts']),
                ],
            );

            // Replace the day's stops (new ids every run), keeping addresses already fetched for the same place
            $old = Stop::where('employee_id', $employeeId)->whereBetween('start_at', $range)->get();
            Stop::whereKey($old->modelKeys())->delete();

            // Visit reports of the day name their stops (Step 8)
            $visits = Visit::where('employee_id', $employeeId)
                ->whereBetween('started_at', [$range[0]->copy()->subHour(), $range[1]])
                ->get(['id', 'customer_id', 'started_at', 'submitted_at']);

            foreach ($result['stops'] as $s) {
                $previous = $old->first(fn ($o) => DayAnalyzer::distance(
                    ['lat' => (float) $o->lat, 'lng' => (float) $o->lng], $s) < 50);

                // A visit started or submitted during the stop (±5 min) → this stop is that visit
                $visit = $visits->first(function ($v) use ($s) {
                    foreach ([$v->started_at, $v->submitted_at] as $t) {
                        if ($t->timestamp >= $s['start_ts'] - 300 && $t->timestamp <= $s['end_ts'] + 300) {
                            return true;
                        }
                    }

                    return false;
                });

                $customer = $visit
                    ? (object) ['id' => $visit->customer_id]
                    : $this->customers()->first(fn ($c) => DayAnalyzer::distance(
                        ['lat' => (float) $c->lat, 'lng' => (float) $c->lng], $s) <= $c->radius_m);

                Stop::create([
                    'employee_id' => $employeeId,
                    'lat' => $s['lat'],
                    'lng' => $s['lng'],
                    'start_at' => $at($s['start_ts']),
                    'end_at' => $at($s['end_ts']),
                    'duration_sec' => $s['duration_sec'],
                    'customer_id' => $customer?->id,
                    'visit_id' => $visit?->id,
                    'address' => $visit ? null : $previous?->address, // visit stops get the store name from tracker:geocode
                ]);
            }
        });
    }

    /** Local day → [UTC start, UTC end] */
    private function dayRange(string $date): array
    {
        $start = Carbon::parse($date, config('app.display_timezone'))->startOfDay();

        return [$start->copy()->utc(), $start->copy()->endOfDay()->utc()];
    }

    private function customers(): Collection
    {
        return $this->customers ??= Customer::where('is_active', true)
            ->whereNotNull('lat')
            ->get(['id', 'lat', 'lng', 'radius_m']);
    }
}
```

> `ponytail:` customer matching is a linear scan per stop. Fine for a few thousand customers; add a lat/lng bounding-box query if the customer list grows past ~10k.

---

## 6.6 Geocode command

```bash
php artisan make:command GeocodeStops
```

`app/Console/Commands/GeocodeStops.php`:

```php
<?php

namespace App\Console\Commands;

use App\Models\Customer;
use App\Models\Stop;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Str;

class GeocodeStops extends Command
{
    protected $signature = 'tracker:geocode {--limit=50}';

    protected $description = 'Fill stop addresses (customer name or reverse geocode) and empty store addresses';

    public function handle(): void
    {
        $budget = (int) $this->option('limit'); // max Nominatim calls per run

        // 1. Stops
        $stops = Stop::whereNull('address')->with('customer')->orderBy('start_at')->limit($budget)->get();

        foreach ($stops as $stop) {
            if ($stop->customer) {
                $stop->update(['address' => Str::limit(
                    trim($stop->customer->name.', '.$stop->customer->address, ', '), 250, '')]);
                continue;
            }

            if ($budget-- <= 0) {
                return; // out of budget → rest next run
            }
            $json = $this->reverse($stop->lat, $stop->lng);
            if ($json === null) {
                return; // failed → retry next run
            }
            $stop->update(['address' => Str::limit($json['display_name'] ?? 'Unknown location', 250, '')]);
        }

        // 2. Stores created offline without an address (phone couldn't look it up)
        $customers = Customer::whereNull('address')->whereNotNull('lat')->limit(max($budget, 0))->get();

        foreach ($customers as $customer) {
            $json = $this->reverse($customer->lat, $customer->lng);
            if ($json === null) {
                return;
            }
            $parts = $json['address'] ?? [];
            $customer->update([
                'address' => Str::limit($json['display_name'] ?? '', 250, ''),   // '' = looked up, nothing found
                'city' => $customer->city ?? ($parts['city'] ?? $parts['town'] ?? $parts['village'] ?? null),
                'pincode' => $customer->pincode ?? ($parts['postcode'] ?? null),
            ]);
        }
    }

    /** Nominatim reverse geocode; null on failure. Sleeps 1 s (usage policy: max 1 request/second). */
    private function reverse($lat, $lng): ?array
    {
        $response = Http::timeout(10)
            ->withHeaders(['User-Agent' => config('app.name').' ('.config('mail.from.address').')'])
            ->get('https://nominatim.openstreetmap.org/reverse', [
                'lat' => $lat,
                'lon' => $lng,
                'format' => 'jsonv2',
                'zoom' => 18,
                'addressdetails' => 1,
                'accept-language' => 'en',
            ]);

        sleep(1);

        if ($response->failed()) {
            $this->warn("Nominatim HTTP {$response->status()}, retry next run");

            return null;
        }

        return $response->json() ?? [];
    }
}
```

Nominatim policy: identify the app in `User-Agent` (app name + contact email from `MAIL_FROM_ADDRESS`), max 1 request/second, no bulk geocoding. Max 50 calls per run (stops first, then stores created offline without an address) = under 1 minute.

---

## 6.7 Schedule

`routes/console.php`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('model:prune')->daily()->withoutOverlapping(10);
Schedule::command('tracker:summarize')->everyFiveMinutes()->withoutOverlapping(10)
    ->thenPingIf(filled(config('services.healthchecks.summarize')), (string) config('services.healthchecks.summarize')); // dead-scheduler alert, see 17 §17.10 Monitoring
Schedule::command('tracker:geocode')->everyFiveMinutes()->withoutOverlapping(10)->runInBackground(); // ~1 req/s Nominatim: don't delay alerts / auto check-out (11.7, 12.7)
```

`withoutOverlapping(10)`: the lock expires after 10 minutes, so a run killed by the host (no `finally`) doesn't block the command for the default 24 h.

Hosting cron (same line as Steps 2 and 17): `* * * * * cd ~/tracker/current && php artisan schedule:run >> /dev/null 2>&1`

Admin numbers are therefore at most ~5 minutes behind. The live map position itself is real-time (`employees.last_*`).

---

## 6.8 Tests

### Unit — `tests/Unit/DayAnalyzerTest.php`

```php
<?php

namespace Tests\Unit;

use App\Tracking\DayAnalyzer;
use PHPUnit\Framework\TestCase;

class DayAnalyzerTest extends TestCase
{
    private const LAT = 22.57;

    /** Point $x m east and $y m north of a fixed origin at second $t. */
    private function p(float $x, int $t, float $y = 0, float $speed = 3.33, bool $mock = false): array
    {
        return [
            'lat' => self::LAT + $y / 111320,
            'lng' => 88.36 + $x / (111320 * cos(deg2rad(self::LAT))),
            'speed' => $speed,
            'is_mock' => $mock,
            'ts' => $t,
        ];
    }

    /** Drive 1 km (5 min) → stop 10 min with ±10 m GPS jitter → drive 1 km (5 min). */
    private function route(): array
    {
        $points = [];
        for ($t = 0; $t <= 300; $t += 10) {
            $points[] = $this->p($t / 300 * 1000, $t);
        }
        for ($t = 310; $t <= 910; $t += 10) {
            $points[] = $this->p(1000, $t, ($t / 10) % 2 ? 10 : -10, 0);
        }
        for ($t = 920; $t <= 1220; $t += 10) {
            $points[] = $this->p(1000 + ($t - 910) / 310 * 1000, $t);
        }

        return $points;
    }

    private function sorted(array $points): array
    {
        usort($points, fn ($a, $b) => $a['ts'] <=> $b['ts']);

        return $points;
    }

    public function test_heartbeat_points_extend_stop_but_add_no_distance(): void
    {
        $t = 1_700_000_000;
        $pts = [['lat' => 22.5726, 'lng' => 88.3639, 'ts' => $t]];
        for ($m = 2; $m <= 10; $m += 2) { // 10 min still: only keep-alives, each ~80 m off (Wi-Fi fix)
            $pts[] = ['lat' => 22.5733, 'lng' => 88.3639, 'is_heartbeat' => true, 'ts' => $t + $m * 60];
        }

        $r = (new DayAnalyzer(150, 75, 300))->analyze($pts);

        $this->assertCount(1, $r['stops']);
        $this->assertSame(600, $r['stops'][0]['duration_sec']);
        $this->assertSame(0, $r['distance_m']);
    }

    public function test_distance_excludes_stop_jitter(): void
    {
        $r = (new DayAnalyzer)->analyze($this->route());

        // ~2 km driven minus the ~67 m absorbed into the stop; jitter (~1.2 km) not counted
        $this->assertEqualsWithDelta(1935, $r['distance_m'], 30);
        $this->assertSame(1, $r['stop_count']);
        $this->assertEqualsWithDelta(630, $r['longest_stop_sec'], 30);
        $this->assertSame($r['longest_stop_sec'], $r['stopped_sec']);
        $this->assertEqualsWithDelta(590, $r['moving_sec'], 30);
        $this->assertEqualsWithDelta(3.33, $r['max_speed'], 0.01);
    }

    public function test_jump_and_mock_points_ignored(): void
    {
        $points = $this->route();
        $points[] = $this->p(1000, 605, 5000, 0);                 // GPS jump 5 km away
        $points[] = $this->p(1000, 607, 8000, 0, mock: true);     // fake GPS

        $r = (new DayAnalyzer)->analyze($this->sorted($points));

        $this->assertEqualsWithDelta(1935, $r['distance_m'], 30);
        $this->assertSame(1, $r['stop_count']);
        $this->assertSame(1, $r['mock_points']);
    }

    public function test_recovers_when_first_point_is_bad(): void
    {
        $points = $this->route();
        $points[] = $this->p(0, -10, 5000); // bad first fix 5 km away

        $r = (new DayAnalyzer)->analyze($this->sorted($points));

        // bad point dropped after 3 rejections; first 2 good points (~67 m) lost
        $this->assertEqualsWithDelta(1868, $r['distance_m'], 30);
    }

    public function test_empty_day(): void
    {
        $r = (new DayAnalyzer)->analyze([]);

        $this->assertSame(0, $r['distance_m']);
        $this->assertNull($r['first_ts']);
    }
}
```

### Feature — `tests/Feature/SummarizeTrackingTest.php`

```php
<?php

namespace Tests\Feature;

use App\Models\Customer;
use App\Models\DailySummary;
use App\Models\Employee;
use App\Models\Location;
use App\Models\Stop;
use App\Models\Visit;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Str;
use Tests\TestCase;

class SummarizeTrackingTest extends TestCase
{
    use RefreshDatabase;

    /** $minutes of points every 10 s at one place, starting at local time $from. */
    private function stay(Employee $employee, string $from, int $minutes, array $extra = []): void
    {
        $start = Carbon::parse($from, 'Asia/Kolkata')->utc();
        $rows = [];
        for ($sec = 0; $sec <= $minutes * 60; $sec += 10) {
            $rows[] = $extra + [
                'employee_id' => $employee->id, 'lat' => 22.57, 'lng' => 88.36, 'accuracy' => 5,
                'is_mock' => false, 'recorded_at' => $start->copy()->addSeconds($sec), 'received_at' => now(),
            ];
        }
        Location::insert($rows);
    }

    public function test_stop_crossing_midnight_is_split(): void
    {
        $employee = Employee::create(['name' => 'A', 'phone' => '9000000001', 'password' => 'x']);
        $this->stay($employee, '2026-12-01 23:50', 20);

        $this->artisan('tracker:summarize')->assertSuccessful();

        $this->assertEquals(2, Stop::count());
        $this->assertEquals(['2026-12-01', '2026-12-02'], DailySummary::orderBy('date')->pluck('date')->all());
        $this->assertTrue(Stop::orderBy('start_at')->first()->end_at->lte(Carbon::parse('2026-12-02', 'Asia/Kolkata')));
    }

    public function test_late_visit_names_stop_on_next_incremental_run(): void
    {
        $this->freezeTime();
        $employee = Employee::create(['name' => 'A', 'phone' => '9000000001', 'password' => 'x']);
        $this->stay($employee, '2026-12-01 10:00', 15, ['received_at' => now()->subMinutes(10)]); // not re-picked by run 2
        $this->artisan('tracker:summarize')->assertSuccessful();
        $this->assertNull(Stop::sole()->visit_id);

        $this->travel(5)->minutes();
        $store = Customer::create(['name' => 'S', 'phone' => '9800000001']);
        $visit = Visit::create([
            'uuid' => (string) Str::uuid(), 'employee_id' => $employee->id, 'customer_id' => $store->id,
            'outcome' => 'follow_up', 'lat' => 22.57, 'lng' => 88.36,
            'started_at' => Carbon::parse('2026-12-01 10:05', 'Asia/Kolkata'),
            'submitted_at' => Carbon::parse('2026-12-01 10:10', 'Asia/Kolkata'),
        ]);
        $this->artisan('tracker:summarize')->assertSuccessful(); // no new points, only the visit

        $this->assertSame($visit->id, Stop::sole()->visit_id);
        $this->assertSame($store->id, Stop::sole()->customer_id);
    }

    public function test_incremental_cursor_overlap_catches_rows_committed_during_previous_run(): void
    {
        $this->freezeTime();
        $employee = Employee::create(['name' => 'A', 'phone' => '9000000001', 'password' => 'x']);
        $this->artisan('tracker:summarize')->assertSuccessful(); // cursor = now

        // Row committed 30 s before the cursor, after the previous run's query
        $this->stay($employee, '2026-12-01 10:00', 10, ['received_at' => now()->subSeconds(30)]);
        $this->travel(5)->minutes();
        $this->artisan('tracker:summarize')->assertSuccessful();

        $this->assertEquals(1, DailySummary::where('date', '2026-12-01')->count());
    }

    public function test_builds_summary_and_stops_idempotently(): void
    {
        $employee = Employee::create(['name' => 'A', 'phone' => '9000000001', 'password' => 'x']);
        $start = Carbon::parse('2026-12-01 10:00', 'Asia/Kolkata')->utc();
        $row = fn (float $lng, int $sec) => [
            'employee_id' => $employee->id, 'lat' => 22.57, 'lng' => $lng, 'accuracy' => 5,
            'is_mock' => false, 'recorded_at' => $start->copy()->addSeconds($sec), 'received_at' => now(),
        ];

        $rows = [];
        for ($i = 0; $i <= 60; $i++) {
            $rows[] = $row(88.36, $i * 10);                       // 10 min at one place
        }
        for ($i = 1; $i <= 30; $i++) {
            $rows[] = $row(88.36 + $i * 0.000325, 600 + $i * 10); // drive east ~1 km
        }
        Location::insert($rows);

        $this->artisan('tracker:summarize', ['--date' => '2026-12-01'])->assertSuccessful();
        Stop::sole()->update(['address' => 'Kolkata']);
        $this->artisan('tracker:summarize', ['--date' => '2026-12-01'])->assertSuccessful();

        $summary = DailySummary::sole();
        $this->assertEquals(1, $summary->stop_count);
        $this->assertEqualsWithDelta(935, $summary->distance_m, 30); // 1 km minus ~67 m inside stop radius
        $this->assertSame('Kolkata', Stop::sole()->address);          // address kept on recompute
    }
}
```

```bash
php artisan test --filter='DayAnalyzerTest|SummarizeTrackingTest'
```

---

## 6.9 Manual check

```bash
php artisan tracker:summarize                       # incremental (what cron runs)
php artisan tracker:summarize --date=2026-12-04     # recompute one day for everyone
php artisan tracker:geocode --limit=5
php artisan tinker --execute="dump(App\Models\DailySummary::latest()->first()?->toArray());"
php artisan schedule:list
```

---

## 6.10 Tuning

| Symptom | Adjust in `config/tracker.php` | Then |
|---|---|---|
| Stops split into several short ones | raise `stop_radius_m` (75 → 100) | `--date` recompute |
| Short halts (traffic signal) counted as stops | raise `stop_min_minutes` (5 → 8) | `--date` recompute |
| Real highway driving rejected as jumps | raise `max_speed_kmh` | `--date` recompute |
| Distance too high from noisy points | lower `max_accuracy_m` (app + server) | applies to new uploads |

---

## 6.11 Done when

- [ ] `display_timezone` added to `config/app.php`
- [ ] `DayAnalyzer`, `tracker:summarize`, `tracker:geocode` created
- [ ] A visit uploaded late (after its day was summarized) still names its stop on the next run
- [ ] Both scheduled every 5 minutes with `withoutOverlapping(10)`; host cron is `cd ~/tracker/current && php artisan schedule:run`
- [ ] Nothing stores or links `stops.id` (key on `employee_id` + `start_at`)
- [ ] Unit + feature tests pass
- [ ] After uploading a real day's points, `daily_summaries` and `stops` look right on a map check
