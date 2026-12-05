# Step 14 — Admin Live Map + Route Playback

The main screen for managers, on the admin website: every field employee on a Google map with their status (moving / stopped / offline / on break / off duty), red badges for alerts, a searchable list beside the map, and for a selected employee their route for the day with stops, visits and **route playback** (time slider, 1×/2×/4×). Refreshes every 30 s, no page reload.

Implements PLAN §3 "Tracking" + §8 "Map design" and design `03-map.md` (adapted from phone screens to the web panel; admin = web PWA only, Step 13).

**Prerequisites:** Steps 3–12. `employees.last_*` (Step 5), stops + daily summaries (Step 6), attendance (Step 11), alerts (Step 12). Google Cloud: **Maps JavaScript API** key + vector **Map ID** (Step 1.3).

---

## 14.1 Decisions

| Topic | Choice | Why |
|---|---|---|
| Page | One Filament page `LiveMap` (`/map`), second in the menu, right below **Dashboard**, which stays the panel's landing page | Every page open is a billed Google map load; a map as landing page would bill every login and every PWA launch |
| Map | Google Maps JavaScript API, vector map with **Map ID**, `AdvancedMarkerElement` | PLAN §1: best India road data; Map ID is required by `AdvancedMarkerElement`. HTML markers = avatar + status ring in plain CSS |
| Data | Livewire methods `positions()`, `dayRoute()`, `customers()` called from JavaScript (`$wire`), `#[Renderless]` | No extra API routes, panel login + permissions apply as-is |
| Refresh | Poll `positions()` every **30 s**, paused while the tab is hidden; the selected employee's route every **3 min** | PLAN §1: no WebSockets on shared hosting. Polls are not map loads (no Google cost); a background tab costs nothing |
| Status | Computed **on the server** (`App\Tracking\LiveStatus`), page only draws it | Design A4: one source of truth, testable |
| Moving vs stopped | `last_speed ≥ 1 m/s` (3.6 km/h) | Last GPS speed is good enough for a 30 s map; the stop name/duration comes from Step 6 stops |
| Freshness | Age of the last point: ≤ 5 min fresh, 5–15 delayed, > 15 stale → **No location**. **Offline** only means Step 12's rule (active `offline` alert: no contact from the phone for 30 min) | Design 03-map §3.2. One meaning of "offline" across map, alerts and bell. Stationary phones still send a point every 2 min (Step 9), so a quiet phone means a real problem |
| Route | Same jump filter as the distance (Step 6 `DayAnalyzer`), fake-GPS points never drawn | The line matches the kilometres shown |
| Playback | Ghost marker moves along the route, **1× = 5 min of the day per second** (8-hour day ≈ 1.5 min at 1×) | Real-time replay is useless; 4× gives a 25-second overview |
| Clustering, animation | None in v1: static markers (jump to the new point each poll), no clustering, no glide / heading arrow / tilt / follow mode | ≤ 100 employees fit on screen as dots below zoom 13. See 14.8 |
| Who can open it | Roles with **Daily summaries → view** (Super Admin, Manager, HR in the Step 7 matrix); the policy comes from `DailySummaryResource` (14.7) | Same people who already see tracking numbers. Change in the Roles page |
| Not on the map | Everyone off duty: not checked in, checked out, or the day closed at midnight. No marker and no last position, even from earlier today | Privacy: tracking data is for duty time only. They stay in the list as "Not checked in" / "Off duty" |
| Fallback | **Key / Map ID empty** (no Google billing yet): Google is never loaded, panel "Map not set up yet", list, tiles, filters, details keep working. **Google fails** (bad key, quota): panel "Map unavailable", same behaviour | Design 03-map §10: never a blank screen. Only the map drawing depends on Google; tracking, attendance, alerts, reports and the Android app never do. Add the key later in `.env` + `php artisan optimize`, nothing else changes. MapLibre + OpenFreeMap swap if a card is never available (PLAN §1) |

---

## 14.2 Config

`.env`:

```dotenv
GOOGLE_MAPS_JS_KEY=AIza...        # Maps JavaScript API, HTTP referrer restricted to https://admin.example.com/* (+ local admin.tracker.test:8000/*)
GOOGLE_MAPS_MAP_ID=abc123...      # Google Cloud → Map Management → JavaScript, Vector
```

Both are **optional**. Leave them empty until Google billing is set up: the page then shows "Map not set up yet" in the map area and everything else on the page (and in the whole app) works.

`config/services.php`, add:

```php
'google_maps' => [
    'js_key' => env('GOOGLE_MAPS_JS_KEY'),
    'map_id' => env('GOOGLE_MAPS_MAP_ID'),
],
```

`config/tracker.php` (Step 4), add:

```php
'map' => [
    'poll_sec' => 30,
    'fresh_min' => 5,           // design 03-map §3.2
    'offline_min' => 15,
    'moving_speed_ms' => 1.0,   // ≥ 3.6 km/h = moving
    'gap_min' => 10,            // route: dashed line across gaps longer than this
],
```

Map style (Google Cloud → Map Styles): one light style for the Map ID (muted colours, POI clutter hidden, PLAN §8.10). Same map in Filament dark mode (only the panel and marker colours change).

The key is visible in the page source; that's normal for Maps JS. The **referrer restriction** is what protects it. Also set a daily quota cap in Google Cloud (Maps JavaScript API → Quotas → map loads per day) so a leaked key can't cost money. Size it from expected opens: managers × opens per day × ~1.5 (reloads), e.g. 5 × 20 × 1.5 = 150/day. The free Dynamic Maps allowance is ~10,000 loads a month (≈ 330 a day), so a cap around 300/day stays free with headroom; raise it only if the "Map unavailable" panel shows up in normal use.

---

## 14.3 Small change to Step 6: reusable jump filter

The route must use the same cleaned points as the distance. Move step 1 of `DayAnalyzer::analyze()` into its own public method.

`app/Tracking/DayAnalyzer.php`. **Replace** the block `// 1. Drop mock points and GPS jumps` … `}` (up to the end of the first `foreach`) with:

```php
        // 1. Drop mock points and GPS jumps
        $mock = count(array_filter($points, fn ($p) => ! empty($p['is_mock'])));
        $kept = $this->clean($points);
```

and add the method:

```php
    /** Points without fake GPS and speed jumps (also used to draw the admin route, Step 14). */
    public function clean(array $points): array
    {
        $kept = [];
        $rejectStreak = 0;

        foreach ($points as $p) {
            if (! empty($p['is_mock'])) {
                continue;
            }

            $prev = end($kept);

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

        return $kept;
    }
```

Same logic, just moved. `DayAnalyzerTest` (Step 6) must still pass unchanged.

---

## 14.4 Live status (server)

`app/Tracking/LiveStatus.php`:

