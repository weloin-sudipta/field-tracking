# Step 12 — Alerts

Tell managers when something is wrong with a field employee, fast enough to act: fake GPS, location switched off, permission removed, tracking stopped, offline, long stop, long break, not checked in. Alerts appear as a bell notification in the admin panel, in an Alerts page, and (optional) by email for critical ones. The app reports phone state with a small **heartbeat**, which closes design gap U3.

**Prerequisites:** Steps 3–11. `alerts` table (Step 3), `Employee::raiseAlert()` (Step 5), attendance + breaks (Step 11).

---

## 12.1 Alert catalogue

| Type | Severity | Raised when | Source | Ends |
|---|---|---|---|---|
| `mock_location` | Critical | Fake GPS app used (points, visit, check-in) | Steps 5, 8, 11 | Event |
| `gps_off` | Critical | Location switched off on the phone while working | Heartbeat | When switched on / not working |
| `permission_removed` | Critical | Location permission denied, or only "Approximate", while working (the app never asks for background location, Step 9) | Heartbeat | When fixed / not working |
| `tracking_stopped` | Critical | Phone is fine (GPS, permission) but the tracking service isn't running while working | Heartbeat | When running / not working |
| `offline` | Warning | Checked in (not on break) and no contact from the phone for 30 min | Check job | Next contact |
| `no_location` | Warning | Phone in contact, GPS on, nothing waiting to upload, but no new location for 20 min | Check job | Next point |
| `low_battery` | Warning | Battery < 15 % and not charging | Step 5 + heartbeat | Event (once an hour) |
| `long_stop` | Warning | Stopped ≥ 60 min at a place that isn't a customer | Check job (Step 6 stops) | When moving again |
| `long_break` | Warning | One break running ≥ 90 min (employee has no limit; manager is told) | Check job | Break ends |
| `not_checked_in` | Warning | Working day (holiday calendar; not on leave), duty start + 30 min … duty end, no check-in | Check job | Once a day; resolved on check-in or when the window ends |
| `visit_far_from_store` | Warning | Visit submitted > 100 m from the store | Step 8 | Event |
| `late_check_in` | Info | Check-in later than duty start + 15 min, working days only | Attendance API | Event (once a day) |
| `clock_changed` | Info | Phone clock changed (visit or attendance `clock_suspect`) | Visit / attendance API | Event (once a day) |

**Working** = checked in and not on break (Step 11). Off duty, on break or checked out → phone-state alerts are not raised, and open ones are resolved: tracking is intentionally off then.

| Severity | Bell notification | Email (optional) | Alerts page |
|---|---|---|---|
| Critical | ✅ red | ✅ if `ALERT_EMAIL_CRITICAL=true` | ✅ |
| Warning | ✅ orange | — | ✅ |
| Info | — | — | ✅ |

Two kinds of alert:
- **Event** (fake GPS, late, far visit): something happened once. Max one per type per employee per hour (once per **calendar day in IST** for late / clock / not checked in), counted from when it happened on the phone (`occurred_at`), not from the upload.
- **State** (GPS off, offline, long stop…): a condition that lasts. Raised once, stays **Active** while true, gets `resolved_at` when it clears. A new episode after that is a new alert. The live map (Step 14) shows the **critical** ones (fake GPS today, GPS off, permission removed, tracking stopped) as the red badge; "Offline" on the map is this step's `offline` alert.

---

## 12.2 Decisions

| Topic | Choice | Why |
|---|---|---|
| Phone state | App sends a **heartbeat** (`POST /heartbeat`): GPS on, permission, tracking running, battery, pending data, app version | Server can't see GPS off / permission removed from points alone (design U3) |
| Heartbeat timing | Every 15 min (tracking service + reminder worker), at once on GPS on/off, after check-in/out/break, on app open | Fast on changes, cheap otherwise |
| "Offline" vs "tracking stopped" | Offline = no contact at all. Tracking stopped = heartbeat arrives but the service isn't running | Different fixes: network/phone off vs. app killed by the phone maker |
| Last contact | `employees.last_contact_at`, set by middleware on every app API call | One place, covers uploads, visits, attendance, heartbeat |
| Time-based alerts | `alerts:check` every 5 min | Offline, long stop, long break and not-checked-in need time to pass, not a request |
| Delivery to staff | Filament **database notifications** (bell + unread count, polled every 30 s) + optional email for critical. Alerts from one `alerts:check` run arrive as **one** digest notification | Free, no extra service. Web push (PWA) later if managers want phone pop-ups |
| Who gets them | Active staff whose role can view alerts (Step 7 matrix: Super Admin, Manager) | Same permission as the Alerts page |
| Read status | Only the bell: Filament database notifications, read per staff member. No read flag on alerts; the Alerts page has an **Active** filter instead. Notifications pruned after 30 days | One read state, nothing to keep in sync |
| Employee side | App warns the employee itself when GPS is switched off ("Turn location on, you're on duty") | Often fixes the cause before a manager has to call |
| Outside assigned area | Not in this step (needs territories, design U2) | No territory data yet |
| Retention | Alerts pruned after 180 days | Longer than location points (90 days): small rows, useful for reviews |

---

## 12.3 Migration

```bash
php artisan make:notifications-table      # Filament database notifications (Laravel table)
php artisan make:migration add_alert_fields
```

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('alerts', function (Blueprint $t) {
            $t->string('severity', 10)->default('warning')->after('type');   // critical | warning | info
            $t->dateTime('resolved_at')->nullable()->after('occurred_at');  // state alerts only
            $t->index(['type', 'resolved_at']);                              // no read_at: read state = bell notifications (12.2)
        });

        Schema::table('employees', function (Blueprint $t) {
            $t->json('device_state')->nullable();            // last heartbeat body
            $t->dateTime('heartbeat_at')->nullable();
            $t->dateTime('last_contact_at')->nullable();     // any app API call
        });
    }

    public function down(): void
    {
        Schema::table('alerts', function (Blueprint $t) {
            $t->dropIndex(['type', 'resolved_at']);
            $t->dropColumn(['severity', 'resolved_at']);
        });
        Schema::table('employees', fn (Blueprint $t) => $t->dropColumn(['device_state', 'heartbeat_at', 'last_contact_at']));
    }
};
```

`Employee` casts — add:

```php
'device_state' => 'array',
'heartbeat_at' => 'datetime',
'last_contact_at' => 'datetime',
```

`app/Models/Alert.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\MassPrunable;
use Illuminate\Database\Eloquent\Model;

