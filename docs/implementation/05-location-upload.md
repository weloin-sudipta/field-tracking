# Step 5 — Location Batch Upload API

The app stores filtered GPS points in its local Room database and uploads them in batches. The server validates, filters, de-duplicates, stores them, updates the employee's live position, and raises alerts.

**Prerequisite:** Step 4 done (Sanctum login, `config/tracker.php`).

---

## 5.1 Flow

```
Phone                                              Server (api.)
─────                                              ─────────────
GPS fix → app filters (accuracy, jump, min move)
       → Room table (pending points)
every 3 min (WorkManager, network required):
  oldest 500 pending points  ── POST /locations/batch ──►  validate structure
                                                           filter bad points
                                                           insertOrIgnore (dedupe)
                                                           update employees.last_*
                                                           raise alerts (mock GPS, low battery)
                             ◄── {stored, server_time, tracking} ──
  delete those 500 from Room
  apply new tracking settings
  more pending? → upload next batch
```

---

## 5.2 Request contract

`POST /locations/batch` — `Authorization: Bearer <token>`, `Accept: application/json`, JSON body:

```json
{
  "points": [
    {
      "lat": 22.5726123,
      "lng": 88.3639456,
      "accuracy": 8.5,
      "speed": 11.2,
      "bearing": 274,
      "activity": "vehicle",
      "battery": 76,
      "is_mock": false,
      "recorded_at": 1764835200123
    }
  ]
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `lat`, `lng` | number | ✅ | |
| `accuracy` | number (m) | ✅ | `Location.accuracy` |
| `speed` | number (m/s) | | `Location.speed` if `hasSpeed()` |
| `bearing` | number (0–360) | | `Location.bearing` if `hasBearing()` |
| `activity` | `still` / `walking` / `vehicle` / `unknown` | | From Activity Recognition (`ON_FOOT/WALKING/RUNNING` → walking, `IN_VEHICLE/ON_BICYCLE` → vehicle) |
| `battery` | int 0–100 | | |
| `is_mock` | bool | | `Location.isMock` (API 31+) / `isFromMockProvider` |
| `is_heartbeat` | bool | | Keep-alive fix while still (09 §9.9). Stored for presence/last contact; never adds distance |
| `recorded_at` | int, **epoch milliseconds** | ✅ | Trusted time: `elapsedRealtimeNanos` mapped onto the server-anchored TimeKeeper (09 §9.7); `Location.time` only without an anchor |

Max **500 points** per request. Epoch ms avoids all timezone/format bugs.

### Response `200`

```json
{
  "received": 500,
  "stored": 498,
  "server_time": 1764835380000,
  "tracking": { "interval_moving_sec": 10, "...": "..." }
}
```

`received − stored` = duplicates (retry of an already-saved batch) + points filtered out. Both are fine.

### App response handling

| Response | App action |
|---|---|
| `200` | Delete the uploaded points from Room, apply `tracking` settings, upload next batch if any |
| `422` | Batch is malformed and will never succeed → delete it, log the error (prevents a stuck queue) |
| `401` | Token revoked → stop tracking service, clear token, show login |
| `429`, `5xx`, network error | Keep points, WorkManager retries with backoff |

---

## 5.3 Server rules

| Rule | Action |
|---|---|
| Wrong types / lat-lng out of range / >500 points | `422` whole batch |
| `accuracy` > `max_accuracy_m` (30), or > `max_heartbeat_accuracy_m` (100) for `is_heartbeat` points | Drop point silently (old app versions may not filter) |
| `recorded_at` more than 5 min in future | Drop (phone clock / tampering) |
| `recorded_at` older than `max_backlog_days` (7; raise to 30 if staff work offline for long) | Drop |
| Same `(employee_id, recorded_at)` already stored | Ignored by primary key (`insertOrIgnore`) |
| Mock location | **Stored** with `is_mock = true` (evidence), excluded from distance (Step 6), alert raised |
| Battery < 15% on the newest point, and that point < 15 min old | Alert raised (old backlog points don't alert) |
| Points older than current `last_seen_at` (offline backlog) | Stored, but do **not** move the live position backwards |
| Alerts | Max one per type per employee per hour of **event time** (`occurred_at` = point's `recorded_at`, not upload time). Optional dedupe key (e.g. visit alerts: `visit:{id}`) → once per key |

Range checks filter points instead of failing validation, so one bad point never blocks the phone's upload queue.

Speed-jump filtering needs consecutive points, so it runs when computing distance (Step 6), not here.

---

## 5.4 Alert helper

Add to `app/Models/Employee.php`:

```php
public function raiseAlert(string $type, string $message, array $data = [], ?\DateTimeInterface $at = null, ?string $key = null): void
{
    $at = Carbon::instance($at ?? now()); // event time (a backlog upload must not stamp "now")

    // With $key (e.g. "visit:123"): once ever per key. Without: once per type per hour of event time.
    $recent = $this->alerts()
        ->where('type', $type)
        ->when($key,
            fn ($q) => $q->where('data->key', $key),
            fn ($q) => $q->whereBetween('occurred_at', [$at->copy()->subHour(), $at->copy()->addHour()]))
        ->exists();

    if (! $recent) {
        $this->alerts()->create([
            'type' => $type,
            'message' => $message,
            'data' => ($key ? ['key' => $key] : []) + $data ?: null,
            'occurred_at' => $at,
        ]);
    }
}
```

(`use Illuminate\Support\Carbon;` at the top of the model.)

Push notification to admin on new alert: Alerts step.

---

## 5.5 Controller

`app/Http/Controllers/Api/LocationController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Location;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;