```php
<?php

namespace App\Tracking;

use DateTimeImmutable;
use DateTimeInterface;
use DateTimeZone;

/**
 * Map status of one employee right now (design 03-map §3, §9).
 *
 * status: moving | stopped | offline | no_location | waiting | on_break | off_duty
 * fresh:  fresh | delayed | stale | null (not working → not tracked)
 * badge:  highest critical alert type, or null
 */
final class LiveStatus
{
    /** Red badge = the Critical alerts of Step 12.1 (fake GPS today + active state ones), highest first (design 03-map §9). */
    public const BADGE = ['mock_location', 'permission_removed', 'gps_off', 'tracking_stopped'];

    /**
     * @param  ?object  $punch  last attendance record today (->type, ->at) or null
     * @param  ?DateTimeInterface  $lastSeen  time of the last point, only if it is from today
     * @param  array<string, DateTimeInterface>  $alerts  active alert type => since
     * @param  ?object  $stop  current Step 6 stop (->start_at, ->address) or null
     * @param  array{fresh_min:int, offline_min:int, moving_speed_ms:float}  $cfg
     */
    public static function of(
        ?object $punch, ?DateTimeInterface $lastSeen, ?float $speed, array $alerts, ?object $stop,
        DateTimeInterface $now, array $cfg, string $tz,
    ): array {
        $zone = new DateTimeZone($tz);
        $hm = fn (DateTimeInterface $t) => DateTimeImmutable::createFromInterface($t)->setTimezone($zone)->format('H:i');
        $min = fn (DateTimeInterface $t) => intdiv(max(0, $now->getTimestamp() - $t->getTimestamp()), 60);

        $out = ['status' => 'off_duty', 'fresh' => null, 'label' => '', 'badge' => null, 'alert' => null,
            'age_min' => $lastSeen ? $min($lastSeen) : null];

        $type = $punch?->type;

        // Not working: tracking is off on purpose, so no freshness, no alert badge and no position (privacy)
        if ($type === null || $type === 'out') {
            $out['label'] = $type === 'out' || $lastSeen !== null ? 'Off duty' : 'Not checked in';
            $out['age_min'] = null;

            return $out;
        }

        foreach (self::BADGE as $b) {
            if (isset($alerts[$b])) {
                $out['badge'] = $b;
                $out['alert'] = config("alerts.types.$b.0", $b).($b === 'mock_location' ? ' · ' : ' · since ').$hm($alerts[$b]);
                break;
            }
        }

        if ($type === 'break_start') {
            $out['status'] = 'on_break';
            $out['label'] = 'On break · '.$min($punch->at).' min';

            return $out;
        }

        // Working (in / break_end). Age counts from the last point, or from the punch if there is none since
        $ref = $lastSeen && $lastSeen > $punch->at ? $lastSeen : $punch->at;
        $age = $min($ref);
        $out['fresh'] = $age <= $cfg['fresh_min'] ? 'fresh' : ($age <= $cfg['offline_min'] ? 'delayed' : 'stale');

        if (isset($alerts['offline'])) {                // Step 12 rule: no contact from the phone for 30 min
            $out['status'] = 'offline';
            $out['label'] = 'Offline · since '.$hm($alerts['offline']);
        } elseif ($out['fresh'] === 'stale') {          // phone may be in contact, but no new point
            $out['status'] = 'no_location';
            $out['label'] = $lastSeen
                ? 'No location · last point '.$min($lastSeen).' min ago'
                : 'No location since '.$hm($punch->at);
        } elseif (! $lastSeen) {
            $out['status'] = 'waiting';
            $out['label'] = 'Checked in · waiting for location';
        } elseif (($speed ?? 0) >= $cfg['moving_speed_ms']) {
            $out['status'] = 'moving';
            $out['label'] = 'Moving · '.round($speed * 3.6).' km/h';
        } else {
            $out['status'] = 'stopped';
            $out['label'] = 'Stopped'.($stop
                ? ' · '.$min($stop->start_at).' min'.($stop->address ? ' at '.$stop->address : '')
                : '');
        }

        // Speed and stop time are only true for fresh data (design 03-map §3.2)
        if ($out['fresh'] === 'delayed' && $out['status'] !== 'offline') {
            $out['label'] = "Delayed · last update {$age} min ago";
        }

        return $out;
    }
}
```

---

## 14.5 Page (server)

`app/Filament/Pages/LiveMap.php`:

```php
<?php

namespace App\Filament\Pages;

use App\Models\Alert;
use App\Models\Attendance;
use App\Models\Customer;
use App\Models\DailySummary;
use App\Models\Employee;
use App\Models\Location;
use App\Models\Stop;
use App\Models\Visit;
use App\Tracking\DayAnalyzer;
use App\Tracking\LiveStatus;
use BackedEnum;
use Filament\Pages\Page;
use Filament\Support\Enums\Width;
use Illuminate\Support\Carbon;
use Livewire\Attributes\Renderless;

class LiveMap extends Page
{
    protected string $view = 'filament.pages.live-map';

    protected static string|BackedEnum|null $navigationIcon = 'heroicon-o-map';

    protected static ?string $navigationLabel = 'Live map';

    protected static ?string $title = 'Live map';

    protected static ?string $slug = 'map';

    protected static ?int $navigationSort = -1;     // right below Dashboard, which stays the landing page (14.1)

    protected Width|string|null $maxContentWidth = Width::Full;

    public static function canAccess(): bool
    {
        // Same people who see tracking numbers (Step 7 matrix: Daily summaries → view)
        return auth()->user()?->can('viewAny', DailySummary::class) ?? false;
    }

    public function mapConfig(): array
    {
        $tz = config('app.display_timezone');
        $office = config('attendance.office');

        return [
            'key' => config('services.google_maps.js_key'),
            'mapId' => config('services.google_maps.map_id'),
            'center' => $office ? ['lat' => $office['lat'], 'lng' => $office['lng']] : ['lat' => 22.0, 'lng' => 79.0],
            'zoom' => $office ? 12 : 5,
            'pollSec' => config('tracker.map.poll_sec'),
            'gapSec' => config('tracker.map.gap_min') * 60,
            'tz' => $tz,
            'today' => now($tz)->toDateString(),
        ];
    }

    /** Everyone's current status. Called by the map every poll_sec. */
    #[Renderless]
    public function positions(): array
    {
        abort_unless(static::canAccess(), 403);

        $tz = config('app.display_timezone');
        $now = now();
        $today = $now->copy()->tz($tz);
        $dayStart = $today->copy()->startOfDay()->utc();
        $cfg = config('tracker.map');

        $punches = Attendance::where('at', '>=', $dayStart)->orderBy('at')->orderBy('id')->get()->groupBy('employee_id');

        $stateTypes = collect(config('alerts.types'))->filter(fn ($t) => $t[2])->keys();
        $alerts = Alert::where(fn ($q) => $q->whereNull('resolved_at')->whereIn('type', $stateTypes))
            ->orWhere(fn ($q) => $q->where('type', 'mock_location')->where('occurred_at', '>=', $dayStart))
            ->orderBy('occurred_at')
            ->get(['employee_id', 'type', 'occurred_at'])
            ->groupBy('employee_id');

        $stops = Stop::where('start_at', '>=', $dayStart)->orderBy('start_at')->get()->keyBy('employee_id'); // keeps the latest
        $summaries = DailySummary::where('date', $today->toDateString())->get()->keyBy('employee_id');
        $visits = Visit::where('started_at', '>=', $dayStart)
            ->groupBy('employee_id')->selectRaw('employee_id, COUNT(*) AS n')->pluck('n', 'employee_id');

        $employees = Employee::where('is_active', true)->orderBy('name')->get()
            ->map(function (Employee $e) use ($punches, $alerts, $stops, $summaries, $visits, $dayStart, $now, $cfg, $tz) {
                $lastSeen = $e->last_seen_at?->gte($dayStart) ? $e->last_seen_at : null;

                // Stops are recomputed every 5 min (Step 6): "current" = still running at the last point, with lag
                $stop = $stops->get($e->id);
                $stop = $stop && $lastSeen && $stop->end_at->gte($lastSeen->copy()->subMinutes(10)) ? $stop : null;

                $summary = $summaries->get($e->id);
                $words = preg_split('/\s+/', trim($e->name));

                $status = LiveStatus::of(
                    punch: $punches->get($e->id)?->last(),
                    lastSeen: $lastSeen,
                    speed: $e->last_speed,
                    alerts: $alerts->get($e->id, collect())->mapWithKeys(fn (Alert $a) => [$a->type => $a->occurred_at])->all(),
                    stop: $stop,
                    now: $now,
                    cfg: $cfg,
                    tz: $tz,
                );
                $show = $lastSeen && $status['status'] !== 'off_duty';   // off duty: list row only, no marker (privacy)

                return $status + [
                    'id' => $e->id,
                    'name' => $e->name,
                    'initials' => mb_strtoupper(mb_substr($words[0], 0, 1).(count($words) > 1 ? mb_substr(end($words), 0, 1) : '')),
                    'color' => $e->color,
                    'phone' => $e->phone,
                    'lat' => $show ? (float) $e->last_lat : null,
                    'lng' => $show ? (float) $e->last_lng : null,
                    'battery' => $e->last_battery,
                    'km' => round(($summary?->distance_m ?? 0) / 1000, 1),
                    'stops' => $summary?->stop_count ?? 0,
                    'visits' => (int) ($visits[$e->id] ?? 0),
                ];
            });

        return ['at' => $today->format('H:i'), 'employees' => $employees->values()->all()];
    }

    /** One employee's route for a local date: cleaned points, stops, visits, day totals. */
    #[Renderless]
    public function dayRoute(int $employeeId, string $date): array
    {
        abort_unless(static::canAccess(), 403);
        abort_unless(preg_match('/^\d{4}-\d{2}-\d{2}$/', $date) === 1, 422);

        $tz = config('app.display_timezone');
        $from = Carbon::parse($date, $tz)->startOfDay()->utc();
        $to = $from->copy()->addDay();
        $hm = fn ($t) => $t->copy()->tz($tz)->format('H:i');

        $raw = Location::where('employee_id', $employeeId)
            ->where('recorded_at', '>=', $from)->where('recorded_at', '<', $to)
            ->orderBy('recorded_at')
            ->toBase()
            ->get(['lat', 'lng', 'accuracy', 'is_mock', 'recorded_at'])
            ->map(fn ($p) => [
                'lat' => (float) $p->lat,
                'lng' => (float) $p->lng,
                'accuracy' => (float) $p->accuracy,
                'is_mock' => (bool) $p->is_mock,
                'ts' => strtotime($p->recorded_at.' UTC'),
            ])
            ->all();

        $points = (new DayAnalyzer(config('tracker.max_speed_kmh')))->clean($raw);   // same filter as distance (Step 6)

        $stops = Stop::where('employee_id', $employeeId)
            ->where('start_at', '>=', $from)->where('start_at', '<', $to)
            ->orderBy('start_at')->get();
        $longest = $stops->max('duration_sec');

        $visits = Visit::with('customer:id,name')->where('employee_id', $employeeId)
            ->where('started_at', '>=', $from)->where('started_at', '<', $to)
            ->orderBy('started_at')->get();

        $summary = DailySummary::where('employee_id', $employeeId)->where('date', $date)->first();

        return [
            'points' => array_map(fn ($p) => [$p['lat'], $p['lng'], $p['ts'], $p['accuracy']], $points),
            'stops' => $stops->map(fn (Stop $s) => [
                'lat' => (float) $s->lat,
                'lng' => (float) $s->lng,
                'from' => $hm($s->start_at),
                'to' => $hm($s->end_at),
                'min' => intdiv($s->duration_sec, 60),
                'place' => $s->address,
                'longest' => $s->duration_sec === $longest,
            ])->all(),
            'visits' => $visits->map(fn (Visit $v) => [
                'lat' => (float) $v->lat,
                'lng' => (float) $v->lng,
                'store' => $v->customer->name,
                'at' => $hm($v->submitted_at),
                'outcome' => $v->outcome,
            ])->all(),
            'summary' => [
                'km' => round(($summary?->distance_m ?? 0) / 1000, 1),
                'stops' => $stops->count(),
                'visits' => $visits->count(),
            ],
        ];
    }

    /** Store pins (layer "Customers"). Loaded once. */
    #[Renderless]
    public function customers(): array
    {
        abort_unless(static::canAccess(), 403);

        return Customer::where('is_active', true)->whereNotNull('lat')
            ->get(['name', 'lat', 'lng'])
            ->map(fn (Customer $c) => [$c->name, (float) $c->lat, (float) $c->lng])
            ->all();
    }
}
```