class Alert extends Model
{
    use MassPrunable;

    /** raiseAlert(dedupeMinutes: Alert::PER_DAY) → at most once per calendar day in IST */
    public const PER_DAY = -1;

    protected function casts(): array
    {
        return [
            'data' => 'array',
            'occurred_at' => 'datetime',
            'resolved_at' => 'datetime',
        ];
    }

    public function employee()
    {
        return $this->belongsTo(Employee::class);
    }

    public function label(): string
    {
        return config("alerts.types.{$this->type}.0", $this->type);
    }

    public function isState(): bool
    {
        return (bool) config("alerts.types.{$this->type}.2", false);
    }

    public function prunable()
    {
        return static::where('occurred_at', '<', now()->subDays(config('alerts.retention_days')));
    }
}
```

---

## 12.4 Config

`config/alerts.php`:

```php
<?php

return [
    // type => [label, severity, state alert (resolves itself)]
    'types' => [
        'mock_location' => ['Fake GPS', 'critical', false],
        'gps_off' => ['Location turned off', 'critical', true],
        'permission_removed' => ['Location permission removed', 'critical', true],
        'tracking_stopped' => ['Tracking stopped', 'critical', true],
        'offline' => ['Offline', 'warning', true],
        'no_location' => ['No location', 'warning', true],
        'low_battery' => ['Low battery', 'warning', false],
        'long_stop' => ['Long stop', 'warning', true],
        'long_break' => ['Long break', 'warning', true],
        'not_checked_in' => ['Not checked in', 'warning', true],
        'visit_far_from_store' => ['Visit far from store', 'warning', false],
        'late_check_in' => ['Late check-in', 'info', false],
        'clock_changed' => ['Phone clock changed', 'info', false],
    ],

    'offline_after_min' => 30,
    'no_location_after_min' => 20,
    'long_stop_min' => 60,
    'long_break_min' => 90,
    'not_checked_in_after_min' => 30,
    'low_battery_pct' => 15,

    'email_critical' => (bool) env('ALERT_EMAIL_CRITICAL', false),
    'retention_days' => 180,
];
```

Step 5's low-battery check: replace the literal `15` with `config('alerts.low_battery_pct')`.

---

## 12.5 Raising, resolving, notifying

`app/Models/Employee.php` — **replace** the Step 5 `raiseAlert()` (same `$at` / `$key` parameters, so Step 5 and 8 callers keep working) and add `resolveAlerts()`:

```php
use App\Tracking\AlertNotifier;
use Illuminate\Support\Carbon;

/**
 * $at = when it happened on the phone (offline uploads arrive late); default now.
 * $key (e.g. "visit:123"): once ever per key (Step 5). Without: once per type in the dedupe window around $at —
 * ±$dedupeMinutes, or with Alert::PER_DAY the calendar day of $at in IST.
 * State alerts: also skipped while one of the same type is still active (unresolved).
 */
public function raiseAlert(string $type, string $message, array $data = [], ?\DateTimeInterface $at = null,
    ?string $key = null, int $dedupeMinutes = 60): ?Alert
{
    [, $severity, $isState] = config("alerts.types.$type", [$type, 'warning', false]);
    $at = Carbon::instance($at ?? now())->utc();

    if ($dedupeMinutes === Alert::PER_DAY) {
        $from = $at->copy()->tz(config('app.display_timezone'))->startOfDay()->utc();
        $to = $from->copy()->addDay();
    } else {
        [$from, $to] = [$at->copy()->subMinutes($dedupeMinutes), $at->copy()->addMinutes($dedupeMinutes)];
    }

    $exists = $this->alerts()->where('type', $type)
        ->where(fn ($q) => $q
            ->when($key,
                fn ($q) => $q->where('data->key', $key),
                fn ($q) => $q->where('occurred_at', '>=', $from)->where('occurred_at', '<', $to))
            ->when($isState, fn ($q) => $q->orWhereNull('resolved_at')))
        ->exists();

    if ($exists) {
        return null;
    }

    $alert = $this->alerts()->create([
        'type' => $type,
        'severity' => $severity,
        'message' => $message,
        'data' => ($key ? ['key' => $key] : []) + $data ?: null,
        'occurred_at' => $at,
    ]);

    AlertNotifier::send($alert);

    return $alert;
}

/** Condition cleared → close the active state alert(s) of this type. */
public function resolveAlerts(string $type): void
{
    $this->alerts()->where('type', $type)->whereNull('resolved_at')->update(['resolved_at' => now()]);
}
```

Existing callers (Steps 5, 8, 11) keep working unchanged.

`app/Tracking/AlertNotifier.php`:

```php
<?php

namespace App\Tracking;

use App\Filament\Resources\Alerts\AlertResource;
use App\Models\Alert;
use App\Models\User;
use Filament\Actions\Action;
use Filament\Notifications\Notification;
use Illuminate\Support\Facades\Mail;

final class AlertNotifier
{
    /** Alerts collected inside digest(); null = notify at once. */
    private static ?array $pending = null;

    /** Runs $fn; everything it raises goes out as ONE notification per staff member (alerts:check). */
    public static function digest(callable $fn): void
    {
        self::$pending = [];
        try {
            $fn();
        } finally {
            $alerts = self::$pending;
            self::$pending = null;
        }
        self::notify($alerts);
    }

    public static function send(Alert $alert): void
    {
        if ($alert->severity === 'info') {
            return; // Alerts page only
        }
        if (self::$pending !== null) {
            self::$pending[] = $alert;

            return;
        }
        self::notify([$alert]);
    }