class LocationController extends Controller
{
    public function batch(Request $request)
    {
        $data = $request->validate([
            'points' => ['required', 'array', 'min:1', 'max:500'],
            'points.*.lat' => ['required', 'numeric', 'between:-90,90'],
            'points.*.lng' => ['required', 'numeric', 'between:-180,180'],
            'points.*.accuracy' => ['required', 'numeric', 'min:0'],
            'points.*.speed' => ['nullable', 'numeric', 'min:0'],
            'points.*.bearing' => ['nullable', 'numeric', 'min:0', 'max:360'],
            'points.*.activity' => ['nullable', 'in:still,walking,vehicle,unknown'],
            'points.*.battery' => ['nullable', 'integer', 'between:0,100'],
            'points.*.is_mock' => ['nullable', 'boolean'],
            'points.*.is_heartbeat' => ['nullable', 'boolean'],
            'points.*.recorded_at' => ['required', 'integer'],
        ]);

        $employee = $request->user();
        $now = now();
        $minMs = $now->copy()->subDays(config('tracker.max_backlog_days'))->getTimestampMs();
        $maxMs = $now->copy()->addMinutes(5)->getTimestampMs();
        $maxAccuracy = config('tracker.max_accuracy_m');
        $maxHeartbeatAccuracy = config('tracker.max_heartbeat_accuracy_m');

        $rows = collect($data['points'])
            ->filter(fn ($p) => $p['accuracy'] <= (($p['is_heartbeat'] ?? false) ? $maxHeartbeatAccuracy : $maxAccuracy)
                && $p['recorded_at'] >= $minMs
                && $p['recorded_at'] <= $maxMs)
            ->sortBy('recorded_at')
            ->map(fn ($p) => [
                'employee_id' => $employee->id,
                'lat' => $p['lat'],
                'lng' => $p['lng'],
                'accuracy' => $p['accuracy'],
                'speed' => $p['speed'] ?? null,
                'bearing' => isset($p['bearing']) ? (int) round($p['bearing']) % 360 : null,
                'activity' => $p['activity'] ?? null,
                'battery' => $p['battery'] ?? null,
                'is_mock' => (bool) ($p['is_mock'] ?? false),
                'is_heartbeat' => (bool) ($p['is_heartbeat'] ?? false),
                'recorded_at' => Carbon::createFromTimestampMs($p['recorded_at'])->utc(),
                'received_at' => $now,
            ])
            ->values();

        $stored = $rows->isEmpty() ? 0 : Location::insertOrIgnore($rows->all());

        $last = $rows->last();

        if ($last && (! $employee->last_seen_at || $last['recorded_at']->gt($employee->last_seen_at))) {
            $employee->update([
                'last_lat' => $last['lat'],
                'last_lng' => $last['lng'],
                'last_bearing' => $last['bearing'],
                'last_speed' => $last['speed'],
                'last_battery' => $last['battery'],
                'last_seen_at' => $last['recorded_at'],
            ]);
        }

        if ($mock = $rows->firstWhere('is_mock', true)) {
            $employee->raiseAlert('mock_location', 'Fake GPS app detected', at: $mock['recorded_at']);
        }

        // Only a fresh point says anything about the battery now (an old backlog point doesn't)
        if ($last && $last['battery'] !== null && $last['battery'] < 15
            && $last['recorded_at']->gt($now->copy()->subMinutes(15))) {
            $employee->raiseAlert('low_battery', "Battery at {$last['battery']}%", at: $last['recorded_at']);
        }

        return [
            'received' => count($data['points']),
            'stored' => $stored,
            'server_time' => $now->getTimestampMs(),
            'tracking' => config('tracker'),
        ];
    }
}
```

---

## 5.6 Route

`routes/api.php` — inside the `api.password-changed` group (Step 4):

```php
use App\Http\Controllers\Api\LocationController;

Route::post('/locations/batch', [LocationController::class, 'batch'])->middleware('throttle:60,1');
```

60 requests/minute per user — plenty for normal uploads plus catch-up after being offline (720 points per 2 offline hours = 2 requests).

---

## 5.7 Test

`tests/Feature/ApiLocationTest.php`:

```php
<?php

namespace Tests\Feature;

use App\Models\Alert;
use App\Models\Employee;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Sanctum\Sanctum;
use Tests\TestCase;

class ApiLocationTest extends TestCase
{
    use RefreshDatabase;

    private Employee $employee;

    protected function setUp(): void
    {
        parent::setUp();
        $this->freezeTime();
        $this->employee = Employee::create(['name' => 'A', 'phone' => '9000000001', 'password' => 'x']);
        Sanctum::actingAs($this->employee);
    }