> Filament v3: `protected static string $view`, `protected static ?string $navigationIcon`, `protected ?string $maxContentWidth = 'full'` (or `MaxWidth::Full`).

> `ponytail:` `positions()` is 6 queries for all employees, every 30 s per open map tab. Fine for hundreds of employees and a few managers. `customers()` draws every store as a marker. Add clustering (14.8) if it passes ~1,000.

`DailySummary` must have a policy for `canAccess()`. Shield generates it with the **Distance & time** resource (`DailySummaryResource`, 14.7). Build that resource first (it's small), then `php artisan shield:generate --all` + `db:seed --class=RoleSeeder`.

---

## 14.6 Page (browser)

`resources/views/filament/pages/live-map.blade.php`. One file: styles, script, markup. Keep it plain (no build step). Every `@` in this file is a Blade directive, so the JavaScript avoids `@`.

```blade
<x-filament-panels::page>
@php($cfg = $this->mapConfig())

<style>
    .lm { --moving:#16A36A; --stopped:#D99A32; --offline:#718096; --alert:#DC2626; --off:#9CA3AF; --sel:#7C3AED;
          --t-moving:#0F7A4F; --t-stopped:#8A5A0F; --t-offline:#4A5568; --t-off:#4B5563; --casing:#FFFFFF; --gap:#9CA3AF;
          display:grid; grid-template-columns:1fr 360px; gap:1rem; }
    .dark .lm { --moving:#34D399; --stopped:#F2B95A; --offline:#A0AEC0; --alert:#F87171; --off:#6B7280; --sel:#C4B5FD;
          --t-moving:#34D399; --t-stopped:#F2B95A; --t-offline:#A0AEC0; --t-off:#9CA3AF; --casing:#0F1115; --gap:#6B7280; }
    .lm-map-wrap { position:relative; height:calc(100vh - 11rem); min-height:420px; border-radius:.75rem; overflow:hidden; }
    .lm-map { position:absolute; inset:0; background:#e5e7eb; }
    .lm-side { height:calc(100vh - 11rem); min-height:420px; overflow:auto; display:flex; flex-direction:column; gap:.75rem; }
    @media (max-width: 1023px) { .lm { grid-template-columns:1fr; } .lm-map-wrap { height:60vh; } .lm-side { height:auto; } }

    .lm-pill { position:absolute; left:10px; bottom:28px; padding:4px 12px; border-radius:999px; font-size:12px;
               background:rgba(255,255,255,.9); color:#374151; box-shadow:0 1px 3px rgba(0,0,0,.2); }
    .dark .lm-pill { background:rgba(24,27,33,.9); color:#E5E7EB; }
    .lm-pill.warn { background:#FEF3C7; color:#92400E; }
    .lm-fit { position:absolute; right:10px; top:60px; width:40px; height:40px; border-radius:2px; background:#fff;
              box-shadow:0 1px 4px rgba(0,0,0,.3); color:#374151; display:grid; place-items:center; }
    .lm-failed { position:absolute; inset:0; display:grid; place-items:center; text-align:center; padding:1rem; background:#F3F4F6; color:#374151; }

    /* Employee marker: 46px = 36 avatar + 2 white separator + 3 status ring (design 03-map §4.1).
       AdvancedMarker anchors at the bottom → translateY(50%) puts the centre on the point. */
    .lm-mk { --ring:var(--offline); position:relative; width:46px; height:46px; transform:translateY(50%); cursor:pointer; }
    .lm-mk.sel { transform:translateY(50%) scale(1.22); }
    .lm-av { position:absolute; inset:3px; border-radius:50%; background:var(--id); color:#fff; border:2px solid #fff;
             outline:3px solid var(--ring); display:grid; place-items:center; font:600 13px/1 system-ui, sans-serif; }
    .lm-moving { --ring:var(--moving); }  .lm-stopped { --ring:var(--stopped); }  .lm-offline, .lm-no_location { --ring:var(--offline); }
    .lm-offline .lm-av, .lm-no_location .lm-av { outline-style:dashed; filter:saturate(.4); }
    .lm-off_duty, .lm-on_break { opacity:.5; }
    .lm-off_duty .lm-av, .lm-on_break .lm-av { outline:1.5px solid var(--off); }
    .lm-mk.sel .lm-av { box-shadow:0 0 0 6px var(--sel), 0 0 0 14px rgba(167,139,250,.3); }
    .lm-badge { display:none; position:absolute; right:-2px; top:-2px; width:14px; height:14px; border-radius:50%;
                border:1.5px solid #fff; color:#fff; font:700 9px/11px system-ui; text-align:center; }
    .lm-mk.alert .lm-badge { display:block; background:var(--alert); }
    .lm-mk.delayed:not(.alert) .lm-badge { display:block; top:auto; bottom:-2px; background:#D97706; }
    .lm-name { display:none; position:absolute; top:100%; left:50%; transform:translate(-50%, 6px); white-space:nowrap;
               max-width:14ch; overflow:hidden; text-overflow:ellipsis; padding:2px 8px; border-radius:999px;
               background:rgba(255,255,255,.9); color:#111827; font:500 11px/16px system-ui; }
    .lm-z-high .lm-name, .lm-mk.sel .lm-name { display:block; }
    /* Zoom < 13: 14px status dot */
    .lm-z-low .lm-mk:not(.sel) { width:14px; height:14px; }
    .lm-z-low .lm-mk:not(.sel) .lm-av { inset:0; font-size:0; background:var(--ring); outline:none; }
    .lm-z-low .lm-mk:not(.sel) :is(.lm-badge, .lm-name) { display:none; }

    .lm-stop { transform:translateY(50%); width:24px; height:24px; border-radius:50%; background:var(--stopped); color:#3D2A06;
               border:2px solid #fff; display:grid; place-items:center; font:700 11px/1 system-ui; }
    .lm-stop.longest { outline:2px solid var(--sel); }
    .lm-visit { transform:translateY(50%); width:28px; height:28px; border-radius:50%; background:#fff; color:#374151;
                border:1.5px solid #9CA3AF; display:grid; place-items:center; }
    .lm-start { transform:translateY(50%); width:14px; height:14px; border-radius:50%; border:3px solid var(--id); background:#fff; }
    .lm-ghost { transform:translateY(50%); width:18px; height:18px; border-radius:50%; background:var(--id); border:3px solid #fff;
                box-shadow:0 0 0 2px var(--sel); }
    .lm-shop { transform:translateY(50%); width:10px; height:10px; border-radius:2px; background:#6B7280; border:1.5px solid #fff; }

    .lm-t-moving { color:var(--t-moving); } .lm-t-stopped { color:var(--t-stopped); } .lm-t-offline, .lm-t-no_location { color:var(--t-offline); }
    .lm-t-alert { color:var(--alert); } .lm-t-off_duty, .lm-t-on_break, .lm-t-waiting { color:var(--t-off); }
    .lm-chip { padding:2px 10px; border-radius:999px; font-size:12px; border:1px solid rgba(127,127,127,.3); }
    .lm-chip.on { background:var(--sel); border-color:var(--sel); color:#fff; }
    .lm-row { display:flex; gap:.75rem; align-items:center; width:100%; padding:.5rem; border-radius:.5rem; text-align:left; }
    .lm-row:hover { background:rgba(127,127,127,.1); }
    .lm-ava { flex:none; width:36px; height:36px; border-radius:50%; display:grid; place-items:center; color:#fff; font:600 13px/1 system-ui; }
    .lm-tile { flex:1; padding:.5rem; border-radius:.5rem; background:rgba(127,127,127,.08); text-align:center; }
    .lm-tile b { display:block; font-size:1.125rem; font-variant-numeric:tabular-nums; }
</style>

<script>
// Google calls these globals
window.lmMapsReady = new Promise((resolve) => { window.lmInitMaps = resolve; });
window.gm_authFailure = () => window.dispatchEvent(new Event('lm-map-failed'));

function liveMap(cfg) {
    // Google objects live here, outside Alpine's reactive proxies
    let map, AME, traffic, accCircle, ghost;
    let fitted = false, okAt = 0, pts = [], timers = [], routeAt = 0, onVisibility;
    const markers = new Map(), routeLayer = [], shopMarkers = [];
    const PLAY_SEC_PER_SEC = 300;        // 1× = 5 min of the day per second
    const ROUTE_EVERY_MS = 180000;       // live route of the selected employee: every 3 min, not every poll
    const fmt = new Intl.DateTimeFormat('en-GB', { timeZone: cfg.tz, hour: '2-digit', minute: '2-digit' });
    const esc = (s) => String(s ?? '').replace(/[&<>"']/g, (c) => '&#' + c.charCodeAt(0) + ';');
    const el = (cls, html = '', style = '') => { const d = document.createElement('div'); d.className = cls; d.innerHTML = html; d.style.cssText = style; return d; };
    const SHOP = '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 10v10h16V10M3 10l2-6h14l2 6zM10 20v-5h4v5"/></svg>';

    return {
        rows: [], at: null, now: Date.now(), notSetUp: !cfg.key || !cfg.mapId, failed: !cfg.key || !cfg.mapId,
        q: '', filter: 'all', sel: null, date: cfg.today, route: null,
        play: { on: false, t: 0, speed: 1 },
        layers: { customers: false, traffic: false },
        today: cfg.today,

        async init() {
            window.addEventListener('lm-map-failed', () => (this.failed = true));
            await this.refresh();                                    // the list works even without the map
            this.startPolling();
            // Hidden tab (other tab, phone screen off): no polling at all; back → refresh at once
            onVisibility = () => { if (document.hidden) this.stopPolling(); else { this.refresh(); this.startPolling(); } };
            document.addEventListener('visibilitychange', onVisibility);
            if (this.failed) return;

            await window.lmMapsReady;
            ({ AdvancedMarkerElement: AME } = await google.maps.importLibrary('marker'));
            const { Map } = await google.maps.importLibrary('maps');

            map = new Map(this.$refs.map, {
                mapId: cfg.mapId, center: cfg.center, zoom: cfg.zoom,
                streetViewControl: false, clickableIcons: false, gestureHandling: 'greedy',
            });
            traffic = new google.maps.TrafficLayer();
            accCircle = new google.maps.Circle({ strokeColor: '#7C3AED', strokeOpacity: .4, strokeWeight: 1, fillColor: '#7C3AED', fillOpacity: .1, clickable: false });

            map.addListener('zoom_changed', () => this.zoomClasses());
            map.addListener('click', () => this.deselect());
            this.zoomClasses();
            this.draw();
        },

        destroy() {                                                  // Alpine: page left (also SPA navigation)
            this.stopPolling();
            document.removeEventListener('visibilitychange', onVisibility);
        },

        // ---------- data ----------
        startPolling() {
            this.stopPolling();
            timers = [setInterval(() => this.refresh(), cfg.pollSec * 1000), setInterval(() => (this.now = Date.now()), 10000)];
        },
        stopPolling() { timers.forEach(clearInterval); timers = []; },
        async refresh() {
            try {
                const s = await this.$wire.positions();
                this.rows = s.employees; this.at = s.at; okAt = Date.now();
            } catch (e) { return; }                                  // pill turns orange (stale)
            this.draw();
            if (map && !fitted && this.rows.some((e) => e.lat != null)) { this.fitAll(); fitted = true; }
            if (this.sel && this.date === cfg.today && !this.play.on && Date.now() - routeAt >= ROUTE_EVERY_MS) this.loadRoute(false);
        },
        stale() { return okAt && this.now - okAt > 2 * cfg.pollSec * 1000; },
        pill() { return this.stale() ? `Couldn't refresh · showing data from ${this.at}` : `Updated ${this.at ?? '…'} · every ${cfg.pollSec} s`; },

        cur() { return this.rows.find((e) => e.id === this.sel); },
        kind(e) { return e.badge ? 'alert' : (['off_duty', 'on_break', 'waiting'].includes(e.status) ? 'off' : e.status === 'no_location' ? 'offline' : e.status); },
        counts() {
            const c = { all: this.rows.length, moving: 0, stopped: 0, offline: 0, alert: 0, off: 0 };
            this.rows.forEach((e) => c[this.kind(e)]++);
            return c;
        },
        list() {
            const q = this.q.trim().toLowerCase();
            return this.rows.filter((e) => (!q || e.name.toLowerCase().includes(q)) && (this.filter === 'all' || this.kind(e) === this.filter));
        },
        onDuty() { return this.rows.some((e) => !['off_duty'].includes(e.status)); },

        // ---------- markers ----------
        draw() {
            if (!map) return;
            const visible = new Set(this.list().map((e) => e.id));
            if (this.sel) visible.add(this.sel);
            for (const e of this.rows) {
                let m = markers.get(e.id);
                if (e.lat == null || !visible.has(e.id)) { if (m) { m.map = null; markers.delete(e.id); } continue; }
                if (!m) {
                    m = new AME({ map, content: el('lm-mk'), title: e.name });
                    m.addListener('click', () => this.select(e.id));
                    markers.set(e.id, m);
                }
                m.position = { lat: e.lat, lng: e.lng };              // static: jumps to the new point each poll
                this.paint(m, e);
            }
            for (const [id, m] of markers) if (!this.rows.some((e) => e.id === id)) { m.map = null; markers.delete(id); }

            const e = this.cur(), acc = this.route?.accuracy;
            const show = e?.lat != null && acc && this.date === cfg.today && map.getZoom() >= 15;
            accCircle.setMap(show ? map : null);
            if (show) { accCircle.setCenter({ lat: e.lat, lng: e.lng }); accCircle.setRadius(acc); }
        },
        paint(m, e) {
            const d = m.content, selected = e.id === this.sel;
            d.className = `lm-mk lm-${e.status} ${e.fresh ?? ''}` + (e.badge ? ' alert' : '') + (selected ? ' sel' : '');
            d.style.setProperty('--id', e.color);
            d.innerHTML = `<b class="lm-av">${esc(e.initials)}</b><i class="lm-badge">${e.badge ? '!' : '…'}</i><span class="lm-name">${esc(e.name)}</span>`;
            m.zIndex = selected ? 9999 : (e.status === 'off_duty' ? 1 : 10);
        },
        zoomClasses() {
            const z = map.getZoom();
            this.$refs.map.classList.toggle('lm-z-low', z < 13);
            this.$refs.map.classList.toggle('lm-z-high', z >= 15);
            this.draw();
        },
        fitAll() {
            const on = this.rows.filter((e) => e.lat != null && e.status !== 'off_duty');
            const list = on.length ? on : this.rows.filter((e) => e.lat != null);
            if (!map || !list.length) return;
            const b = new google.maps.LatLngBounds();
            list.forEach((e) => b.extend({ lat: e.lat, lng: e.lng }));
            map.fitBounds(b, 60);
            if (list.length === 1) map.setZoom(16);
        },

        // ---------- selection + route ----------
        select(id) {
            this.sel = id; this.date = cfg.today; this.stopPlay();
            const e = this.cur();
            if (map && e?.lat != null) {
                map.setZoom(Math.max(map.getZoom(), 16));
                map.panTo({ lat: e.lat, lng: e.lng });
            }
            this.draw();
            this.loadRoute(false);
        },
        deselect() {
            if (!this.sel) return;
            this.sel = null; this.route = null; this.stopPlay(); this.clearRoute();
            this.draw();
        },
        async loadRoute(fit) {
            const id = this.sel, date = this.date;
            routeAt = Date.now();
            const r = await this.$wire.dayRoute(id, date);
            if (this.sel !== id || this.date !== date) return;      // user moved on meanwhile
            pts = r.points;
            const n = pts.length;
            this.route = { stops: r.stops, visits: r.visits, summary: r.summary,
                from: n ? pts[0][2] : 0, to: n ? pts[n - 1][2] : 0, accuracy: n ? pts[n - 1][3] : null };
            if (!this.play.on) this.play.t = this.route.to;
            if (map) { this.drawRoute(r); this.draw(); }
            if (map && fit && n) {
                const b = new google.maps.LatLngBounds();
                pts.forEach((p) => b.extend({ lat: p[0], lng: p[1] }));
                map.fitBounds(b, 60);
            }
        },
        changeDate() { this.stopPlay(); this.loadRoute(true); },
        clearRoute() {
            routeLayer.forEach((o) => (o.setMap ? o.setMap(null) : (o.map = null)));
            routeLayer.length = 0;
            if (ghost) ghost.map = null;
        },
        drawRoute(r) {
            this.clearRoute();
            const color = this.cur()?.color ?? '#2563EB';
            const ll = (p) => ({ lat: p[0], lng: p[1] });
            const line = (path) => {
                if (path.length < 2) return;
                routeLayer.push(new google.maps.Polyline({ map, path, strokeColor: getComputedStyle(this.$root).getPropertyValue('--casing'), strokeWeight: 7, zIndex: 1 }));
                routeLayer.push(new google.maps.Polyline({ map, path, strokeColor: color, strokeWeight: 5, zIndex: 2,
                    icons: [{ icon: { path: google.maps.SymbolPath.FORWARD_OPEN_ARROW, scale: 1.6, strokeColor: '#fff', strokeWeight: 1.5 }, repeat: '100px' }] }));
            };
            const gap = (a, b) => routeLayer.push(new google.maps.Polyline({ map, path: [ll(a), ll(b)], strokeOpacity: 0, zIndex: 1,
                icons: [{ icon: { path: 'M 0,-1 0,1', strokeOpacity: 1, strokeColor: getComputedStyle(this.$root).getPropertyValue('--gap'), scale: 3 }, offset: '0', repeat: '12px' }] }));

            // Solid segments, dashed straight line across data gaps (design 03-map §6)
            let seg = pts.length ? [ll(pts[0])] : [];
            for (let i = 1; i < pts.length; i++) {
                if (pts[i][2] - pts[i - 1][2] > cfg.gapSec) { line(seg); gap(pts[i - 1], pts[i]); seg = []; }
                seg.push(ll(pts[i]));
            }
            line(seg);

            const pin = (pos, content, title, z) => routeLayer.push(new AME({ map, position: pos, content, title, zIndex: z }));
            if (pts.length) pin(ll(pts[0]), el('lm-start', '', `--id:${color}`), 'Start · ' + fmt.format(pts[0][2] * 1000), 3);
            r.stops.forEach((s, i) => pin({ lat: s.lat, lng: s.lng }, el('lm-stop' + (s.longest ? ' longest' : ''), String(i + 1)),
                `${i + 1} · ${s.from}–${s.to} · ${s.min} min${s.place ? ' · ' + s.place : ''}`, 4));
            r.visits.forEach((v) => pin({ lat: v.lat, lng: v.lng }, el('lm-visit', SHOP), `${v.store} · ${v.at} · ${v.outcome}`, 5));
        },

        // ---------- playback ----------
        togglePlay() {
            if (this.play.on) return this.stopPlay();
            if (!pts.length) return;
            if (this.play.t >= this.route.to) this.play.t = this.route.from;
            this.play.on = true;
            let last = performance.now();
            const tick = (now) => {
                if (!this.play.on) return;
                this.play.t = Math.min(this.route.to, this.play.t + (now - last) / 1000 * PLAY_SEC_PER_SEC * this.play.speed);
                last = now;
                this.moveGhost();
                if (this.play.t >= this.route.to) { this.play.on = false; return; }
                requestAnimationFrame(tick);
            };
            requestAnimationFrame(tick);
        },
        stopPlay() { this.play.on = false; },
        moveGhost() {
            if (!map || !pts.length) return;
            const t = this.play.t;
            let lo = 0, hi = pts.length - 1;                         // last point at or before t
            while (lo < hi) { const mid = (lo + hi + 1) >> 1; if (pts[mid][2] <= t) lo = mid; else hi = mid - 1; }
            const a = pts[lo], b = pts[Math.min(lo + 1, pts.length - 1)];
            const k = b[2] > a[2] && b[2] - a[2] <= cfg.gapSec ? Math.min(1, Math.max(0, (t - a[2]) / (b[2] - a[2]))) : 0;
            const pos = { lat: a[0] + (b[0] - a[0]) * k, lng: a[1] + (b[1] - a[1]) * k };
            if (!ghost) ghost = new AME({ content: el('lm-ghost'), zIndex: 9000 });
            ghost.content.style.setProperty('--id', this.cur()?.color ?? '#2563EB');
            ghost.position = pos; ghost.map = map;
        },
        clock(ts) { return ts ? fmt.format(ts * 1000) : '–'; },

        // ---------- layers ----------
        async toggleCustomers() {
            if (!map) return;
            if (!shopMarkers.length && this.layers.customers) {
                (await this.$wire.customers()).forEach(([name, lat, lng]) =>
                    shopMarkers.push(new AME({ position: { lat, lng }, content: el('lm-shop'), title: name, zIndex: 0 })));
            }
            shopMarkers.forEach((m) => (m.map = this.layers.customers ? map : null));
        },
        toggleTraffic() { traffic?.setMap(this.layers.traffic ? map : null); },
    };
}
</script>