    /** @param  list<Alert>  $alerts */
    private static function notify(array $alerts): void
    {
        if (! $alerts) {
            return;
        }

        $staff = User::where('is_active', true)->get()
            ->filter(fn (User $u) => $u->can('viewAny', Alert::class));

        if ($staff->isEmpty()) {
            return;
        }

        $tz = config('app.display_timezone');
        $line = fn (Alert $a) => $a->label().' · '.$a->employee->name;
        $time = fn (Alert $a) => $a->occurred_at->copy()->tz($tz)->format('H:i');
        $critical = collect($alerts)->contains('severity', 'critical');
        $one = count($alerts) === 1 ? $alerts[0] : null;

        Notification::make()
            ->title($one ? $line($one) : count($alerts).' new alerts')
            ->body($one ? "{$one->message} · {$time($one)}"
                : collect($alerts)->take(5)->map($line)->join(' · ').(count($alerts) > 5 ? ' …' : ''))
            ->icon($critical ? 'heroicon-o-exclamation-triangle' : 'heroicon-o-exclamation-circle')
            ->color($critical ? 'danger' : 'warning')
            ->actions([
                Action::make('open')->label('Open alerts')->url(AlertResource::getUrl('index'))->markAsRead(),
            ])
            ->sendToDatabase($staff);

        if (! config('alerts.email_critical')) {
            return;
        }
        $emails = $staff->pluck('email')->filter()->values()->all();
        foreach (collect($alerts)->where('severity', 'critical') as $alert) {
            $body = "{$alert->message}\nEmployee: {$alert->employee->name} ({$alert->employee->phone})\nTime: {$time($alert)}\n\n"
                .AlertResource::getUrl('index');
            $subject = "[Critical] {$line($alert)}";

            // After the response: the phone's API call never waits for SMTP
            dispatch(fn () => Mail::raw($body, fn ($m) => $m->to($emails)->subject($subject)))->afterResponse();
        }
    }
}
```

`routes/console.php` — the bell is the only read state, so keep it small:

```php
use Illuminate\Support\Facades\DB;

Schedule::call(fn () => DB::table('notifications')->where('created_at', '<', now()->subDays(30))->delete())
    ->daily()->name('notifications:prune');
```

> Filament v3: notification actions are `Filament\Notifications\Actions\Action`.

---

## 12.6 Heartbeat API + last contact

### Middleware

`app/Http/Middleware/TouchLastContact.php`:

```php
<?php

namespace App\Http\Middleware;

use App\Models\Employee;
use Closure;
use Illuminate\Http\Request;

class TouchLastContact
{
    public function handle(Request $request, Closure $next)
    {
        $response = $next($request);

        $employee = $request->user();
        if ($employee instanceof Employee && (! $employee->last_contact_at || $employee->last_contact_at->lt(now()->subMinute()))) {
            $employee->forceFill(['last_contact_at' => now()])->saveQuietly(); // max one write a minute
        }

        return $response;
    }
}
```

`routes/api.php` (Step 4 groups) — add the middleware to the `auth:sanctum` group, and the route inside the `api.password-changed` group (both inside the `api.app-version` domain group):

```php
use App\Http\Middleware\TouchLastContact;

Route::middleware(['auth:sanctum', TouchLastContact::class])->group(function () {
    // …/me, /logout, /consent…
    Route::middleware('api.password-changed')->group(function () {
        // …Step 4–11 routes…
        Route::post('/heartbeat', [HeartbeatController::class, 'store'])->middleware('throttle:30,1');
    });
});
```

### Controller

| Field | Type | Meaning |
|---|---|---|
| `at` | epoch ms | Phone's server-anchored time |
| `gps_on` | bool | Device location switch |
| `permission` | `granted` · `denied` | Location permission (foreground only; the app never asks for background location) |
| `precise` | bool | Fine (precise) location allowed |
| `tracking` | bool | Tracking service running |
| `checked_in`, `on_break` | bool | Phone's attendance state (Step 11) |
| `battery`, `charging`, `power_save`, `battery_optimized` | int / bool | Battery state; `battery_optimized = true` means the phone may kill tracking |
| `pending_points`, `pending_visits` | int | Waiting to upload |
| `notifications` | bool | Notifications allowed (shown on the Employees page only) |
| `device` | string | "Xiaomi Redmi Note 12 · Android 14". The app version (code) comes from the `X-App-Version` header (Step 4), not the body |

`app/Http/Controllers/Api/HeartbeatController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Employee;
use Illuminate\Http\Request;

class HeartbeatController extends Controller
{
    public function store(Request $request)
    {
        $data = $request->validate([
            'at' => ['required', 'integer'],
            'gps_on' => ['required', 'boolean'],
            'permission' => ['required', 'in:granted,denied'],
            'precise' => ['required', 'boolean'],
            'tracking' => ['required', 'boolean'],
            'checked_in' => ['required', 'boolean'],
            'on_break' => ['required', 'boolean'],
            'battery' => ['nullable', 'integer', 'between:0,100'],
            'charging' => ['nullable', 'boolean'],
            'power_save' => ['nullable', 'boolean'],
            'battery_optimized' => ['nullable', 'boolean'],
            'pending_points' => ['nullable', 'integer', 'min:0'],
            'pending_visits' => ['nullable', 'integer', 'min:0'],
            'notifications' => ['nullable', 'boolean'],
            'device' => ['nullable', 'string', 'max:100'],
        ]);
        $data['app_version'] = substr((string) $request->header('X-App-Version'), 0, 20) ?: null;   // shared OkHttp client

        /** @var Employee $employee */
        $employee = $request->user();
        $employee->forceFill(['device_state' => $data, 'heartbeat_at' => now()])->saveQuietly();

        $working = $data['checked_in'] && ! $data['on_break'];
        $permissionOk = $data['permission'] === 'granted' && $data['precise'];

        $this->toggle($employee, 'gps_off', $working && ! $data['gps_on'], 'Location turned off on the phone');

        $this->toggle($employee, 'permission_removed', $working && $data['gps_on'] && ! $permissionOk,
            $data['permission'] === 'denied' ? 'Location permission denied' : 'Location set to "Approximate" (needs "Precise")');

        $this->toggle($employee, 'tracking_stopped', $working && $data['gps_on'] && $permissionOk && ! $data['tracking'],
            'Tracking is not running on the phone (closed by the phone or the employee)');

        if (isset($data['battery']) && $data['battery'] < config('alerts.low_battery_pct') && ! ($data['charging'] ?? false)) {
            $employee->raiseAlert('low_battery', "Battery at {$data['battery']}%");
        }

        return response()->noContent();
    }