    private function point(array $override = []): array
    {
        return array_merge([
            'lat' => 22.5726, 'lng' => 88.3639, 'accuracy' => 8, 'speed' => 5, 'bearing' => 90,
            'activity' => 'vehicle', 'battery' => 80, 'is_mock' => false,
            'recorded_at' => now()->subMinute()->getTimestampMs(),
        ], $override);
    }

    private function upload(array $points)
    {
        return $this->postJson('http://'.config('app.api_domain').'/locations/batch', ['points' => $points]);
    }

    public function test_stores_points_and_updates_live_position(): void
    {
        $this->upload([
            $this->point(),
            $this->point(['lat' => 22.58, 'recorded_at' => now()->getTimestampMs()]),
        ])->assertOk()->assertJson(['received' => 2, 'stored' => 2]);

        $this->assertEquals(22.58, (float) $this->employee->fresh()->last_lat);
    }

    public function test_duplicate_upload_is_ignored(): void
    {
        $points = [$this->point()];

        $this->upload($points)->assertJson(['stored' => 1]);
        $this->upload($points)->assertOk()->assertJson(['stored' => 0]);
    }

    public function test_bad_points_are_filtered_not_rejected(): void
    {
        $this->upload([
            $this->point(),
            $this->point(['accuracy' => 500, 'recorded_at' => now()->subMinutes(2)->getTimestampMs()]),
            $this->point(['recorded_at' => now()->addHour()->getTimestampMs()]),
            $this->point(['recorded_at' => now()->subDays(30)->getTimestampMs()]),
        ])->assertOk()->assertJson(['received' => 4, 'stored' => 1]);
    }

    public function test_offline_backlog_does_not_move_live_position_back(): void
    {
        $this->upload([$this->point(['lat' => 22.60])]);
        $this->upload([$this->point(['lat' => 22.50, 'recorded_at' => now()->subHour()->getTimestampMs()])]);

        $this->assertEquals(22.60, (float) $this->employee->fresh()->last_lat);
    }

    public function test_mock_location_raises_one_alert_per_hour(): void
    {
        $this->upload([$this->point(['is_mock' => true])]);
        $this->upload([$this->point(['is_mock' => true, 'recorded_at' => now()->getTimestampMs()])]);

        $this->assertEquals(1, Alert::where('type', 'mock_location')->count());
    }

    public function test_low_battery_only_from_fresh_point(): void
    {
        $this->upload([$this->point(['battery' => 5, 'recorded_at' => now()->subMinutes(30)->getTimestampMs()])]);
        $this->assertEquals(0, Alert::where('type', 'low_battery')->count());

        $this->upload([$this->point(['battery' => 5])]);
        $this->assertEquals(1, Alert::where('type', 'low_battery')->count());
    }

    public function test_alert_uses_event_time(): void
    {
        $at = now()->subHours(3);
        $this->upload([$this->point(['is_mock' => true, 'recorded_at' => $at->getTimestampMs()])]);

        $this->assertEquals($at->timestamp, Alert::first()->occurred_at->timestamp);
    }

    public function test_alert_dedupe_key(): void
    {
        $this->employee->raiseAlert('visit_far_from_store', 'Far', key: 'visit:1');
        $this->employee->raiseAlert('visit_far_from_store', 'Far', key: 'visit:1');
        $this->employee->raiseAlert('visit_far_from_store', 'Far', key: 'visit:2');

        $this->assertEquals(2, Alert::where('type', 'visit_far_from_store')->count());
    }

    public function test_malformed_batch_rejected(): void
    {
        $this->upload([['lat' => 'abc']])->assertUnprocessable();
    }
}
```

```bash
php artisan test --filter=ApiLocationTest
```

---

## 5.8 Manual check with curl

```bash
API=http://api.tracker.test:8000
NOW=$(date +%s%3N)

curl -s -X POST $API/locations/batch \
  -H "Authorization: Bearer $TOKEN" -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d "{\"points\":[{\"lat\":22.5726,\"lng\":88.3639,\"accuracy\":8,\"speed\":4,\"bearing\":90,\"activity\":\"vehicle\",\"battery\":70,\"is_mock\":false,\"recorded_at\":$NOW}]}"
```

Run it twice → second response has `"stored":0`.

---

## 5.9 Notes for later steps

- **Android side** (Room table, WorkManager upload worker, chunking, response handling): Android tracking step.
- **Distance, stops, daily summary** from these points: Step 6 (cron).
- **Admin live map** reads `employees.last_*` and colors status by `last_seen_at` age: Step 14.
- **Duty hours** are enforced in the app (tracking service runs only on duty). Server accepts all valid points, so overtime is still recorded.

---

## 5.10 Done when

- [ ] `raiseAlert()` added to `Employee`
- [ ] `LocationController` + route added
- [ ] `php artisan test --filter=ApiLocationTest` passes
- [ ] curl upload works, repeat upload stores 0
- [ ] `employees.last_*` updates after upload