@if ($cfg['key'] && $cfg['mapId'])
    <script async
        src="https://maps.googleapis.com/maps/api/js?key={{ urlencode($cfg['key']) }}&v=weekly&loading=async&callback=lmInitMaps"
        onerror="window.dispatchEvent(new Event('lm-map-failed'))"></script>
@endif

<div class="lm" x-data="liveMap(@js($cfg))" wire:ignore>
    {{-- Map --}}
    <div class="lm-map-wrap">
        <div x-ref="map" class="lm-map"></div>
        <button type="button" class="lm-fit" x-show="!failed" x-on:click="fitAll()" title="Fit all employees" aria-label="Fit all employees">
            <x-filament::icon icon="heroicon-o-arrows-pointing-out" class="h-5 w-5" />
        </button>
        <div class="lm-pill" :class="stale() && 'warn'" x-text="pill()"></div>
        <div class="lm-failed" x-show="failed" x-cloak>
            <div x-show="notSetUp"><b>Map not set up yet</b><br>The Google Maps key is not added. Only the map drawing is off: the team list, statuses, routes in reports, attendance and tracking all work normally.</div>
            <div x-show="!notSetUp"><b>Map unavailable</b><br>Google Maps could not load (key or quota). The list beside it still updates; tracking is not affected.</div>
        </div>
    </div>

    {{-- Side pane --}}
    <aside class="lm-side">
        {{-- Team list --}}
        <template x-if="!sel">
            <div class="flex flex-col gap-3">
                <x-filament::input.wrapper prefix-icon="heroicon-o-magnifying-glass">
                    <x-filament::input type="search" x-model="q" x-on:input="draw()" placeholder="Search employee" />
                </x-filament::input.wrapper>

                <div class="flex flex-wrap gap-2">
                    <template x-for="[k, label] in [['all','All'],['moving','Moving'],['stopped','Stopped'],['offline','Offline / no location'],['alert','Alerts'],['off','Off duty / break']]" :key="k">
                        <button type="button" class="lm-chip" :class="filter === k && 'on'" x-on:click="filter = k; draw()"
                                x-text="`${label} ${counts()[k]}`"></button>
                    </template>
                </div>

                <p class="text-sm text-gray-500" x-show="rows.length && !onDuty() && filter === 'all'">No one is on duty right now.</p>
                <p class="text-sm text-gray-500" x-show="rows.length && !list().length">
                    No employees match. <button type="button" class="underline" x-on:click="filter = 'all'; q = ''; draw()">Clear filter</button>
                </p>

                <div>
                    <template x-for="e in list()" :key="e.id">
                        <button type="button" class="lm-row" x-on:click="select(e.id)">
                            <span class="lm-ava" :style="`background:${e.color}`" x-text="e.initials"></span>
                            <span class="min-w-0">
                                <span class="block truncate font-medium" x-text="e.name"></span>
                                <span class="block truncate text-sm" :class="'lm-t-' + (e.badge ? 'alert' : e.status)" x-text="e.alert ?? e.label"></span>
                            </span>
                        </button>
                    </template>
                </div>

                <div class="flex flex-wrap gap-4 border-t pt-3 text-sm dark:border-white/10" x-show="!failed">
                    <label class="flex items-center gap-2"><input type="checkbox" x-model="layers.customers" x-on:change="toggleCustomers()"> Customers</label>
                    <label class="flex items-center gap-2"><input type="checkbox" x-model="layers.traffic" x-on:change="toggleTraffic()"> Traffic</label>
                </div>
            </div>
        </template>

        {{-- Selected employee --}}
        <template x-if="cur()">
            <div class="flex flex-col gap-3">
                <button type="button" class="self-start text-sm text-gray-500 hover:underline" x-on:click="deselect()">← All employees</button>

                <div class="flex items-center gap-3">
                    <span class="lm-ava" style="width:40px;height:40px" :style="`background:${cur().color}`" x-text="cur().initials"></span>
                    <div class="min-w-0">
                        <div class="truncate text-lg font-semibold" x-text="cur().name"></div>
                        <div class="text-sm" :class="'lm-t-' + cur().status" x-text="cur().label"></div>
                    </div>
                </div>
                <div class="text-sm font-medium lm-t-alert" x-show="cur().alert" x-text="cur().alert"></div>
                <div class="text-xs text-gray-500" x-show="date === today && cur().age_min !== null"
                     x-text="[`Updated ${cur().age_min} min ago`,
                              route?.accuracy ? (route.accuracy > 30 ? `Low GPS accuracy ±${Math.round(route.accuracy)} m` : `±${Math.round(route.accuracy)} m`) : null,
                              cur().battery != null ? `Battery ${cur().battery}%` : null].filter(Boolean).join(' · ')"></div>

                <div class="flex gap-2">
                    <div class="lm-tile"><b x-text="(date === today ? cur().km : route?.summary.km ?? 0) + ' km'"></b><span class="text-xs">distance</span></div>
                    <div class="lm-tile"><b x-text="date === today ? cur().stops : route?.summary.stops ?? 0"></b><span class="text-xs">stops</span></div>
                    <div class="lm-tile"><b x-text="date === today ? cur().visits : route?.summary.visits ?? 0"></b><span class="text-xs">visits</span></div>
                </div>

                <div class="flex flex-wrap items-center gap-2">
                    <x-filament::button tag="a" color="gray" icon="heroicon-o-phone" x-bind:href="'tel:' + cur().phone">Call</x-filament::button>
                    <input type="date" class="rounded-lg border-gray-300 text-sm dark:border-white/10 dark:bg-white/5"
                           :max="today" x-model="date" x-on:change="changeDate()" aria-label="Route date">
                </div>

                {{-- Playback --}}
                <div class="flex flex-col gap-2" x-show="route && route.to > route.from && !failed">
                    <input type="range" class="w-full" :min="route?.from" :max="route?.to" step="1"
                           x-model.number="play.t" x-on:input="stopPlay(); moveGhost()" aria-label="Route time">
                    <div class="flex items-center gap-2 text-sm">
                        <x-filament::button size="sm" x-on:click="togglePlay()">
                            <span x-text="play.on ? 'Pause' : 'Play'"></span>
                        </x-filament::button>
                        <select x-model.number="play.speed" class="rounded-lg border-gray-300 text-sm dark:border-white/10 dark:bg-white/5" aria-label="Speed">
                            <option value="1">1×</option><option value="2">2×</option><option value="4">4×</option>
                        </select>
                        <span class="ml-auto tabular-nums" x-text="`${clock(play.t)} · ${clock(route?.from)}–${clock(route?.to)}`"></span>
                    </div>
                </div>
                <p class="text-sm text-gray-500" x-show="route && !route.to">No route for this day.</p>

                {{-- Stops --}}
                <ol class="flex flex-col gap-1 text-sm" x-show="route?.stops.length">
                    <template x-for="(s, i) in route?.stops ?? []" :key="i">
                        <li class="flex gap-2">
                            <span class="font-semibold tabular-nums" x-text="i + 1"></span>
                            <span class="min-w-0">
                                <span class="block truncate" :class="s.longest && 'font-semibold'" x-text="s.place ?? 'Unknown place'"></span>
                                <span class="text-xs text-gray-500" x-text="`${s.from}–${s.to} · ${s.min} min` + (s.longest ? ' · longest' : '')"></span>
                            </span>
                        </li>
                    </template>
                </ol>
            </div>
        </template>
    </aside>