    private function toggle(Employee $employee, string $type, bool $on, string $message): void
    {
        $on ? $employee->raiseAlert($type, $message, dedupeMinutes: 10) : $employee->resolveAlerts($type);
    }
}
```

---

## 12.7 Time-based check

`app/Console/Commands/CheckAlerts.php`:

```php
<?php

namespace App\Console\Commands;

use App\Models\Alert;
use App\Models\Employee;
use App\Models\Holiday;
use App\Tracking\AlertNotifier;
use App\Tracking\WorkCalendar;
use Illuminate\Console\Command;
use Illuminate\Support\Carbon;

class CheckAlerts extends Command
{
    protected $signature = 'alerts:check';

    protected $description = 'Raise / resolve alerts that need time to pass: offline, no location, long stop, long break, not checked in';

    public function handle(): int
    {
        $cfg = config('alerts');
        $tz = config('app.display_timezone');
        $now = now();
        $local = $now->copy()->tz($tz);
        $holidays = Holiday::all();
        $longAgo = $now->copy()->subYear();

        // One bell notification per staff member for everything this run raises
        AlertNotifier::digest(fn () => Employee::where('is_active', true)->each(function (Employee $e) use ($cfg, $tz, $now, $local, $holidays, $longAgo) {
            $offDay = WorkCalendar::offRule($local, $holidays, $e->id) !== null;   // holiday, weekly off or leave
            $last = $e->attendances()->where('at', '>=', $local->copy()->startOfDay()->utc())
                ->latest('at')->latest('id')->first();
            $working = in_array($last?->type, ['in', 'break_end'], true);
            $onBreak = $last?->type === 'break_start';
            $state = $e->device_state ?? [];

            $toggle = function (string $type, bool $on, string $message, array $data = []) use ($e) {
                $on ? $e->raiseAlert($type, $message, $data, dedupeMinutes: 10) : $e->resolveAlerts($type);
            };

            // Not checked in: working day, from duty start + N min until duty end, nothing recorded today.
            // Outside that window it is resolved, so someone absent all day doesn't block tomorrow's alert.
            $dutyStart = Carbon::parse($local->toDateString().' '.$e->duty_start, $tz);
            $dutyEnd = Carbon::parse($local->toDateString().' '.$e->duty_end, $tz);
            if (! $last && ! $offDay && $now->between($dutyStart->copy()->addMinutes($cfg['not_checked_in_after_min']), $dutyEnd)) {
                $e->raiseAlert('not_checked_in', 'Not checked in · duty started '.$dutyStart->format('H:i'), dedupeMinutes: Alert::PER_DAY);
            } else {
                $e->resolveAlerts('not_checked_in');
            }

            // Long break (no limit for the employee; the manager is told)
            $breakMin = $onBreak ? (int) $last->at->diffInMinutes($now, true) : 0;
            $toggle('long_break', $breakMin >= $cfg['long_break_min'],
                "On break for {$breakMin} min (".(config('attendance.break_types')[$last?->break_type ?? ''] ?? 'break').')');

            // Offline: working, and the phone hasn't called the API for a while
            $contactMin = (int) ($e->last_contact_at ?? $longAgo)->diffInMinutes($now, true);
            $offline = $working && $contactMin >= $cfg['offline_after_min'];
            $toggle('offline', $offline, "No contact for {$contactMin} min (no internet, phone off, or app killed)");

            // No location: phone in contact, GPS on, nothing waiting, but no new point since check-in / break end
            $sinceMin = $working ? (int) $last->at->diffInMinutes($now, true) : 0;
            $pointMin = min((int) ($e->last_seen_at ?? $longAgo)->diffInMinutes($now, true), $sinceMin);
            $toggle('no_location', $working && ! $offline && ($state['gps_on'] ?? true)
                && ($state['pending_points'] ?? 0) === 0 && $pointMin >= $cfg['no_location_after_min'],
                "No location for {$pointMin} min (weak GPS indoors, or tracking blocked by the phone)");

            // Phone-reported problems don't matter while not working (tracking is off on purpose)
            if (! $working) {
                foreach (['gps_off', 'permission_removed', 'tracking_stopped'] as $type) {
                    $e->resolveAlerts($type);
                }
            }

            // Long stop at a place that isn't a customer (Step 6 stops, recomputed every 5 min)
            $stop = $working
                ? $e->stops()->where('end_at', '>=', $now->copy()->subMinutes(15))->latest('start_at')->first()
                : null;
            $stopMin = intdiv($stop?->duration_sec ?? 0, 60);
            $toggle('long_stop', $stopMin >= $cfg['long_stop_min'] && ! $stop?->customer_id,
                "Stopped {$stopMin} min at ".($stop?->address ?? 'an unknown place'),
                $stop ? ['lat' => (float) $stop->lat, 'lng' => (float) $stop->lng] : []);
        }));

        return self::SUCCESS;
    }
}
```

`routes/console.php`:

```php
Schedule::command('alerts:check')->everyFiveMinutes()->withoutOverlapping(10);
```

The lock expires after 10 min, so a crashed run never blocks later ones. Step 6 summary / geocoding run with `->runInBackground()` (or a per-run batch cap), so a slow geocoding run never delays this check (`schedule:run` runs due commands one after another).

`model:prune` (daily, Step 3) also prunes alerts after 180 days.

> `ponytail:` a few queries per active employee every 5 min. Fine for hundreds of employees; batch the attendance and stop lookups if it ever gets slow.

---

## 12.8 Small additions to earlier controllers

`AttendanceController::store()` (Step 11), after the create:

```php
// use App\Models\Alert; use App\Models\Holiday; use App\Tracking\WorkCalendar;
if ($attendance->type === 'in') {
    $employee->resolveAlerts('not_checked_in');

    $tz = config('app.display_timezone');
    $local = $attendance->at->copy()->tz($tz);
    $dutyStart = Carbon::parse($local->toDateString().' '.$employee->duty_start, $tz);
    $late = (int) $dutyStart->diffInMinutes($attendance->at, false);   // negative = early
    $offDay = WorkCalendar::offRule($local, Holiday::all(), $employee->id) !== null;   // no duty hours: never late
    if (! $offDay && $late > config('attendance.late_grace_min')) {
        $employee->raiseAlert('late_check_in', "Checked in {$late} min late", at: $attendance->at, dedupeMinutes: Alert::PER_DAY);
    }
}