</div>
</x-filament-panels::page>
```

How it fits together:

| Piece | Where | Note |
|---|---|---|
| `wire:ignore` on the root | Livewire never re-renders the map (all calls are `#[Renderless]`) | The map loads once per page visit = one Google map load |
| Markers | `AdvancedMarkerElement` with a `div` (avatar initials, CSS ring, badge, name), static position (no animation) | Classes on the map element switch between dots (< 13), avatars and names (≥ 15) with no redraw |
| Live route | Reloaded every 3 min (not every poll) while an employee is selected on today's date | One query for one employee |
| Hidden tab | `visibilitychange` stops both timers; showing the tab refreshes at once and restarts them. `destroy()` clears them when the page is left | An open map in a background tab costs no server requests |
| Accuracy circle | Selected employee, today, zoom ≥ 15. "Low GPS accuracy" text above 30 m | Last point's accuracy (no extra column) |
| Dark mode | Filament `.dark` class → CSS variables for markers / route only; the Google map keeps its one light style | |

> `ponytail:` avatars are initials only (no photo upload exists yet, Step 7). Add `<img>` in `paint()` when employee photos arrive. The route redraws every 3 min. Fine for one selected employee.

---

## 14.7 Permissions + Distance & time resource

### `DailySummaryResource` (Distance & time)