if ($attendance->clock_suspect) {
    $employee->raiseAlert('clock_changed', 'Phone clock changed (attendance time may be wrong)',
        at: $attendance->at, dedupeMinutes: Alert::PER_DAY);
}
```

`VisitController::store()` (Step 8), next to the mock / far checks:

```php
if ($visit->clock_suspect) {
    $employee->raiseAlert('clock_changed', "Phone clock changed (visit to {$visit->customer->name})",
        at: $visit->submitted_at, dedupeMinutes: Alert::PER_DAY);
}
```

Check-out and break start also resolve state alerts through the next heartbeat (sent right after them, 12.10) and the 5-minute check.

---

## 12.9 Admin (Filament)

### Bell

`AdminPanelProvider`:

```php
->databaseNotifications()
->databaseNotificationsPolling('30s')
```

The bell in the top bar shows the unread count (read per staff member); each notification links to the Alerts page. This is the only read state: alerts themselves have no read flag.

### Alerts page

```bash
php artisan make:filament-resource Alert
```

View-only resource (no create / edit / delete, no row actions). Permissions: `alert` view in the Step 7 matrix (Super Admin, Manager). "What needs attention" = the **Active** filter; "what's new" = the bell.

| Column | Content |
|---|---|
| Time | `occurred_at` in IST, "since" on hover |
| Severity | Badge: Critical (danger), Warning (warning), Info (gray) |
| Alert | `label()` |
| Employee | name (link to employee) |
| Message | text |
| Status | State alerts: **Active** (danger) / **Resolved 14:32** (success). Event alerts: — |

```php
public static function table(Table $table): Table
{
    $tz = config('app.display_timezone');

    return $table
        ->defaultSort('occurred_at', 'desc')                 // no ->poll(): the bell polls already
        ->columns([
            TextColumn::make('occurred_at')->label('Time')->dateTime('j M, H:i', $tz)->sortable(),
            TextColumn::make('severity')->badge()
                ->color(fn (string $state) => ['critical' => 'danger', 'warning' => 'warning', 'info' => 'gray'][$state]),
            TextColumn::make('type')->label('Alert')->formatStateUsing(fn (Alert $a) => $a->label()),
            TextColumn::make('employee.name')->searchable(),
            TextColumn::make('message')->wrap(),
            TextColumn::make('status')->badge()
                ->state(fn (Alert $a) => ! $a->isState() ? null
                    : ($a->resolved_at ? 'Resolved '.$a->resolved_at->tz($tz)->format('H:i') : 'Active'))
                ->color(fn (Alert $a) => $a->resolved_at ? 'success' : 'danger'),
        ])
        ->filters([
            SelectFilter::make('severity')->options(['critical' => 'Critical', 'warning' => 'Warning', 'info' => 'Info']),
            SelectFilter::make('type')->options(collect(config('alerts.types'))->map(fn ($t) => $t[0])->all()),
            SelectFilter::make('employee')->relationship('employee', 'name')->searchable()->preload(),
            Filter::make('active')->label('Active only')
                ->query(fn ($q) => $q->whereNull('resolved_at')->whereIn('type',
                    collect(config('alerts.types'))->filter(fn ($t) => $t[2])->keys())),
        ]);
}
```


### Phone status on the Employees page

`EmployeeResource` table — one column that answers "why is tracking failing?":

```php
TextColumn::make('heartbeat_at')->label('Phone')->since()->placeholder('Never')
    ->description(fn (Employee $e) => $e->phoneSummary()),
```

`Employee`:

```php
/** "GPS on · Location allowed · 54% · Battery saver · v1.0.0 · Xiaomi Redmi Note 12" */
public function phoneSummary(): ?string
{
    $s = $this->device_state;
    if (! $s) {
        return null;
    }

    return collect([
        $s['gps_on'] ? 'GPS on' : 'GPS OFF',
        ['granted' => 'Location allowed', 'denied' => 'Permission denied'][$s['permission']] ?? null,
        $s['precise'] ? null : 'Approximate',
        isset($s['battery']) ? $s['battery'].'%'.(($s['charging'] ?? false) ? ' charging' : '') : null,
        ($s['power_save'] ?? false) ? 'Battery saver' : null,
        ($s['battery_optimized'] ?? false) ? 'Battery optimisation ON' : null,
        ($s['notifications'] ?? true) ? null : 'Notifications off',
        ($s['pending_points'] ?? 0) ? $s['pending_points'].' points waiting' : null,
        isset($s['app_version']) ? 'v'.$s['app_version'] : null,
        $s['device'] ?? null,
    ])->filter()->join(' · ');
}
```

---

## 12.10 Android

### API

`data/Api.kt`:

```kotlin
@Serializable
data class HeartbeatDto(
    val at: Long,
    val gpsOn: Boolean,
    val permission: String,          // granted | denied (no background-location permission exists in the app)
    val precise: Boolean,
    val tracking: Boolean,
    val checkedIn: Boolean,
    val onBreak: Boolean,
    val battery: Int?,
    val charging: Boolean,
    val powerSave: Boolean,
    val batteryOptimized: Boolean,
    val pendingPoints: Int,
    val pendingVisits: Int,
    val notifications: Boolean,      // POST_NOTIFICATIONS (optional, Step 9.14): off → no "Tap to resume" prompts
    val device: String,              // app version: X-App-Version header from the shared OkHttp client (Step 9)
)