Built here because the map's access check needs the `DailySummary` policy. It's the **Distance & time** report (menu group Reports): one row per employee per day, totals per employee when grouped.

```bash
php artisan make:filament-resource DailySummary
php artisan shield:generate --all
php artisan db:seed --class=RoleSeeder      # Step 7 matrix already has `dailysummary` (Manager, HR: view)
```

Delete the generated Create / Edit pages. Keep only `index`.

This resource is also what gives `DailySummary` its Shield policy, which the Live map uses for access. Step 15.5 adds its Excel download.

```php
protected static ?string $navigationLabel = 'Distance & time';

protected static string|UnitEnum|null $navigationGroup = 'Reports';   // v3: ?string

protected static ?string $modelLabel = 'daily summary';

public static function canCreate(): bool
{
    return false;
}

public static function table(Table $table): Table
{
    $tz = config('app.display_timezone');
    // Filament passes the value as `$state` (arguments are injected by name)
    $km = fn ($state) => number_format($state / 1000, 1).' km';
    $hm = fn ($state) => sprintf('%d h %02d m', intdiv((int) $state, 3600), intdiv((int) $state % 3600, 60));
    $kmh = fn ($state) => round($state * 3.6).' km/h';

    return $table
        ->defaultSort('date', 'desc')
        ->columns([
            TextColumn::make('date')->date('D, j M')->sortable(),
            TextColumn::make('employee.name')->searchable()->sortable(),
            TextColumn::make('distance_m')->label('Distance')->formatStateUsing($km)->sortable()
                ->summarize(Sum::make()->label('Total')->formatStateUsing($km)),
            TextColumn::make('moving_sec')->label('Moving')->formatStateUsing($hm)
                ->summarize(Sum::make()->label('Total')->formatStateUsing($hm)),
            TextColumn::make('stopped_sec')->label('Stopped')->formatStateUsing($hm)
                ->summarize(Sum::make()->label('Total')->formatStateUsing($hm)),
            TextColumn::make('stop_count')->label('Stops')->sortable()
                ->summarize(Sum::make()->label('Total')),
            TextColumn::make('longest_stop_sec')->label('Longest stop')->formatStateUsing($hm)
                ->summarize(Max::make()->label('Max')->formatStateUsing($hm)),
            TextColumn::make('max_speed')->label('Top speed')->formatStateUsing($kmh)
                ->summarize(Max::make()->label('Max')->formatStateUsing($kmh)),
            TextColumn::make('first_at')->label('First')->time('H:i', $tz),
            TextColumn::make('last_at')->label('Last')->time('H:i', $tz),
            TextColumn::make('mock_points')->label('Fake GPS')->color(fn (int $state) => $state ? 'danger' : null)
                ->summarize(Sum::make()->label('Total')),
        ])
        ->groups([
            Group::make('employee.name')->label('Employee')->collapsible(),
        ])
        ->filters([
            Filter::make('dates')
                ->schema([                                            // v3: ->form([...])
                    DatePicker::make('from')->default(now($tz)->startOfMonth()),
                    DatePicker::make('until')->default(now($tz)),
                ])
                ->query(fn (Builder $q, array $data) => $q
                    ->when($data['from'], fn ($q, $d) => $q->where('date', '>=', $d))
                    ->when($data['until'], fn ($q, $d) => $q->where('date', '<=', $d))),
            SelectFilter::make('employee')->relationship('employee', 'name')->searchable()->preload(),
        ]);   // Excel download: Step 15.5
}
```

**Monthly per employee** = set the dates to the month and group by Employee. Each group gets its own totals row, plus a grand total at the bottom.

> Filament v3: `->form()` on the filter, `protected static ?string $navigationGroup`. Summarizers: `Filament\Tables\Columns\Summarizers\{Sum, Max}`, grouping: `Filament\Tables\Grouping\Group`.

### Access

No new permission. The page shows for roles that can view **Daily summaries** (Step 7 matrix: Super Admin, Manager, HR). To hide the map from HR, remove that permission from HR in the Roles page. That also hides the daily summaries, which are the same tracking data.

---

## 14.8 Not covered (later)

| Item | When |
|---|---|
| Live push (WebSockets) instead of 30 s polling | Off shared hosting (PLAN Deferred) |
| Compare up to 3 routes (design 03-map §6 MAY) | If managers ask |
| "Show flagged points" (fake GPS ✕ on the route) | Alerts page already lists them |
| Assigned areas / outside-area badge | Needs territories (design U2) |
| Employee photo on markers | When photo upload exists |
| Snap to road (Roads API) | Only if cleaned paths still look noisy (PLAN Deferred) |
| Marker clustering (`@googlemaps/markerclusterer`) | Not in v1 — add clustering if markers > ~150 (dots below zoom 13 are enough for ≤ 100) |
| Marker glide animation, heading arrow, tilt / 3D focus on select, follow mode, separate dark map style | Not in v1 (decided 2026-12-05): static markers + status ring are enough to read the team |
| MapLibre + OpenFreeMap fallback | Only if Google costs become a problem; swap the map + marker calls in 14.6 |

---

## 14.9 Tests

### `tests/Unit/LiveStatusTest.php`

```php
<?php

namespace Tests\Unit;

use App\Tracking\LiveStatus;
use Illuminate\Support\Carbon;
use Tests\TestCase;

class LiveStatusTest extends TestCase
{
    private Carbon $now;

    protected function setUp(): void
    {
        parent::setUp();
        $this->now = Carbon::parse('2026-12-04 11:00', 'Asia/Kolkata');
    }

    private function at(int $minutesAgo): Carbon
    {
        return $this->now->copy()->subMinutes($minutesAgo);
    }

    private function status(?string $punch, int $punchMinAgo = 120, ?int $seenMinAgo = null, ?float $speed = null,
        array $alerts = [], ?object $stop = null): array
    {
        return LiveStatus::of(
            punch: $punch ? (object) ['type' => $punch, 'at' => $this->at($punchMinAgo)] : null,
            lastSeen: $seenMinAgo === null ? null : $this->at($seenMinAgo),
            speed: $speed, alerts: $alerts, stop: $stop, now: $this->now,
            cfg: ['fresh_min' => 5, 'offline_min' => 15, 'moving_speed_ms' => 1.0], tz: 'Asia/Kolkata',
        );
    }

    public function test_not_working(): void
    {
        $s = $this->status(null);
        $this->assertSame(['off_duty', 'Not checked in'], [$s['status'], $s['label']]);
        $this->assertSame('Off duty', $this->status('out', 60, 61)['label']);              // no times, no position
        $this->assertNull($this->status('out', 60, 61, alerts: ['gps_off' => $this->at(70)])['badge']);
    }

    public function test_on_break(): void
    {
        $s = $this->status('break_start', 25, 26);
        $this->assertSame('on_break', $s['status']);
        $this->assertSame('On break · 25 min', $s['label']);
        $this->assertNull($s['fresh']);
    }

    public function test_moving_stopped_and_freshness(): void
    {
        $this->assertSame('Moving · 36 km/h', $this->status('in', seenMinAgo: 1, speed: 10.0)['label']);

        $stop = (object) ['start_at' => $this->at(18), 'address' => 'Demo Store'];
        $this->assertSame('Stopped · 18 min at Demo Store', $this->status('in', seenMinAgo: 2, speed: 0.2, stop: $stop)['label']);

        $delayed = $this->status('in', seenMinAgo: 9, speed: 10.0);
        $this->assertSame(['moving', 'delayed', 'Delayed · last update 9 min ago'], [$delayed['status'], $delayed['fresh'], $delayed['label']]);

        $stale = $this->status('in', seenMinAgo: 42);                                       // old point, phone may still be in contact
        $this->assertSame(['no_location', 'No location · last point 42 min ago'], [$stale['status'], $stale['label']]);

        $offline = $this->status('in', seenMinAgo: 42, alerts: ['offline' => $this->at(10)]);  // Step 12 rule
        $this->assertSame(['offline', 'Offline · since 10:50'], [$offline['status'], $offline['label']]);
    }

    public function test_age_counts_from_break_end_when_no_newer_point(): void
    {
        // Last point before a 60-min break; break ended 2 min ago → not offline yet
        $this->assertSame('fresh', $this->status('break_end', 2, seenMinAgo: 62)['fresh']);
        $this->assertSame('waiting', $this->status('in', 3)['status']);
        $this->assertSame('No location since 10:40', $this->status('in', 20)['label']);
    }

    public function test_badge_priority(): void
    {
        $s = $this->status('in', seenMinAgo: 1, alerts: ['gps_off' => $this->at(30), 'mock_location' => $this->at(5)]);
        $this->assertSame('mock_location', $s['badge']);
        $this->assertSame('Fake GPS · 10:55', $s['alert']);

        $this->assertSame('Location turned off · since 10:30',
            $this->status('in', seenMinAgo: 1, alerts: ['gps_off' => $this->at(30), 'offline' => $this->at(5)])['alert']);
        $this->assertNull($this->status('in', seenMinAgo: 1, alerts: ['long_stop' => $this->at(5)])['badge']);   // warnings: no badge
    }
}
```