// interface Api
@POST("heartbeat") suspend fun heartbeat(@Body body: HeartbeatDto): Response<Unit>
```

### Heartbeat

`tracking/Heartbeat.kt`:

```kotlin
package com.tracker.field.tracking

import android.Manifest
import android.content.Context
import android.content.pm.PackageManager
import android.location.LocationManager
import android.os.BatteryManager
import android.os.Build
import android.os.PowerManager
import androidx.core.app.NotificationManagerCompat
import androidx.core.content.ContextCompat
import androidx.core.location.LocationManagerCompat
import com.tracker.field.attendance.isCheckedIn
import com.tracker.field.container
import com.tracker.field.data.HeartbeatDto
import com.tracker.field.data.orNull

object Heartbeat {
    /** Phone state for admin alerts. Best effort: offline → skipped (the server's "offline" alert covers it). */
    suspend fun send(context: Context) {
        val c = context.container
        if (c.session.token == null) return

        fun granted(p: String) = ContextCompat.checkSelfPermission(context, p) == PackageManager.PERMISSION_GRANTED
        val fine = granted(Manifest.permission.ACCESS_FINE_LOCATION)
        val any = fine || granted(Manifest.permission.ACCESS_COARSE_LOCATION)
        val battery = context.getSystemService(BatteryManager::class.java)
        val power = context.getSystemService(PowerManager::class.java)
        val now = c.timeKeeper.now()

        val body = HeartbeatDto(
            at = now,
            gpsOn = LocationManagerCompat.isLocationEnabled(context.getSystemService(LocationManager::class.java)),
            permission = if (any) "granted" else "denied",
            precise = fine,
            tracking = TrackingService.isRunning,
            checkedIn = isCheckedIn(c.session, now),
            onBreak = c.session.breakSince != null,
            battery = battery.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY).takeIf { it in 0..100 },
            charging = battery.isCharging,
            powerSave = power.isPowerSaveMode,
            batteryOptimized = !power.isIgnoringBatteryOptimizations(context.packageName),
            pendingPoints = c.db.points().pendingTotal(),
            pendingVisits = c.db.visits().unfinishedTotal(),
            notifications = NotificationManagerCompat.from(context).areNotificationsEnabled(),
            device = "${Build.MANUFACTURER} ${Build.MODEL} · Android ${Build.VERSION.RELEASE}".take(100),
        )
        orNull { c.api.heartbeat(body) }
    }
}
```

### When it is sent

| Where | Change |
|---|---|
| `TrackingService` | `companion object { @Volatile var isRunning = false }`; `true` in `onCreate`, `false` in `onDestroy`. Send on start, and every 15 min in the minute ticker (`if (minutes % 15 == 0)`) |
| `TrackingService` GPS switch | Receiver below: send at once + warn the employee |
| `ReminderWorker` (Step 11) | `Heartbeat.send(applicationContext)` at the top of `doWork()` (covers a killed service) |
| `punch()` (Step 11) | `Heartbeat.send(context)` after starting / stopping tracking (check-in, break, check-out → alerts resolve at once) |
| `MainActivity` | `LifecycleResumeEffect` / `onResume` → `Heartbeat.send()` (permission may have been changed in Settings) |

- Not the same as Step 9's `is_heartbeat` **points** (location keep-alives in the point upload). Those count as a point and as contact; this call reports phone state only. Any API call, points included, updates `last_contact_at`.
- Best effort, not queued: it's a direct call, so it stays outside `UploadWorker` (every *upload* goes through `UploadWorker.enqueue()`). 403 / 426 (password change / app update, Step 9.5) → simply skipped.
- After a reboot, app update or OS kill the service is not running while the employee is still checked in ("Tap to resume tracking" waiting) → `tracking: false` → **Tracking stopped**, so the manager can call.
- "Permission" means fine location only (the app never has background location). Notifications off doesn't stop tracking, so it is shown on the Employees page, not alerted.

### GPS switched off while tracking

In `TrackingService`:

```kotlin
private val gpsReceiver = object : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val on = LocationManagerCompat.isLocationEnabled(getSystemService(LocationManager::class.java))
        if (on) NotificationManagerCompat.from(this@TrackingService).cancel(GPS_OFF_ID) else notifyGpsOff()
        scope.launch { Heartbeat.send(this@TrackingService) }
    }
}

override fun onCreate() {
    super.onCreate()
    isRunning = true
    ContextCompat.registerReceiver(this, gpsReceiver,
        IntentFilter(LocationManager.PROVIDERS_CHANGED_ACTION), ContextCompat.RECEIVER_NOT_EXPORTED)
}

// in onDestroy(): unregisterReceiver(gpsReceiver); isRunning = false

@SuppressLint("MissingPermission")
private fun notifyGpsOff() {
    NotificationManagerCompat.from(this).notify(GPS_OFF_ID,
        NotificationCompat.Builder(this, App.CHANNEL_DUTY)
            .setSmallIcon(R.drawable.ic_stat_tracking)
            .setContentTitle("Location is off")
            .setContentText("You're on duty. Turn location on so your route is recorded.")
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .setContentIntent(PendingIntent.getActivity(this, 1,
                Intent(Settings.ACTION_LOCATION_SOURCE_SETTINGS), PendingIntent.FLAG_IMMUTABLE))
            .build())
}
// companion: private const val GPS_OFF_ID = 7
```

System broadcasts still arrive with `RECEIVER_NOT_EXPORTED`. The receiver lives only while tracking runs, so there are no background-broadcast limits.

### Consent text (Step 9.14)

Add: "The app also shares whether location is on, battery level and app status with your employer while you are on duty, so problems with tracking can be fixed." Bump `tracker.privacy_version` (Step 4).

---

## 12.11 Not covered (later)

| Item | Where |
|---|---|
| Web push / phone pop-ups for managers (PWA) | Add if bell + email isn't enough |
| Outside assigned area | Needs territories (design U2) |
| Per-staff alert preferences (which types, quiet hours) | Add when asked |
| SMS / WhatsApp alerts | Paid services; not in the free stack |

---

## 12.12 Tests

`tests/Feature/AlertTest.php`:

```php
<?php

namespace Tests\Feature;

use App\Models\Alert;
use App\Models\Employee;
use App\Models\Holiday;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;
use Laravel\Sanctum\Sanctum;
use Spatie\Permission\Models\Role;
use Tests\TestCase;

class AlertTest extends TestCase
{
    use RefreshDatabase;

    private Employee $employee;

    private User $manager;

    protected function setUp(): void
    {
        parent::setUp();
        $this->travelTo(Carbon::parse('2026-12-04 10:00', 'Asia/Kolkata'));   // Friday, working day
        $this->employee = Employee::create(['name' => 'Rahul', 'phone' => '9000000001', 'password' => 'x']);

        Role::findOrCreate('super_admin', 'web');                               // passes every check (Step 7 gate)
        $this->manager = User::create(['name' => 'M', 'email' => 'm@example.com', 'password' => 'x', 'is_active' => true]);
        $this->manager->assignRole('super_admin');
    }

    private function record(string $type, int $minutesAgo): void
    {
        $this->employee->attendances()->create([
            'uuid' => (string) Str::uuid(), 'type' => $type, 'at' => now()->subMinutes($minutesAgo),
            'lat' => 22.57, 'lng' => 88.36,
        ]);
    }

    private function heartbeat(array $override = [])
    {
        Sanctum::actingAs($this->employee);

        return $this->postJson('http://'.config('app.api_domain').'/heartbeat', array_merge([
            'at' => now()->getTimestampMs(), 'gps_on' => true, 'permission' => 'granted', 'precise' => true,
            'tracking' => true, 'checked_in' => true, 'on_break' => false, 'battery' => 80, 'pending_points' => 0,
        ], $override), ['X-App-Version' => '12']);
    }

    public function test_gps_off_is_critical_notifies_staff_once_and_resolves(): void
    {
        $this->heartbeat(['gps_on' => false])->assertNoContent();
        $this->heartbeat(['gps_on' => false]);                              // still off: no duplicate

        $alert = Alert::sole();
        $this->assertSame(['gps_off', 'critical'], [$alert->type, $alert->severity]);
        $this->assertSame(1, $this->manager->notifications()->count());

        $this->heartbeat();                                                 // switched back on
        $this->assertNotNull($alert->fresh()->resolved_at);
    }

    public function test_no_phone_alerts_while_on_break(): void
    {
        $this->heartbeat(['gps_on' => false, 'tracking' => false, 'on_break' => true])->assertNoContent();
        $this->assertSame(0, Alert::count());
    }

    public function test_offline_raised_and_resolved_by_the_check(): void
    {
        $this->record('in', 60);
        $this->employee->forceFill(['last_contact_at' => now()->subMinutes(40), 'last_seen_at' => now()->subMinutes(40)])->save();

        $this->artisan('alerts:check')->assertSuccessful();
        $offline = Alert::where('type', 'offline')->sole();

        $this->employee->forceFill(['last_contact_at' => now(), 'last_seen_at' => now()])->save();
        $this->artisan('alerts:check');
        $this->assertNotNull($offline->fresh()->resolved_at);
    }

    public function test_not_checked_in_only_on_working_days(): void
    {
        $this->artisan('alerts:check');                                     // Friday 10:00
        $this->assertTrue(Alert::where('type', 'not_checked_in')->exists());

        Alert::query()->delete();
        $this->travelTo(Carbon::parse('2026-12-06 10:00', 'Asia/Kolkata'));  // Sunday (weekly off seeded by the 11.6 migration)
        $this->artisan('alerts:check');
        $this->assertFalse(Alert::where('type', 'not_checked_in')->exists());
    }

    public function test_long_break_is_reported_and_resolves_when_it_ends(): void
    {
        $this->record('in', 200);
        $this->record('break_start', 95);
        $this->employee->forceFill(['last_contact_at' => now()])->save();

        $this->artisan('alerts:check');
        $alert = Alert::where('type', 'long_break')->sole();
        $this->assertSame('warning', $alert->severity);

        $this->record('break_end', 0);
        $this->artisan('alerts:check');
        $this->assertNotNull($alert->fresh()->resolved_at);
    }

    public function test_info_alerts_do_not_notify(): void
    {
        $this->employee->raiseAlert('late_check_in', 'Checked in 40 min late');

        $this->assertSame(1, Alert::count());
        $this->assertSame(0, $this->manager->notifications()->count());
    }

    public function test_not_checked_in_resolves_after_duty_end_and_fires_again_next_day(): void
    {
        $this->artisan('alerts:check');                                         // Fri 10:00, absent
        $friday = Alert::where('type', 'not_checked_in')->sole();

        $this->travelTo(Carbon::parse('2026-12-04 20:00', 'Asia/Kolkata'));   // after duty end
        $this->artisan('alerts:check');
        $this->assertNotNull($friday->fresh()->resolved_at);

        $this->travelTo(Carbon::parse('2026-12-07 10:00', 'Asia/Kolkata'));   // Monday, still absent
        $this->artisan('alerts:check');
        $this->assertSame(2, Alert::where('type', 'not_checked_in')->count());
    }

    public function test_no_not_checked_in_alert_on_leave(): void
    {
        Holiday::create(['type' => 'once', 'date' => '2026-12-04', 'employee_id' => $this->employee->id, 'reason' => 'Sick']);

        $this->artisan('alerts:check');
        $this->assertFalse(Alert::where('type', 'not_checked_in')->exists());
    }