### `tests/Feature/LiveMapTest.php`

```php
<?php

namespace Tests\Feature;

use App\Filament\Pages\LiveMap;
use App\Models\Employee;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Str;
use Spatie\Permission\Models\Role;
use Tests\TestCase;

class LiveMapTest extends TestCase
{
    use RefreshDatabase;

    private Employee $employee;

    protected function setUp(): void
    {
        parent::setUp();
        $this->travelTo(Carbon::parse('2026-12-04 11:00', 'Asia/Kolkata'));
        $this->employee = Employee::create(['name' => 'Rahul Das', 'phone' => '9000000001', 'password' => 'x']);
    }

    private function staff(string $role): User
    {
        $user = User::create(['name' => $role, 'email' => $role.'@test.local', 'password' => 'x', 'is_active' => true]);
        $user->assignRole(Role::findOrCreate($role, 'web'));

        return $user;
    }

    private function point(int $minutesAgo, float $lat, float $lng, bool $mock = false): void
    {
        $this->employee->locations()->create([
            'lat' => $lat, 'lng' => $lng, 'accuracy' => 8, 'is_mock' => $mock,
            'recorded_at' => now()->subMinutes($minutesAgo), 'received_at' => now(),
        ]);
    }

    public function test_only_allowed_roles_can_open_the_map(): void
    {
        $this->actingAs($this->staff('super_admin'));
        $this->assertTrue(LiveMap::canAccess());

        $this->actingAs($this->staff('website_editor'));   // no "daily summaries" permission
        $this->assertFalse(LiveMap::canAccess());
        $this->expectException(\Symfony\Component\HttpKernel\Exception\HttpException::class);
        (new LiveMap)->positions();
    }

    public function test_positions_hide_positions_from_previous_days(): void
    {
        $this->actingAs($this->staff('super_admin'));
        $this->employee->update(['last_lat' => 22.57, 'last_lng' => 88.36, 'last_seen_at' => now()->subDay()]);

        $row = (new LiveMap)->positions()['employees'][0];

        $this->assertSame(['off_duty', 'Not checked in', 'RD'], [$row['status'], $row['label'], $row['initials']]);
        $this->assertNull($row['lat']);
    }

    public function test_positions_show_working_employee(): void
    {
        $this->actingAs($this->staff('super_admin'));
        $this->employee->attendances()->create(['uuid' => (string) Str::uuid(), 'type' => 'in', 'at' => now()->subHour(), 'lat' => 22.57, 'lng' => 88.36]);
        $this->employee->update(['last_lat' => 22.58, 'last_lng' => 88.37, 'last_speed' => 8.0, 'last_seen_at' => now()->subMinute()]);

        $row = (new LiveMap)->positions()['employees'][0];

        $this->assertSame(['moving', 'fresh', 22.58], [$row['status'], $row['fresh'], $row['lat']]);
    }

    public function test_checked_out_employee_has_no_marker(): void
    {
        $this->actingAs($this->staff('super_admin'));
        $this->employee->attendances()->create(['uuid' => (string) Str::uuid(), 'type' => 'in', 'at' => now()->subHours(3), 'lat' => 22.57, 'lng' => 88.36]);
        $this->employee->attendances()->create(['uuid' => (string) Str::uuid(), 'type' => 'out', 'at' => now()->subHour(), 'lat' => 22.57, 'lng' => 88.36]);
        $this->employee->update(['last_lat' => 22.58, 'last_lng' => 88.37, 'last_seen_at' => now()->subHour()]);

        $row = (new LiveMap)->positions()['employees'][0];

        $this->assertSame(['off_duty', 'Off duty'], [$row['status'], $row['label']]);
        $this->assertNull($row['lat']);
    }

    public function test_route_skips_fake_gps_and_jumps(): void
    {
        $this->actingAs($this->staff('super_admin'));
        $this->point(30, 22.5700, 88.3600);
        $this->point(29, 22.5710, 88.3610);
        $this->point(28, 23.5000, 88.3610, mock: true);      // fake GPS
        $this->point(27, 22.9000, 88.3610);                  // 36 km in 1 min = jump
        $this->point(26, 22.5720, 88.3620);

        $route = (new LiveMap)->dayRoute($this->employee->id, '2026-12-04');

        $this->assertSame([22.57, 22.571, 22.572], array_column($route['points'], 0));
    }
}
```

Step 6 `DayAnalyzerTest` keeps passing (14.3 only moves code).

### Real browser / phone

| Test | Expected |
|---|---|
| Open `/map` as Manager | Map + list; markers fit on screen; pill "Updated 14:32 · every 30 s" |
| Website Editor | No "Live map" in the menu; `/map` → 403 |
| Employee walking with the app | Marker jumps to the new point every 30 s, green ring, "Moving · 5 km/h" |
| Employee sitting still 10 min | Amber ring; after the next summary run "Stopped · 10 min at …" |
| Phone in airplane mode | After ~5 min orange clock badge "Delayed"; after 15 min dashed grey ring "No location · last point …"; after ~30 min "Offline · since …" (Step 12 alert, same moment as the bell) |
| Turn location off on the phone | Red `!` badge, "Location turned off · since …" (Step 12 heartbeat) |
| On break | Faded marker with hollow ring; "On break · 12 min" |
| Checked out / not yet checked in | No marker (not even the last position); list row "Off duty" / "Not checked in" |
| Switch to another browser tab for 2 min | DevTools → Network: no `positions` calls while hidden; back → one call at once, then every 30 s |
| Zoom out below 13 | Avatars become status dots (no clustering) |
| Click a marker | Map zooms to the employee (no tilt); route with arrows, numbered stops, store pins; dashed line over a 15-min gap |
| Pick yesterday in the date box | Route of that day fitted on screen; tiles show that day's totals |
| Play at 4× | Dot runs along the route; slider and clock move |
| Empty `GOOGLE_MAPS_JS_KEY` (`php artisan optimize` after) | "Map not set up yet" panel; no request to `maps.googleapis.com` (DevTools → Network); list, filters, employee details keep updating; no JS errors |
| Wrong Google key | "Map unavailable" panel; the list keeps updating |
| Network off on the manager's laptop | Pill turns orange "Couldn't refresh · showing data from 14:32" |
| Dark mode (Filament toggle + reload) | Dark panel + marker colours; map stays the light style |

---

## 14.10 Done when

- [ ] `.env` Google key (referrer-restricted, quota cap) + vector Map ID with one light style
- [ ] `config/services.php` + `tracker.map` config
- [ ] `DayAnalyzer::clean()` extracted; Step 6 tests pass
- [ ] `DailySummaryResource` (Distance & time) + Shield `dailysummary` permissions seeded
- [ ] `LiveStatus` + `LiveMap` page (positions, dayRoute, customers), visible only with Daily summaries → view; below Dashboard (landing page)
- [ ] Off-duty employees: list row only, no marker; "Offline" = Step 12 alert, stale points = "No location"
- [ ] Polling paused while the tab is hidden; route refresh every 3 min
- [ ] Markers: static, status rings, alert/delayed badges, dots below zoom 13, names (no clustering / animation)
- [ ] Selected employee: panel, tiles, call, route with gaps, stops, visits, accuracy circle
- [ ] Route history by date + playback 1×/2×/4×
- [ ] Layers: customers, traffic; "Map unavailable" fallback; stale pill
- [ ] `LiveStatusTest`, `LiveMapTest` and earlier tests pass; browser checks done