    public function test_long_stop_at_unknown_place(): void
    {
        $this->record('in', 120);
        $this->employee->forceFill(['last_contact_at' => now(), 'last_seen_at' => now()])->save();
        $this->employee->stops()->create(['start_at' => now()->subMinutes(65), 'end_at' => now(), 'duration_sec' => 65 * 60,
            'lat' => 22.57, 'lng' => 88.36]);

        $this->artisan('alerts:check');
        $this->assertSame('warning', Alert::where('type', 'long_stop')->sole()->severity);
    }

    public function test_no_location_when_phone_is_in_contact_but_sends_no_points(): void
    {
        $this->record('in', 60);
        $this->employee->forceFill(['last_contact_at' => now(), 'last_seen_at' => now()->subMinutes(25),
            'device_state' => ['gps_on' => true, 'pending_points' => 0]])->save();

        $this->artisan('alerts:check');
        $alert = Alert::where('type', 'no_location')->sole();
        $this->assertFalse(Alert::where('type', 'offline')->exists());

        $this->employee->forceFill(['last_seen_at' => now()])->save();
        $this->artisan('alerts:check');
        $this->assertNotNull($alert->fresh()->resolved_at);
    }

    public function test_daily_dedupe_is_the_ist_calendar_day_of_the_event(): void
    {
        $at = fn (string $t) => Carbon::parse($t, 'Asia/Kolkata');
        $this->employee->raiseAlert('late_check_in', 'late', at: $at('2026-12-04 09:40'), dedupeMinutes: Alert::PER_DAY);
        $this->employee->raiseAlert('late_check_in', 'late', at: $at('2026-12-04 23:50'), dedupeMinutes: Alert::PER_DAY); // same day
        $this->employee->raiseAlert('late_check_in', 'late', at: $at('2026-12-05 00:10'), dedupeMinutes: Alert::PER_DAY); // next IST day

        $this->assertSame(2, Alert::where('type', 'late_check_in')->count());
        $this->assertSame('2026-12-04 09:40', Alert::oldest('occurred_at')->first()->occurred_at->tz('Asia/Kolkata')->format('Y-m-d H:i'));
    }

    public function test_rolling_dedupe_and_key(): void
    {
        $this->employee->raiseAlert('mock_location', 'fake');
        $this->employee->raiseAlert('mock_location', 'fake', at: now()->addMinutes(30));    // within the hour
        $this->employee->raiseAlert('mock_location', 'fake', at: now()->addMinutes(90));
        $this->assertSame(2, Alert::where('type', 'mock_location')->count());

        $this->employee->raiseAlert('visit_far_from_store', 'far', key: 'visit:1');
        $this->employee->raiseAlert('visit_far_from_store', 'far', at: now()->addDay(), key: 'visit:1'); // once per key
        $this->assertSame(1, Alert::where('type', 'visit_far_from_store')->count());
    }

    public function test_check_run_sends_one_digest_notification(): void
    {
        Employee::create(['name' => 'Priya', 'phone' => '9000000002', 'password' => 'x']);

        $this->artisan('alerts:check');                                     // both not checked in

        $this->assertSame(2, Alert::where('type', 'not_checked_in')->count());
        $this->assertSame(1, $this->manager->notifications()->count());
    }

    public function test_no_late_alert_on_an_off_day(): void
    {
        $this->travelTo(Carbon::parse('2026-12-06 11:00', 'Asia/Kolkata'));  // Sunday
        Storage::fake('local');
        Sanctum::actingAs($this->employee);
        $this->post('http://'.config('app.api_domain').'/attendance', [
            'data' => json_encode(['uuid' => (string) Str::uuid(), 'type' => 'in', 'at' => now()->getTimestampMs(),
                'lat' => 22.57, 'lng' => 88.36]),
            'selfie' => UploadedFile::fake()->image('s.jpg'),
        ], ['Accept' => 'application/json', 'X-App-Version' => '12'])->assertCreated();

        $this->assertFalse(Alert::where('type', 'late_check_in')->exists());
    }
}
```

```bash
php artisan test --filter='AlertTest|ApiLocationTest|VisitApiTest|AttendanceApiTest'
```

Step 5's `test_mock_location_raises_one_alert_per_hour` keeps passing (event alert, 60-min dedupe around `at`).

### Real phone

| Test | Expected |
|---|---|
| Checked in, switch location off | Employee sees "Location is off" at once; admin bell "Location turned off · Rahul" within seconds; switch on → alert Resolved |
| Settings → Location permission → "Don't allow" (or turn off "Precise") | Next heartbeat (open app or ≤ 15 min): "Location permission removed" |
| Force-stop the app from Settings while checked in | Within ~15–30 min: "Tracking stopped" (worker heartbeat) or "Offline" (if the phone kills everything) |
| Airplane mode 35 min while checked in | "Offline" after ~30–35 min; resolved after reconnect |
| Sit 65 min at an unknown place | "Long stop" (not at a customer, not on break) |
| Break 95 min | "Long break" warning; resolved on End break |
| Don't check in by 09:30 on a working day | "Not checked in"; none on Sunday / holidays / leave; resolved after duty end, again next working day |
| Check in 09:40 | "Late check-in" in the Alerts page only (info, no bell) |
| `ALERT_EMAIL_CRITICAL=true`, fake GPS | Email to managers; phone upload not slowed down |

---

## 12.13 Done when

- [ ] Migrations run (alert fields, employee device state, notifications table); `config/alerts.php`
- [ ] `raiseAlert()` with severity, event time `at`, `key`, IST-day dedupe, state dedupe and notifications; `resolveAlerts()`
- [ ] `/heartbeat` + last-contact middleware; GPS off / permission / tracking stopped raise and resolve
- [ ] `alerts:check` every 5 min (`withoutOverlapping(10)`, one digest notification per run): offline, no location, long stop, long break, not checked in (resolved outside the window, skipped on leave)
- [ ] Late check-in (working days only) and clock-changed alerts from attendance / visits
- [ ] Bell notifications for critical + warning (pruned after 30 days); Alerts page with filters incl. Active; optional critical email
- [ ] Employees page shows phone status
- [ ] App sends heartbeats (service, worker, punch, app open) and warns the employee when GPS is switched off
- [ ] `AlertTest` and earlier tests pass; real-phone checks done
