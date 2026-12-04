# Step 11 — Attendance (Selfie Check-in / Check-out)

The employee checks in with a selfie + GPS, which starts tracking; takes breaks that pause tracking; checks out (GPS only, no selfie by default), which stops it. Works offline. Admin sees a daily attendance page: present, late, absent, off day, auto check-out, worked hours, selfies and location, and can add a record by hand.

**Prerequisites:** Steps 3–10. The `attendances` table exists (Step 3); this step adds columns.

**Replaces:** the temporary **Start duty / End duty** buttons from Step 9.

---

## 11.1 Flow

```
Home: [ Check in ]
  │  GPS fix (≤ 20 s)  ── office required and too far? → "You are 2.1 km from the office" (stop)
  │  front camera selfie (system camera)
  │  saved on phone (works offline) ──► POST /attendance when online
  └─► tracking starts (TrackingService, Step 9)

         … duty …   [ Start break ] → pick type (Lunch / Tea / Prayer / Personal / Other)
                       GPS saved, tracking PAUSED · "Still on break?" every 30 min
                    [ End break ] → GPS saved, tracking resumes
                    at duty end: notification "Duty time is over — check out"
                    12 midnight IST, still checked in: day ends → automatic check-out, tracking stops

Home: [ Check out ]  GPS (no selfie) ──► tracking stops
```

| Decision | Choice | Why |
|---|---|---|
| Where can they check in | **Anywhere** by default; distance from the office recorded and shown. `OFFICE_REQUIRED=true` blocks check-in outside the office radius on the phone | Field staff often start from home or the first market. The office rule is a switch, not code |
| Offices | One office (`.env`) | Single company office today. Branches → add an `offices` table when needed |
| Selfie | **Check-in:** always. **Check-out:** none (`selfie_on_checkout = false`, decided). Set it to `true` to ask for a selfie when the employee taps **Check out**. Front camera, stamped with name, time + GPS. No check-out → automatic check-out at 12 midnight, no selfie | Proof the employee is the one holding the phone. Admin compares with the profile photo |
| Face match | **None** (admin looks) | Free stack, no biometric processing. On-device face *presence* check (ML Kit) can be added later |
| Selfie storage | **Private disk**, shown only to logged-in staff with attendance permission | Face photos are personal data; visit photos stay public (Step 8), selfies don't |
| Selfie retention | Files deleted after 180 days (record kept) | Privacy; same window as location points |
| Late | Check-in later than `duty_start + 15 min` → "Late 32 min" (counted from `duty_start`) | Common grace rule |
| Forgot check-out | Reminder at duty end. At **12 midnight Indian time** the day ends: server writes a check-out at 23:59:59 (`source = auto`), phone stops tracking. Admin sees **Auto check-out**, no worked hours (HR can add the real time) | Day always closes; a late-arriving real check-out (offline phone) still wins over the automatic one |
| Breaks | Any number, **no time limit**. Type required (Lunch, Tea, Prayer, Personal, Other + note). **Tracking paused** during the break; one GPS point at start and at end. Count + total minutes stored per day | Privacy during personal time; admin still sees where a break started and ended |
| Forgotten break | "Still on break? Tap to end break" every 30 min. Check-out or 12 midnight ends it automatically | Tracking is off during a break, so a forgotten break costs tracking data |
| Worked hours | Check-in → check-out **minus all breaks** | Matches the paused tracking |
| Early check-out | Check-out more than 15 min before duty end → "Early 40 min" | Pairs with Late |
| Half day | Worked < 4 h (config `half_day_min`) → status **Half day** | Payroll |
| Check-in reminder | Duty start + 10 min, not checked in, not an off day → notification "Not checked in yet" (once a day) | Fewer forgotten check-ins |
| Re-check-in same day | Allowed (checked out by mistake). Day = first check-in → last check-out | Simple, matches how people use it |
| Off days | Admin **Holiday calendar** (11.6): weekly offs (every Sunday, 2nd + 4th Saturday …), yearly holidays (26 Jan), one-time holidays (Diwali 2026), each with a reason. **No weekly off set → Sunday is off** | Company decides; no code change per year |
| Absent | No check-in on a working day | Off days never count as absent |
| Check-in on an off day | Allowed, flagged "Worked on off day" | Urgent work happens |
| Visits | Allowed without check-in (Step 10 unchanged). During a break: "End break and start visit?" | A visit has its own GPS + time; a visit is work, not a break |
| Overnight shifts | Not supported (duty must start and end on the same date) | Not needed now |

---

## 11.2 Server: migration

```bash
php artisan make:migration add_attendance_fields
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
        Schema::table('attendances', function (Blueprint $t) {
            $t->string('type', 12)->change();                  // in | out | break_start | break_end
            $t->string('break_type', 20)->nullable()->after('type');   // break_start: lunch | tea | prayer | personal | other
            $t->decimal('lat', 10, 7)->nullable()->change();   // admin-entered records have no location
            $t->decimal('lng', 10, 7)->nullable()->change();
            $t->boolean('is_mock')->default(false)->after('accuracy');
            $t->dateTime('location_at')->nullable()->after('is_mock');   // time of the GPS fix used
            $t->boolean('clock_suspect')->default(false)->after('location_at');
            $t->unsignedInteger('distance_from_office_m')->nullable()->after('clock_suspect');
            $t->string('source', 10)->default('app')->after('at');      // app | admin
            $t->string('note')->nullable()->after('source');            // required for admin records
            $t->foreignId('created_by_user_id')->nullable()->after('note')->constrained('users')->nullOnDelete();
        });
    }

    public function down(): void
    {
        Schema::table('attendances', function (Blueprint $t) {
            $t->dropConstrainedForeignId('created_by_user_id');
            $t->dropColumn(['break_type', 'is_mock', 'location_at', 'clock_suspect', 'distance_from_office_m', 'source', 'note']);
        });
    }
};
```

`app/Models/Attendance.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Attendance extends Model
{
    protected function casts(): array
    {
        return [
            'at' => 'datetime',
            'location_at' => 'datetime',
            'is_mock' => 'boolean',
            'clock_suspect' => 'boolean',
            'lat' => 'float',
            'lng' => 'float',
        ];
    }

    public function employee()
    {
        return $this->belongsTo(Employee::class);
    }

    public function createdBy()
    {
        return $this->belongsTo(User::class, 'created_by_user_id');
    }
}
```

---

## 11.3 Server: config

`config/attendance.php`:

```php
<?php

// Sent to the app in /login and /me (`attendance`), except the report-only keys.
return [
    // One office. Leave OFFICE_LAT empty for "no office" (no distance shown, no blocking).
    'office' => filled(env('OFFICE_LAT')) ? [
        'lat' => (float) env('OFFICE_LAT'),
        'lng' => (float) env('OFFICE_LNG'),
        'radius_m' => (int) env('OFFICE_RADIUS_M', 200),
    ] : null,
    'office_required' => (bool) env('OFFICE_REQUIRED', false),   // block check-in outside the radius (phone side)

    'selfie_on_checkout' => false,  // decided: check-out with GPS only

    'break_types' => [
        'lunch' => 'Lunch',
        'tea' => 'Tea',
        'prayer' => 'Prayer',
        'personal' => 'Personal',
        'other' => 'Other',          // note required on the phone
    ],
    'break_reminder_min' => 30,      // "Still on break?" every N minutes (no break limit)
    'checkin_reminder_min' => 10,    // "Not checked in yet" at duty start + N minutes

    // Report only (admin Daily page)
    'late_grace_min' => 15,
    'early_checkout_grace_min' => 15,
    'half_day_min' => 240,           // worked less than this → Half day
    'selfie_retention_days' => 180,
];
```

`.env`:

```dotenv
OFFICE_LAT=22.5726
OFFICE_LNG=88.3639
OFFICE_RADIUS_M=200
OFFICE_REQUIRED=false
```

Add to `AuthController::profile()` (Step 4):

```php
// use Illuminate\Support\Arr;
'attendance' => Arr::only(config('attendance'), [
        'office', 'office_required', 'selfie_on_checkout', 'break_types', 'break_reminder_min', 'checkin_reminder_min',
    ])
    + ['timezone' => config('app.display_timezone')],   // the day ends at 12 midnight in this zone
'attendance_today' => $employee->attendanceToday(),
```

`app/Models/Employee.php`:

```php
// use App\Models\Holiday; use App\Tracking\WorkCalendar;

/**
 * Restores "checked in" / "on break" after login on a new phone or reinstall (11.10);
 * off_reason + date for the Home card and the check-in reminder.
 */
public function attendanceToday(): array
{
    $now = now(config('app.display_timezone'));
    $today = $this->attendances()->where('at', '>=', $now->copy()->startOfDay()->utc());

    $last = (clone $today)->latest('at')->latest('id')->first(['type', 'at', 'break_type']);
    $checkedIn = in_array($last?->type, ['in', 'break_start', 'break_end'], true);
    $onBreak = $last?->type === 'break_start';

    return [
        'date' => $now->toDateString(),
        'checked_in' => $checkedIn,
        'since' => $checkedIn ? (clone $today)->where('type', 'in')->latest('at')->first(['at'])?->at->getTimestampMs() : null,
        'on_break_since' => $onBreak ? $last->at->getTimestampMs() : null,
        'break_type' => $onBreak ? $last->break_type : null,
        'off_reason' => WorkCalendar::offReason($now, Holiday::all()), // "Diwali" or null
    ];
}
```

---

## 11.4 Server: API

| Method | Path | Body | Response |
|---|---|---|---|
| POST | `/attendance` | multipart: `data` JSON + `selfie` file | `201 {id}` new · `200 {id}` same `uuid` again · `422` |

`data`:

```json
{
  "uuid": "0b9f3c4e-8a7d-4f0e-9a51-0b1e2f3a4b5c",
  "type": "in",
  "break_type": null,
  "note": null,
  "at": 1764820320000,
  "lat": 22.5726, "lng": 88.3639, "accuracy": 9,
  "is_mock": false,
  "location_at": 1764820310000,
  "clock_suspect": false
}
```

`type`: `in` · `out` · `break_start` (needs `break_type`; `note` for "other") · `break_end`. Selfie only with `in`.

`at` = server-anchored time from the phone (Step 9.7), like visits. Server sets `clock_suspect` too when `at` is in the future.

`app/Http/Controllers/Api/AttendanceController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Attendance;
use App\Tracking\DayAnalyzer;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

class AttendanceController extends Controller
{
    public function store(Request $request)
    {
        $payload = json_decode((string) $request->input('data'), true);
        abort_unless(is_array($payload), 422, 'Field "data" must be a JSON object.');

        $employee = $request->user();

        if ($existing = Attendance::where('uuid', $payload['uuid'] ?? '')->where('employee_id', $employee->id)->first()) {
            return response()->json(['id' => $existing->id]); // retry
        }

        $data = Validator::make($payload + ['selfie' => $request->file('selfie')], [
            'uuid' => ['required', 'uuid', 'unique:attendances,uuid'],
            'type' => ['required', 'in:in,out,break_start,break_end'],
            'break_type' => ['required_if:type,break_start', 'nullable', Rule::in(array_keys(config('attendance.break_types')))],
            'note' => ['nullable', 'string', 'max:255'],
            'at' => ['required', 'integer'],
            'lat' => ['required', 'numeric', 'between:-90,90'],
            'lng' => ['required', 'numeric', 'between:-180,180'],
            'accuracy' => ['nullable', 'numeric', 'min:0'],
            'is_mock' => ['nullable', 'boolean'],
            'location_at' => ['nullable', 'integer'],
            'clock_suspect' => ['nullable', 'boolean'],
            'selfie' => [
                Rule::requiredIf(($payload['type'] ?? null) === 'in'
                    || (($payload['type'] ?? null) === 'out' && config('attendance.selfie_on_checkout'))),
                'nullable', 'image', 'mimes:jpeg,png,webp', 'max:5120',
            ],
        ])->validate();

        $ms = fn (int $v) => Carbon::createFromTimestampMs($v)->utc();
        $office = config('attendance.office');

        $attendance = $employee->attendances()->create([
            'uuid' => $data['uuid'],
            'type' => $data['type'],
            'break_type' => $data['type'] === 'break_start' ? $data['break_type'] : null,
            'note' => $data['note'] ?? null,
            'at' => $ms($data['at']),
            'lat' => $data['lat'],
            'lng' => $data['lng'],
            'accuracy' => $data['accuracy'] ?? null,
            'is_mock' => (bool) ($data['is_mock'] ?? false),
            'location_at' => isset($data['location_at']) ? $ms($data['location_at']) : null,
            'clock_suspect' => (bool) ($data['clock_suspect'] ?? false)
                || $data['at'] > now()->addMinutes(5)->getTimestampMs(),
            'distance_from_office_m' => $office ? (int) round(DayAnalyzer::distance(
                ['lat' => $office['lat'], 'lng' => $office['lng']],
                ['lat' => (float) $data['lat'], 'lng' => (float) $data['lng']],
            )) : null,
            // Private disk: storage/app/private, never web-reachable (11.8 serves it to staff)
            'selfie_path' => isset($data['selfie'])
                ? $data['selfie']->store('attendance/'.now()->format('Y/m'), 'local')
                : null,
        ]);

        if ($attendance->is_mock) {
            $employee->raiseAlert('mock_location', 'Fake GPS at '.str_replace('_', ' ', $attendance->type));
        }

        return response()->json(['id' => $attendance->id], 201);
    }
}
```

`routes/api.php` — inside the `auth:sanctum` group:

```php
use App\Http\Controllers\Api\AttendanceController;

Route::post('/attendance', [AttendanceController::class, 'store'])->middleware('throttle:20,1');
```

> No server rule like "check-out needs a check-in first". The phone uploads oldest first, and a lost check-in shows up as **No check-in** on the admin page instead of a rejected check-out.

---

## 11.5 Server: day summary

`app/Tracking/AttendanceDay.php` — pure PHP (works with Eloquent models or plain objects with `type` and `at`):

```php
<?php

namespace App\Tracking;

use DateTimeImmutable;
use DateTimeInterface;
use DateTimeZone;

final class AttendanceDay
{
    /** Same-second ties (check-out during a break writes break_end + out together) */
    private const ORDER = ['in' => 0, 'break_end' => 1, 'break_start' => 2, 'out' => 3];

    /**
     * One employee, one local date.
     *
     * status: working | on_break | present | half_day | auto_checkout | absent | not_yet | off
     *
     * @param  iterable<object>  $records  objects with ->type, ->at (DateTimeInterface), ->source ('app'|'admin'|'auto'), ->break_type
     * @param  array{late_grace_min:int, early_checkout_grace_min:int, half_day_min:int}  $cfg
     * @param  ?string  $offReason  WorkCalendar::offReason() for $date; null = working day
     */
    public static function summarize(
        string $dutyStart, string $dutyEnd, iterable $records, string $date, string $tz,
        DateTimeInterface $now, array $cfg, ?string $offReason = null,
    ): array {
        $zone = new DateTimeZone($tz);
        $at = fn (string $time) => new DateTimeImmutable("$date $time", $zone);
        $local = fn (DateTimeInterface $t) => DateTimeImmutable::createFromInterface($t)->setTimezone($zone);
        $dayEnd = $at('00:00')->modify('+1 day')->getTimestamp();   // 12 midnight
        $isAuto = fn (object $r) => ($r->source ?? 'app') === 'auto';

        $list = [];
        foreach ($records as $r) {
            $list[] = $r;
        }
        usort($list, fn ($a, $b) => [$a->at->getTimestamp(), self::ORDER[$a->type]] <=> [$b->at->getTimestamp(), self::ORDER[$b->type]]);

        // Real actions only: the midnight auto records (11.7) never beat real ones that arrived late
        $real = array_values(array_filter($list, fn ($r) => ! $isAuto($r)));

        $in = $out = null;
        foreach ($real as $r) {
            if ($r->type === 'in' && ! $in) {
                $in = $r;                       // first check-in
            } elseif ($r->type === 'out' && $in) {
                $out = $r;                      // last check-out after it
            }
        }

        $start = $at($dutyStart);
        $result = [
            'status' => null,
            'in' => $in ? $local($in->at) : null,
            'out' => $out ? $local($out->at) : null,
            'worked_min' => null,
            'late_min' => null,
            'early_min' => null,
            'breaks' => [],                     // [type, start, end, min, ended: app|auto|open]
            'break_min' => 0,
            'off_reason' => $offReason,
            'records' => $list,
        ];

        if (! $in) {
            $result['status'] = match (true) {
                $offReason !== null => 'off',
                $now->getTimestamp() < $start->getTimestamp() + $cfg['late_grace_min'] * 60 => 'not_yet',
                default => 'absent',
            };

            return $result;
        }

        $late = intdiv($in->at->getTimestamp() - $start->getTimestamp(), 60);
        if ($late > $cfg['late_grace_min']) {
            $result['late_min'] = $late;
        }

        // Breaks: break_start … next break_end (or check-out). Still open → until now / midnight.
        $addBreak = function (object $from, ?object $to) use (&$result, $local, $now, $dayEnd, $isAuto) {
            $toTs = $to ? $to->at->getTimestamp() : min($now->getTimestamp(), $dayEnd);
            $result['breaks'][] = [
                'type' => $from->break_type ?? null,
                'start' => $local($from->at),
                'end' => $to ? $local($to->at) : null,
                'min' => intdiv(max(0, $toTs - $from->at->getTimestamp()), 60),
                'ended' => $to ? ($isAuto($to) ? 'auto' : 'app') : 'open',
            ];
        };
        $open = null;
        foreach ($list as $r) {
            if ($r->type === 'break_start') {
                $open ??= $r;
            } elseif ($open && in_array($r->type, ['break_end', 'out'], true)) {
                $addBreak($open, $r);
                $open = null;
            }
        }
        if ($open) {
            $addBreak($open, null);
        }
        $result['break_min'] = array_sum(array_column($result['breaks'], 'min'));

        if ($out && end($real)->type === 'out') {
            $worked = max(0, intdiv($out->at->getTimestamp() - $in->at->getTimestamp(), 60) - $result['break_min']);
            $result['worked_min'] = $worked;
            $result['status'] = $worked < $cfg['half_day_min'] ? 'half_day' : 'present';

            $early = intdiv($at($dutyEnd)->getTimestamp() - $out->at->getTimestamp(), 60);
            if ($early > $cfg['early_checkout_grace_min']) {
                $result['early_min'] = $early;
            }
        } else {
            // Still checked in: working / on break until 12 midnight, then the day is closed automatically
            $result['status'] = match (true) {
                $now->getTimestamp() >= $dayEnd => 'auto_checkout',
                $open !== null => 'on_break',
                default => 'working',
            };
        }

        return $result;
    }
}
```

> `ponytail:` worked time = first check-in → last check-out (breaks between a check-out and a re-check-in count as worked). Add per-pair sums if HR asks for break deductions.

---

## 11.6 Holiday calendar (admin)

Admin decides which days are off, month by month. Three kinds of rule, each with a reason:

| Kind | Example | Stored |
|---|---|---|
| **Weekly off** (permanent) | Every Sunday · 2nd and 4th Saturday | `type = weekly`, `day_of_week`, `weeks` (empty = every week) |
| **Every year** (permanent) | 26 Jan Republic Day · 15 Aug Independence Day | `type = annual`, `date` (only month + day are used) |
| **One time** | 8 Nov 2026 Diwali · election day | `type = once`, `date` |

**Default:** while no weekly-off rule exists, **every Sunday is off** ("Weekly off (Sunday, default)"). As soon as admin adds any weekly rule, the rules decide. To keep Sunday off and add 2nd/4th Saturday, add both rules.

A date can match several rules; the shown reason is one-time → every year → weekly.

### Migration

```bash
php artisan make:migration create_holidays_table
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
        Schema::create('holidays', function (Blueprint $t) {
            $t->id();
            $t->string('type', 10);                              // weekly | annual | once
            $t->unsignedTinyInteger('day_of_week')->nullable();  // weekly: 0 = Sunday … 6 = Saturday
            $t->json('weeks')->nullable();                       // weekly: [2, 4] = 2nd + 4th only; empty = every week
            $t->date('date')->nullable();                        // once: that date · annual: month + day, every year
            $t->string('reason');
            $t->foreignId('created_by_user_id')->nullable()->constrained('users')->nullOnDelete();
            $t->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('holidays');
    }
};
```

### Model

`app/Models/Holiday.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Holiday extends Model
{
    public const DAYS = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];

    public const TYPES = ['weekly' => 'Weekly off', 'annual' => 'Every year', 'once' => 'One time'];

    protected function casts(): array
    {
        return ['date' => 'date', 'weeks' => 'array', 'day_of_week' => 'integer'];
    }

    public function createdBy()
    {
        return $this->belongsTo(User::class, 'created_by_user_id');
    }

    /** "Every Sunday" · "2nd, 4th Saturday" · "26 Jan, every year" · "8 Nov 2026" */
    public function describe(): string
    {
        return match ($this->type) {
            'weekly' => $this->weeks
                ? collect($this->weeks)->sort()->map(fn ($n) => [1 => '1st', '2nd', '3rd', '4th', '5th'][$n])->join(', ')
                    .' '.self::DAYS[$this->day_of_week]
                : 'Every '.self::DAYS[$this->day_of_week],
            'annual' => $this->date->format('j M').', every year',
            default => $this->date->format('j M Y'),
        };
    }
}
```

### Rule matching (pure PHP)

`app/Tracking/WorkCalendar.php`:

```php
<?php

namespace App\Tracking;

use DateTimeInterface;

final class WorkCalendar
{
    /**
     * The rule that makes $date an off day, or null for a working day.
     * Priority: one time → every year → weekly. No weekly rule at all → Sunday is off (default).
     *
     * @param  DateTimeInterface  $date  in the company time zone
     * @param  iterable<object>  $rules  Holiday models (or objects with type, day_of_week, weeks, date, reason)
     */
    public static function offRule(DateTimeInterface $date, iterable $rules): ?object
    {
        $once = $annual = $weekly = null;
        $hasWeekly = false;
        $dow = (int) $date->format('w');                       // 0 = Sunday
        $nth = intdiv((int) $date->format('j') - 1, 7) + 1;    // 1st … 5th of this weekday in the month

        foreach ($rules as $r) {
            if ($r->type === 'once' && $r->date->format('Y-m-d') === $date->format('Y-m-d')) {
                $once ??= $r;
            } elseif ($r->type === 'annual' && $r->date->format('m-d') === $date->format('m-d')) {
                $annual ??= $r;
            } elseif ($r->type === 'weekly') {
                $hasWeekly = true;
                if ((int) $r->day_of_week === $dow && (empty($r->weeks) || in_array($nth, $r->weeks))) {
                    $weekly ??= $r;
                }
            }
        }

        if (! $hasWeekly && $dow === 0) {
            $weekly = (object) ['id' => null, 'type' => 'weekly', 'reason' => 'Weekly off (Sunday, default)'];
        }

        return $once ?? $annual ?? $weekly;
    }

    public static function offReason(DateTimeInterface $date, iterable $rules): ?string
    {
        return self::offRule($date, $rules)?->reason;
    }
}
```

Used by the Daily attendance page (status **Off · Diwali**, never Absent), `/me` (`attendance_today.off_reason` → Home card "Today is off · Diwali") and later by alerts and reports.

> `ponytail:` `Holiday::all()` on each use. A company has tens of rules; cache only if this ever shows up in profiling.

### Admin pages

```bash
php artisan make:filament-resource Holiday
```

Navigation: label **Holidays**, group **Attendance**. Permissions: `holiday` resource in the Step 7 matrix (HR all, Manager view).

| Page | Route | Content |
|---|---|---|
| **Calendar** (index) | `/holidays` | Month grid, off days tinted with their reason. Previous / next month. Click a working day → add holiday (one time, or tick "every year"). Click a one-time / yearly holiday → remove (confirm) |
| **List** | `/holidays/list` | All rules: reason, kind, when ("2nd, 4th Saturday"), added by. Create / edit / delete — weekly offs are managed here |

`HolidayResource::getPages()`:

```php
return [
    'index' => Pages\HolidayCalendar::route('/'),
    'list' => Pages\ListHolidays::route('/list'),
    'create' => Pages\CreateHoliday::route('/create'),
    'edit' => Pages\EditHoliday::route('/{record}/edit'),
];
```

Form (Filament v4: `Get` is `Filament\Schemas\Components\Utilities\Get`; v3: `Filament\Forms\Get`):

```php
Radio::make('type')
    ->options([
        'weekly' => 'Weekly off (permanent)',
        'annual' => 'Every year on this date (permanent)',
        'once' => 'One time (this date only)',
    ])
    ->descriptions([
        'weekly' => 'e.g. every Sunday, or 2nd and 4th Saturday',
        'annual' => 'e.g. 26 January, 15 August',
        'once' => 'e.g. Diwali this year, election day',
    ])
    ->default('once')->required()->live(),
Select::make('day_of_week')->label('Day')
    ->options(Holiday::DAYS)
    ->visible(fn (Get $get) => $get('type') === 'weekly')
    ->required(fn (Get $get) => $get('type') === 'weekly'),
CheckboxList::make('weeks')->label('Only these weeks of the month')
    ->options([1 => '1st', 2 => '2nd', 3 => '3rd', 4 => '4th', 5 => '5th'])->columns(5)
    ->helperText('Leave all unticked for every week.')
    ->visible(fn (Get $get) => $get('type') === 'weekly'),
DatePicker::make('date')
    ->visible(fn (Get $get) => $get('type') !== 'weekly')
    ->required(fn (Get $get) => $get('type') !== 'weekly'),
TextInput::make('reason')->required()->maxLength(255)
    ->placeholder('Weekly off · Republic Day · Diwali'),
```

`CreateHoliday`:

```php
protected function mutateFormDataBeforeCreate(array $data): array
{
    $data['created_by_user_id'] = auth()->id();

    return $data;
}
```

List table:

```php
->columns([
    TextColumn::make('reason')->searchable(),
    TextColumn::make('type')->badge()->formatStateUsing(fn (string $state) => Holiday::TYPES[$state]),
    TextColumn::make('when')->state(fn (Holiday $h) => $h->describe()),
    TextColumn::make('createdBy.name')->label('Added by')->placeholder('—'),
])
->defaultSort('type')
```

### Calendar page

`app/Filament/Resources/Holidays/Pages/HolidayCalendar.php`:

```php
<?php

namespace App\Filament\Resources\Holidays\Pages;

use App\Filament\Resources\Holidays\HolidayResource;
use App\Models\Holiday;
use App\Tracking\WorkCalendar;
use Filament\Actions\Action;
use Filament\Forms\Components\TextInput;
use Filament\Forms\Components\Toggle;
use Filament\Resources\Pages\Page;
use Illuminate\Support\Carbon;
use Livewire\Attributes\Url;

class HolidayCalendar extends Page
{
    protected static string $resource = HolidayResource::class;

    protected string $view = 'filament.holidays.calendar';

    #[Url]
    public ?string $month = null; // Y-m

    public function mount(): void
    {
        $this->month ??= now(config('app.display_timezone'))->format('Y-m');
    }

    public function getTitle(): string
    {
        return 'Holidays · '.Carbon::parse($this->month.'-01')->format('F Y');
    }

    /** Monday-first grid covering the whole month. */
    public function days(): array
    {
        $tz = config('app.display_timezone');
        $rules = Holiday::all();
        $first = Carbon::parse($this->month.'-01', $tz);
        $last = $first->copy()->endOfMonth()->endOfWeek(Carbon::SUNDAY);
        $today = now($tz)->toDateString();

        $days = [];
        for ($d = $first->copy()->startOfWeek(Carbon::MONDAY); $d <= $last; $d->addDay()) {
            $days[] = [
                'date' => $d->copy(),
                'in_month' => $d->month === $first->month,
                'today' => $d->toDateString() === $today,
                'rule' => WorkCalendar::offRule($d, $rules),
            ];
        }

        return $days;
    }

    protected function getHeaderActions(): array
    {
        $shift = fn (int $months) => fn () => $this->month = Carbon::parse($this->month.'-01')->addMonths($months)->format('Y-m');

        return [
            Action::make('previous')->label('Previous month')->icon('heroicon-o-chevron-left')->color('gray')->action($shift(-1)),
            Action::make('next')->label('Next month')->icon('heroicon-o-chevron-right')->color('gray')->action($shift(1)),
            Action::make('list')->label('All rules & weekly offs')->url(HolidayResource::getUrl('list')),
        ];
    }

    public function addHolidayAction(): Action
    {
        return Action::make('addHoliday')
            ->modalHeading(fn (array $arguments) => 'Holiday on '.Carbon::parse($arguments['date'])->format('D, j M Y'))
            ->schema([
                TextInput::make('reason')->required()->maxLength(255),
                Toggle::make('every_year')->label('Repeats every year on this date'),
            ])
            ->action(function (array $data, array $arguments) {
                abort_unless(auth()->user()->can('create', Holiday::class), 403);

                Holiday::create([
                    'type' => $data['every_year'] ? 'annual' : 'once',
                    'date' => $arguments['date'],
                    'reason' => $data['reason'],
                    'created_by_user_id' => auth()->id(),
                ]);
            });
    }

    public function removeHolidayAction(): Action
    {
        return Action::make('removeHoliday')
            ->requiresConfirmation()
            ->color('danger')
            ->modalHeading(fn (array $arguments) => 'Remove "'.Holiday::find($arguments['id'])?->reason.'"?')
            ->action(function (array $arguments) {
                $holiday = Holiday::findOrFail($arguments['id']);
                abort_unless(auth()->user()->can('delete', $holiday), 403);
                $holiday->delete();
            });
    }
}
```

`resources/views/filament/holidays/calendar.blade.php` (inline styles: Filament only ships the Tailwind classes it uses itself):

```blade
<x-filament-panels::page>
    @php($canEdit = auth()->user()->can('create', \App\Models\Holiday::class))

    <div style="display:grid; grid-template-columns:repeat(7, minmax(0, 1fr)); gap:4px;">
        @foreach (['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'] as $name)
            <div style="padding:4px; font-weight:600; text-align:center; font-size:13px;">{{ $name }}</div>
        @endforeach

        @foreach ($this->days() as $day)
            @php
                $rule = $day['rule'];
                $click = ! $canEdit ? null : match (true) {
                    $rule === null => "mountAction('addHoliday', { date: '{$day['date']->toDateString()}' })",
                    in_array($rule->type, ['once', 'annual'], true) => "mountAction('removeHoliday', { id: {$rule->id} })",
                    default => null, // weekly offs: edit in the list
                };
            @endphp
            <button type="button"
                    @if ($click) wire:click="{{ $click }}" @else disabled @endif
                    aria-label="{{ $day['date']->format('l j F') }}: {{ $rule?->reason ?? 'working day' }}"
                    style="min-height:72px; padding:6px; text-align:left; vertical-align:top; border-radius:8px;
                           border:1px solid rgba(127,127,127,.3); background:{{ $rule ? 'rgba(220,38,38,.14)' : 'transparent' }};
                           opacity:{{ $day['in_month'] ? 1 : .4 }}; cursor:{{ $click ? 'pointer' : 'default' }};
                           {{ $day['today'] ? 'outline:2px solid #7C3AED;' : '' }}">
                <div style="font-weight:600;">{{ $day['date']->day }}</div>
                @if ($rule)
                    <div style="font-size:12px; line-height:1.3;">{{ $rule->reason }}</div>
                @endif
            </button>
        @endforeach
    </div>

    <p style="font-size:13px;">
        Click a working day to add a holiday · click a holiday to remove it · weekly offs are changed in “All rules”.
        With no weekly off saved, every Sunday is off.
    </p>
</x-filament-panels::page>
```

### Test — `tests/Unit/WorkCalendarTest.php`

```php
<?php

namespace Tests\Unit;

use App\Tracking\WorkCalendar;
use DateTimeImmutable;
use PHPUnit\Framework\TestCase;

class WorkCalendarTest extends TestCase
{
    private function d(string $date): DateTimeImmutable
    {
        return new DateTimeImmutable($date);
    }

    private function rule(string $type, string $reason, ?int $dow = null, ?array $weeks = null, ?string $date = null): object
    {
        return (object) ['id' => 1, 'type' => $type, 'reason' => $reason, 'day_of_week' => $dow,
            'weeks' => $weeks, 'date' => $date ? $this->d($date) : null];
    }

    public function test_sunday_is_off_by_default(): void
    {
        $this->assertSame('Weekly off (Sunday, default)', WorkCalendar::offReason($this->d('2026-12-06'), []));
        $this->assertNull(WorkCalendar::offReason($this->d('2026-12-07'), []));   // Monday
    }

    public function test_weekly_rules_replace_the_default(): void
    {
        $rules = [$this->rule('weekly', '2nd/4th Saturday', dow: 6, weeks: [2, 4])];

        $this->assertSame('2nd/4th Saturday', WorkCalendar::offReason($this->d('2026-12-12'), $rules)); // 2nd Sat
        $this->assertSame('2nd/4th Saturday', WorkCalendar::offReason($this->d('2026-12-26'), $rules)); // 4th Sat
        $this->assertNull(WorkCalendar::offReason($this->d('2026-12-19'), $rules));                     // 3rd Sat
        $this->assertNull(WorkCalendar::offReason($this->d('2026-12-06'), $rules));                     // Sunday no longer default
    }

    public function test_every_year_and_one_time(): void
    {
        $rules = [
            $this->rule('weekly', 'Weekly off', dow: 0),
            $this->rule('annual', 'Republic Day', date: '2020-01-26'),
            $this->rule('once', 'Diwali', date: '2026-11-08'),
        ];

        $this->assertSame('Republic Day', WorkCalendar::offReason($this->d('2027-01-26'), $rules));
        $this->assertSame('Diwali', WorkCalendar::offReason($this->d('2026-11-08'), $rules)); // a Sunday: one-time reason wins
        $this->assertNull(WorkCalendar::offReason($this->d('2027-11-08'), $rules));
    }
}
```

---

## 11.7 Server: midnight auto check-out + selfie cleanup

`routes/console.php`:

```php
use App\Models\Attendance;
use App\Models\Employee;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Schedule;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;

// The day ends at 12 midnight (Indian time, app.display_timezone). Anyone still checked in from an
// earlier day gets a check-out at 23:59:59 of that day. Every 15 min, so a missed cron run or a
// check-in uploaded late from an offline phone is still closed.
Artisan::command('attendance:auto-checkout', function () {
    $tz = config('app.display_timezone');
    $todayStart = now($tz)->startOfDay();
    $count = 0;

    foreach (Employee::pluck('id') as $employeeId) {
        $last = Attendance::where('employee_id', $employeeId)->latest('at')->first();
        if (! in_array($last?->type, ['in', 'break_start', 'break_end'], true) || $last->at->gte($todayStart)) {
            continue; // checked out, or checked in today (still working)
        }

        $close = fn (string $type, string $note) => Attendance::create([
            'uuid' => (string) Str::uuid(),
            'employee_id' => $employeeId,
            'type' => $type,
            'at' => $last->at->copy()->tz($tz)->endOfDay()->startOfSecond()->utc(),
            'source' => 'auto',
            'note' => $note,
        ]);
        if ($last->type === 'break_start') {
            $close('break_end', 'Break not ended by 12 midnight');
        }
        $close('out', 'No check-out by 12 midnight');
        $count++;
    }

    $this->info("{$count} automatic check-outs");
})->purpose('Close attendance days still open after 12 midnight');

Schedule::command('attendance:auto-checkout')->everyFifteenMinutes()->withoutOverlapping();
```

The admin page doesn't depend on this record: `AttendanceDay` already shows **Auto check-out** for any day still open after midnight. The record makes exports and the raw list complete.

> `ponytail:` checks only each employee's latest record. If an offline phone uploads yesterday's check-in *and* today's check-in together, yesterday gets no auto record (the Daily page still shows it correctly). Scan per day if exports ever need it.

Selfie cleanup, same file:

```php
// Delete selfie files after the retention window; the attendance record stays.
Schedule::call(function () {
    Attendance::whereNotNull('selfie_path')
        ->where('at', '<', now()->subDays(config('attendance.selfie_retention_days')))
        ->chunkById(200, function ($rows) {
            foreach ($rows as $a) {
                Storage::disk('local')->delete($a->selfie_path);
                $a->update(['selfie_path' => null]);
            }
        });
})->daily()->name('attendance:prune-selfies');
```

---

## 11.8 Admin (Filament)

```bash
php artisan make:filament-resource Attendance
php artisan make:filament-resource Holiday       # 11.6
php artisan shield:generate --all     # permissions for the new resource
php artisan db:seed --class=RoleSeeder # Step 7 matrix already lists `attendance`
```

Code below uses Filament v4 names (`recordActions`, `->schema()` on actions, non-static `$view`), same as Step 7. On v3 use `actions`, `->form()`, `protected static string $view`.

### Pages

| Page | Route | Content |
|---|---|---|
| **Daily** (resource index) | `/attendances` | One row per active employee for a date: in, out, worked, status badge, late badge, flags. Previous / Today / Next day. Row actions: **Details** (selfies, map links, all records), **Add record** |
| **All records** | `/attendances/records` | Raw check-ins/outs: time, employee, type, source, selfie thumbnail, distance from office, flags. Filters: date range, employee, type, source |

`AttendanceResource::getPages()`:

```php
public static function getPages(): array
{
    return [
        'index' => Pages\DailyAttendance::route('/'),
        'records' => Pages\ListAttendances::route('/records'),
    ];
}
```

### Selfie route (private file → logged-in staff only)

`routes/web.php`:

```php
use App\Models\Attendance;
use Illuminate\Support\Facades\Storage;

Route::domain(config('app.admin_domain'))->group(function () {
    Route::get('/attendance-selfie/{attendance}', function (Attendance $attendance) {
        abort_unless(auth()->user()?->can('view', $attendance), 403);
        abort_unless($attendance->selfie_path && Storage::disk('local')->exists($attendance->selfie_path), 404);

        return Storage::disk('local')->response($attendance->selfie_path, null, [
            'Cache-Control' => 'private, max-age=86400',
        ]);
    })->name('attendance.selfie');
});
```

The admin panel session cookie is on the same domain, so `auth()->user()` is the logged-in staff member. `can('view')` uses the Shield policy (super admin passes via the Step 7 gate).

### Daily page

`app/Filament/Resources/Attendances/Pages/DailyAttendance.php` (folder name may differ by Filament version; keep the generator's):

```php
<?php

namespace App\Filament\Resources\Attendances\Pages;

use App\Filament\Resources\Attendances\AttendanceResource;
use App\Models\Attendance;
use App\Models\Employee;
use App\Models\Holiday;
use App\Tracking\AttendanceDay;
use App\Tracking\WorkCalendar;
use Filament\Actions\Action;
use Filament\Forms\Components\Select;
use Filament\Forms\Components\TextInput;
use Filament\Forms\Components\TimePicker;
use Filament\Resources\Pages\Page;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Concerns\InteractsWithTable;
use Filament\Tables\Contracts\HasTable;
use Filament\Tables\Table;
use Illuminate\Support\Carbon;
use Illuminate\Support\Collection;
use Illuminate\Support\Str;
use Livewire\Attributes\Url;

class DailyAttendance extends Page implements HasTable
{
    use InteractsWithTable;

    protected static string $resource = AttendanceResource::class;

    protected string $view = 'filament.attendance.daily';

    #[Url]
    public ?string $date = null;

    /** date => [employee_id => summary]; not a Livewire property (not sent to the browser) */
    protected array $cache = [];

    private const STATUS = [
        'working' => ['Working', 'info'],
        'on_break' => ['On break', 'info'],
        'present' => ['Present', 'success'],
        'half_day' => ['Half day', 'warning'],
        'auto_checkout' => ['Auto check-out 12 AM', 'warning'],
        'absent' => ['Absent', 'danger'],
        'not_yet' => ['Not checked in', 'gray'],
        'off' => ['Off', 'gray'],
    ];

    public function mount(): void
    {
        $this->date ??= $this->today();
    }

    public function getTitle(): string
    {
        return 'Attendance · '.Carbon::parse($this->date)->format('D, j M Y');
    }

    public function getSubheading(): ?string
    {
        $days = $this->days();
        $off = $days->first()['off_reason'] ?? null;

        return ($off ? "Off day: {$off} · " : '').sprintf('%d present · %d late · %d absent · %d auto check-out',
            $days->whereNotNull('in')->count(),
            $days->whereNotNull('late_min')->count(),
            $days->where('status', 'absent')->count(),
            $days->where('status', 'auto_checkout')->count(),
        );
    }

    public function table(Table $table): Table
    {
        $day = fn (Employee $e) => $this->days()[$e->id];

        return $table
            ->query(Employee::query()->where('is_active', true))
            ->defaultSort('name')
            ->paginated(false)
            ->columns([
                TextColumn::make('name')->searchable()->sortable(),
                TextColumn::make('in')->label('In')->state(fn (Employee $e) => $day($e)['in']?->format('H:i'))->placeholder('—'),
                TextColumn::make('out')->label('Out')->state(fn (Employee $e) => $day($e)['out']?->format('H:i'))->placeholder('—'),
                TextColumn::make('worked')->state(fn (Employee $e) => ($m = $day($e)['worked_min']) !== null
                    ? intdiv($m, 60).'h '.str_pad($m % 60, 2, '0', STR_PAD_LEFT).'m' : null)->placeholder('—'),
                TextColumn::make('breaks')->state(fn (Employee $e) => ($n = count($day($e)['breaks']))
                    ? "{$n} · {$day($e)['break_min']} min" : null)->placeholder('—'),
                TextColumn::make('status')->badge()
                    ->state(fn (Employee $e) => $day($e)['status'] === 'off'
                        ? 'Off · '.$day($e)['off_reason'] : self::STATUS[$day($e)['status']][0])
                    ->color(fn (Employee $e) => self::STATUS[$day($e)['status']][1]),
                TextColumn::make('timing')->label('')->badge()->color('warning')
                    ->state(fn (Employee $e) => array_values(array_filter([
                        ($m = $day($e)['late_min']) ? "Late {$m} min" : null,
                        ($m = $day($e)['early_min']) ? "Early {$m} min" : null,
                    ]))),
                TextColumn::make('flags')->badge()->color('danger')->state(fn (Employee $e) => array_merge(
                    $day($e)['off_reason'] && $day($e)['in'] ? ['Worked on off day'] : [],
                    collect($day($e)['breaks'])->contains('ended', 'auto') ? ['Break not ended'] : [],
                    $this->flags($day($e)['records']),
                )),
            ])
            ->recordActions([
                Action::make('details')
                    ->icon('heroicon-o-eye')
                    ->modalHeading(fn (Employee $e) => "{$e->name} · ".Carbon::parse($this->date)->format('j M'))
                    ->modalContent(fn (Employee $e) => view('filament.attendance.details', $day($e)))
                    ->modalSubmitAction(false)
                    ->modalCancelActionLabel('Close'),

                Action::make('addRecord')
                    ->label('Add record')
                    ->icon('heroicon-o-plus')
                    ->visible(fn () => auth()->user()->can('create', Attendance::class))
                    ->schema([
                        Select::make('type')->options(['in' => 'Check-in', 'out' => 'Check-out'])->required(),
                        TimePicker::make('time')->seconds(false)->required(),
                        TextInput::make('note')->required()->maxLength(255)
                            ->helperText('Why, e.g. "Phone broken, confirmed on call".'),
                    ])
                    ->action(function (Employee $e, array $data) {
                        $e->attendances()->create([
                            'uuid' => (string) Str::uuid(),
                            'type' => $data['type'],
                            'at' => Carbon::parse("{$this->date} {$data['time']}", config('app.display_timezone'))->utc(),
                            'source' => 'admin',
                            'note' => $data['note'],
                            'created_by_user_id' => auth()->id(),
                        ]);
                        unset($this->cache[$this->date]);
                    }),
            ]);
    }

    protected function getHeaderActions(): array
    {
        $shift = fn (int $days) => fn () => $this->date = Carbon::parse($this->date)->addDays($days)->toDateString();

        return [
            Action::make('previous')->label('Previous day')->icon('heroicon-o-chevron-left')->color('gray')->action($shift(-1)),
            Action::make('today')->color('gray')->action(fn () => $this->date = $this->today()),
            Action::make('next')->label('Next day')->icon('heroicon-o-chevron-right')->color('gray')->action($shift(1))
                ->disabled(fn () => $this->date >= $this->today()),
            Action::make('records')->label('All records')->url(AttendanceResource::getUrl('records')),
        ];
    }

    /** employee_id => AttendanceDay summary for $this->date (one query for all employees) */
    protected function days(): Collection
    {
        return $this->cache[$this->date] ??= (function () {
            $tz = config('app.display_timezone');
            $from = Carbon::parse($this->date, $tz)->startOfDay();
            $to = $from->copy()->endOfDay();

            $records = Attendance::whereBetween('at', [$from->copy()->utc(), $to->copy()->utc()])
                ->get()->groupBy('employee_id');
            $off = WorkCalendar::offReason($from, Holiday::all());

            return Employee::where('is_active', true)->get()->mapWithKeys(fn (Employee $e) => [
                $e->id => AttendanceDay::summarize(
                    $e->duty_start, $e->duty_end, $records->get($e->id, []),
                    $this->date, $tz, now(), config('attendance'), $off,
                ),
            ]);
        })();
    }

    private function flags(array $records): array
    {
        $office = config('attendance.office');

        return collect($records)->flatMap(fn (Attendance $a) => array_filter([
            $a->is_mock ? 'Fake GPS' : null,
            $a->clock_suspect ? 'Clock changed' : null,
            $office && $a->distance_from_office_m > $office['radius_m']
                ? ucfirst(str_replace('_', ' ', $a->type)).' '.round($a->distance_from_office_m / 1000, 1).' km from office' : null,
            $a->location_at && $a->at->diffInMinutes($a->location_at, true) > 10 ? 'Old GPS fix' : null,
            $a->source === 'admin' ? 'Added by admin' : null,
        ]))->unique()->values()->all();
    }

    private function today(): string
    {
        return now(config('app.display_timezone'))->toDateString();
    }
}
```

`resources/views/filament/attendance/daily.blade.php`:

```blade
<x-filament-panels::page>
    {{ $this->table }}
</x-filament-panels::page>
```

`resources/views/filament/attendance/details.blade.php`:

```blade
@php($tz = config('app.display_timezone'))
<div class="space-y-4">
    @if ($breaks)
        <p class="text-sm font-semibold">
            {{ count($breaks) }} {{ Str::plural('break', count($breaks)) }} · {{ $break_min }} min
            (tracking paused; worked time excludes breaks)
        </p>
    @endif
    @forelse ($records as $a)
        <div class="flex gap-4 items-start">
            @if ($a->selfie_path)
                <a href="{{ route('attendance.selfie', $a) }}" target="_blank">
                    <img src="{{ route('attendance.selfie', $a) }}" alt="Selfie at {{ $a->type === 'in' ? 'check-in' : 'check-out' }}"
                         class="w-20 h-20 object-cover rounded-lg">
                </a>
            @endif
            <div class="text-sm">
                <div class="font-semibold">
                    {{ ['in' => 'Check-in', 'out' => 'Check-out', 'break_start' => 'Break start', 'break_end' => 'Break end'][$a->type] }}
                    @if ($a->break_type) ({{ config('attendance.break_types')[$a->break_type] ?? $a->break_type }}) @endif
                    · {{ $a->at->tz($tz)->format('H:i') }}
                    @if ($a->source === 'admin') · added by {{ $a->createdBy?->name ?? 'admin' }}
                    @elseif ($a->source === 'auto') · automatic (no check-out by 12 midnight) @endif
                </div>
                @if ($a->note) <div>{{ $a->note }}</div> @endif
                @if ($a->lat !== null)
                    <a class="underline" target="_blank" href="https://www.google.com/maps?q={{ $a->lat }},{{ $a->lng }}">
                        Open location (±{{ (int) $a->accuracy }} m)
                    </a>
                    @if ($a->distance_from_office_m !== null)
                        · {{ number_format($a->distance_from_office_m / 1000, 1) }} km from office
                    @endif
                @endif
            </div>
        </div>
    @empty
        <p class="text-sm">No check-in or check-out on this day.</p>
    @endforelse
</div>
```

### All records page

`ListAttendances` table:

```php
->columns([
    TextColumn::make('at')->dateTime('j M Y, H:i', config('app.display_timezone'))->sortable(),
    TextColumn::make('employee.name')->searchable(),
    TextColumn::make('type')->badge()->formatStateUsing(fn (string $state, Attendance $a) =>
        ['in' => 'Check-in', 'out' => 'Check-out', 'break_start' => 'Break start', 'break_end' => 'Break end'][$state]
        .($a->break_type ? ' · '.config('attendance.break_types')[$a->break_type] : '')),
    ImageColumn::make('selfie')->circular()
        ->state(fn (Attendance $a) => $a->selfie_path ? route('attendance.selfie', $a) : null),
    TextColumn::make('distance_from_office_m')->label('From office')->suffix(' m')->placeholder('—'),
    IconColumn::make('is_mock')->label('Fake GPS')->boolean(),
    TextColumn::make('source')->badge(),
])
->defaultSort('at', 'desc')
```

No edit or delete actions: corrections are new records with a note (audit trail).

---

## 11.9 Android: duty window

`tracking/DutyWindow.kt` — when to remind and when to auto-stop. Pure Kotlin:

```kotlin
package com.tracker.field.tracking

import java.time.Instant
import java.time.LocalTime
import java.time.ZoneId

object DutyWindow {
    /**
     * remindAt = duty end on the check-in date (checked in after duty end → no reminder).
     * trackUntil = 12 midnight after check-in in the company time zone (`attendance.timezone`, Asia/Kolkata):
     * the day ends there and the server writes the automatic check-out (11.7).
     */
    fun compute(checkInAt: Long, dutyEnd: LocalTime, zone: ZoneId): Pair<Long, Long> {
        val checkIn = Instant.ofEpochMilli(checkInAt).atZone(zone)
        val midnight = checkIn.toLocalDate().plusDays(1).atStartOfDay(zone)
        val end = checkIn.with(dutyEnd)
        val remind = if (end.isAfter(checkIn)) end else midnight
        return remind.toInstant().toEpochMilli() to midnight.toInstant().toEpochMilli()
    }
}
```

`app/src/test/java/com/tracker/field/tracking/DutyWindowTest.kt`:

```kotlin
package com.tracker.field.tracking

import org.junit.Assert.assertEquals
import org.junit.Test
import java.time.LocalTime
import java.time.ZoneId
import java.time.ZonedDateTime

class DutyWindowTest {
    private val zone = ZoneId.of("Asia/Kolkata")
    private fun at(h: Int, m: Int) = ZonedDateTime.of(2026, 12, 4, h, m, 0, 0, zone).toInstant().toEpochMilli()
    private val midnight = ZonedDateTime.of(2026, 12, 5, 0, 0, 0, 0, zone).toInstant().toEpochMilli()

    @Test fun normalDay() {
        assertEquals(at(19, 0) to midnight, DutyWindow.compute(at(9, 12), LocalTime.of(19, 0), zone))
    }

    @Test fun checkInAfterDutyEndHasNoReminder() {
        assertEquals(midnight to midnight, DutyWindow.compute(at(20, 0), LocalTime.of(19, 0), zone))
    }
}
```

---

## 11.10 Android: data

### API

`data/Api.kt`:

```kotlin
@Serializable data class Office(val lat: Double, val lng: Double, val radiusM: Int)

@Serializable
data class AttendanceOptions(
    val office: Office? = null,
    val officeRequired: Boolean = false,
    val selfieOnCheckout: Boolean = false,
    val breakTypes: Map<String, String> = mapOf(
        "lunch" to "Lunch", "tea" to "Tea", "prayer" to "Prayer", "personal" to "Personal", "other" to "Other",
    ),
    val breakReminderMin: Int = 30,
    val checkinReminderMin: Int = 10,
    val timezone: String = "Asia/Kolkata",   // company time zone: the day ends at 12 midnight here
)

@Serializable
data class AttendanceToday(
    val date: String? = null,            // server's local date, "2026-12-04" (stale if not today)
    val checkedIn: Boolean = false,
    val since: Long? = null,
    val onBreakSince: Long? = null,
    val breakType: String? = null,
    val offReason: String? = null,
)

@Serializable
data class AttendancePayload(
    val uuid: String, val type: String, val breakType: String?, val note: String?, val at: Long,
    val lat: Double, val lng: Double, val accuracy: Float,
    val isMock: Boolean, val locationAt: Long, val clockSuspect: Boolean,
)

@Serializable data class IdResponse(val id: Long)
```

`Profile` — add:

```kotlin
val attendance: AttendanceOptions = AttendanceOptions(),
val attendanceToday: AttendanceToday = AttendanceToday(),
```

`interface Api` — add:

```kotlin
@Multipart @POST("attendance")
suspend fun submitAttendance(@Part("data") data: RequestBody, @Part selfie: MultipartBody.Part?): Response<IdResponse>
```

(Retrofit leaves out a `null` part, so check-out without a selfie sends only `data`.)

### Room

`data/Db.kt` — add, and list `AttendanceEntity::class` in `@Database(entities = …)` (still `version = 1`, app unreleased — see Step 10.6):

```kotlin
@Entity(tableName = "attendance")
data class AttendanceEntity(
    @PrimaryKey val uuid: String,
    val employeeId: Long,
    val type: String,            // in | out | break_start | break_end
    val at: Long,
    val status: String,          // pending | rejected (uploaded rows are deleted)
    val payloadJson: String,     // AttendancePayload
    val selfieFile: String?,     // in files/attendance/
    val error: String? = null,
)

@Dao
interface AttendanceDao {
    @Upsert suspend fun save(a: AttendanceEntity)

    @Query("SELECT * FROM attendance WHERE employeeId = :employeeId AND status = 'pending' ORDER BY at, rowid LIMIT 1")
    suspend fun nextPending(employeeId: Long): AttendanceEntity?

    @Query("SELECT COUNT(*) FROM attendance WHERE status = 'pending'")
    suspend fun pendingTotal(): Int

    @Query("SELECT * FROM attendance WHERE employeeId = :employeeId AND status = 'rejected' ORDER BY at DESC")
    fun rejected(employeeId: Long): Flow<List<AttendanceEntity>>

    @Query("DELETE FROM attendance WHERE uuid = :uuid") suspend fun delete(uuid: String)
    @Query("DELETE FROM attendance") suspend fun deleteAll()
}

// AppDb: abstract fun attendance(): AttendanceDao
```

### Session

`data/Session.kt` — add three keys and fields next to `ON_DUTY`:

```kotlin
val CHECKED_IN_AT = longPreferencesKey("checked_in_at")
val REMIND_AT = longPreferencesKey("remind_at")
val TRACK_UNTIL = longPreferencesKey("track_until")
val BREAK_SINCE = longPreferencesKey("break_since")
val BREAK_TYPE = stringPreferencesKey("break_type")
```

```kotlin
@Volatile var checkedInAt: Long? = null
    private set
@Volatile var remindAt: Long = Long.MAX_VALUE
    private set
@Volatile var trackUntil: Long = Long.MAX_VALUE
    private set
@Volatile var breakSince: Long? = null      // non-null = on break (tracking paused)
    private set

// in init { runBlocking { … } }:
checkedInAt = p[K.CHECKED_IN_AT]
remindAt = p[K.REMIND_AT] ?: Long.MAX_VALUE
trackUntil = p[K.TRACK_UNTIL] ?: Long.MAX_VALUE
breakSince = p[K.BREAK_SINCE]

val checkedInFlow: Flow<Long?> = context.store.data.map { it[K.CHECKED_IN_AT] }
val breakFlow: Flow<Pair<Long, String?>?> = context.store.data.map { p -> p[K.BREAK_SINCE]?.let { it to p[K.BREAK_TYPE] } }

/** null = not on break. */
suspend fun setBreak(since: Long?, type: String?) {
    breakSince = since
    context.store.edit {
        if (since == null) { it.remove(K.BREAK_SINCE); it.remove(K.BREAK_TYPE) }
        else { it[K.BREAK_SINCE] = since; type?.let { t -> it[K.BREAK_TYPE] = t } }
    }
}

/** null = checked out. */
suspend fun setCheckedIn(at: Long?, remindAt: Long = Long.MAX_VALUE, trackUntil: Long = Long.MAX_VALUE) {
    checkedInAt = at; this.remindAt = remindAt; this.trackUntil = trackUntil
    context.store.edit {
        if (at == null) it.remove(K.CHECKED_IN_AT) else it[K.CHECKED_IN_AT] = at
        it[K.REMIND_AT] = remindAt
        it[K.TRACK_UNTIL] = trackUntil
    }
}

```

Delete `isAfterDutyEnd()` (replaced by `remindAt` / `trackUntil`).

### Check-in state on a new phone

In the login handler (Step 9.15), after `session.signIn(token, employee)`:

```kotlin
employee.attendanceToday.since?.takeIf { employee.attendanceToday.checkedIn }?.let { since ->
    val (remindAt, until) = DutyWindow.compute(since, LocalTime.parse(employee.dutyEnd), ZoneId.of(employee.attendance.timezone))
    c.session.setCheckedIn(since, remindAt, until)   // shown as checked in; tracking off until "Resume tracking"
    employee.attendanceToday.onBreakSince?.let { c.session.setBreak(it, employee.attendanceToday.breakType) }
}
```

Only at login. Afterwards the phone is the source of truth (it may hold a check-out the server hasn't received yet).

---

## 11.11 Android: check-in / check-out

`attendance/Punch.kt`:

```kotlin
package com.tracker.field.attendance

import android.content.Context
import android.content.Intent
import android.net.Uri
import androidx.activity.result.contract.ActivityResultContracts
import com.tracker.field.container
import com.tracker.field.data.AppJson
import com.tracker.field.data.AttendanceEntity
import com.tracker.field.data.AttendanceOptions
import com.tracker.field.data.AttendancePayload
import com.tracker.field.data.Session
import com.tracker.field.data.orNull
import com.tracker.field.tracking.DutyWindow
import com.tracker.field.tracking.PointFilter
import com.tracker.field.tracking.TrackingService
import com.tracker.field.tracking.UploadWorker
import com.tracker.field.visit.Fix
import com.tracker.field.visit.Photos
import com.tracker.field.visit.capture
import kotlinx.coroutines.flow.first
import java.io.File
import java.time.LocalTime
import java.time.ZoneId
import java.util.Locale
import java.util.UUID

fun selfieDir(context: Context) = File(context.filesDir, "attendance").apply { mkdirs() }

/** System camera, front lens requested. The extras are unofficial; most camera apps honour at least one. */
class TakeSelfie : ActivityResultContracts.TakePicture() {
    override fun createIntent(context: Context, input: Uri): Intent = super.createIntent(context, input).apply {
        putExtra("android.intent.extras.CAMERA_FACING", 1)
        putExtra("android.intent.extras.LENS_FACING_FRONT", 1)
        putExtra("android.intent.extra.USE_FRONT_CAMERA", true)
    }
}

/** Office rule for check-in. Accuracy counts in the employee's favour. */
fun officeError(o: AttendanceOptions, fix: Fix): String? {
    val office = o.office?.takeIf { o.officeRequired } ?: return null
    val d = PointFilter.distanceM(office.lat, office.lng, fix.lat, fix.lng)
    return if (d > office.radiusM + fix.accuracy) {
        "You are %.1f km from the office. Check-in is allowed only at the office.".format(Locale.US, d / 1000)
    } else null
}

/** Checked in, and the day hasn't ended yet (12 midnight, company time zone). */
fun isCheckedIn(session: Session, now: Long): Boolean = session.checkedInAt != null && now < session.trackUntil

/**
 * Saves a check-in / check-out / break start / break end (offline OK) and starts, pauses or stops tracking.
 * Returns an error message, or null on success.
 */
suspend fun punch(context: Context, type: String, selfie: Uri? = null, breakType: String? = null, note: String? = null): String? {
    val c = context.container
    val employeeId = c.session.employeeId ?: return "Not logged in."
    val profile = c.session.profile.first() ?: return "Not logged in."

    val cap = capture(context, waitMs = if (type.startsWith("break")) 10_000 else 20_000)
    val fix = cap.fix ?: return "No location. Turn on location (GPS) and try again."
    if (type == "in") officeError(profile.attendance, fix)?.let { return it }

    val uuid = UUID.randomUUID().toString()
    val file = selfie?.let {
        val out = File(selfieDir(context), "$uuid.jpg")
        val label = if (type == "in") "Check-in · ${profile.name}" else "Check-out · ${profile.name}"
        orNull { Photos.save(context, it, out, Photos.stampLines(label, cap.now, fix)) }
            ?: return "Could not read the selfie. Try again."
        out.name
    }

    suspend fun record(id: String, t: String, selfieFile: String?, bt: String?, n: String?) {
        val payload = AttendancePayload(id, t, bt, n, cap.now, fix.lat, fix.lng, fix.accuracy, fix.isMock, fix.time, cap.clockSuspect)
        c.db.attendance().save(AttendanceEntity(
            uuid = id, employeeId = employeeId, type = t, at = cap.now, status = "pending",
            payloadJson = AppJson.encodeToString(AttendancePayload.serializer(), payload), selfieFile = selfieFile,
        ))
    }

    // Check-out during a break: close the break first (same time; server orders break_end before out)
    if (type == "out" && c.session.breakSince != null) record(UUID.randomUUID().toString(), "break_end", null, null, null)
    record(uuid, type, file, breakType, note?.trim()?.ifBlank { null })

    when (type) {
        "in" -> {
            val (remindAt, until) = DutyWindow.compute(cap.now, LocalTime.parse(profile.dutyEnd), ZoneId.of(profile.attendance.timezone))
            c.session.setCheckedIn(cap.now, remindAt, until)
            c.session.setOnDuty(true)
            TrackingService.start(context)       // user tap → app in foreground → allowed (Step 9)
        }
        "break_start" -> {
            c.session.setBreak(cap.now, breakType)
            c.session.setOnDuty(false)
            TrackingService.stop(context)        // paused: no location points during the break
        }
        "break_end" -> {
            c.session.setBreak(null, null)
            c.session.setOnDuty(true)
            TrackingService.start(context)       // user tap → allowed
        }
        "out" -> {
            c.session.setBreak(null, null)
            c.session.setCheckedIn(null)
            c.session.setOnDuty(false)
            TrackingService.stop(context)        // onDestroy flushes uploads
        }
    }
    UploadWorker.enqueue(context)
    return null
}
```

`Photos.save` and `Photos.stampLines` are the Step 10 helpers. The stamp shows "Check-in · Rahul", date/time and GPS. The visit photo's store-name line becomes the label here.

### Home screen

```
┌──────────────────────────────┐        ┌──────────────────────────────┐
│ Hi, Rahul             (RD)   │        │ Hi, Rahul             (RD)   │
│ ┌──────────────────────────┐ │        │ ┌──────────────────────────┐ │
│ │ ○ Not checked in         │ │        │ │ ● Checked in 09:12       │ │
│ │ Duty 09:00 – 19:00       │ │        │ │ Tracking on · fix 14:31  │ │
│ └──────────────────────────┘ │        │ └──────────────────────────┘ │
│ ┏━━━━━━━ Check in ━━━━━━━━┓ │        │ ┏━━━━━━ + New visit ━━━━━━┓ │
│ ┏━━━━━━ + New visit ━━━━━━┓ │        │ ┏━━━━━━━ Check out ━━━━━━┓ │
└──────────────────────────────┘        └──────────────────────────────┘
        before check-in                           checked in
```

| State | Card | Buttons |
|---|---|---|
| Not checked in (or check-in from an earlier day) | "Not checked in · Duty 09:00 – 19:00" | **Check in** (filled), New visit |
| Off day (`attendanceToday.offReason`, from the last `/me`) | "Today is off · Diwali" (neutral); check-in still possible | **Check in** (tonal, not filled), New visit |
| Checked in, tracking on | "Checked in 09:12 · Tracking on" | New visit (filled), **Start break** (tonal), **Check out** (outlined) |
| On break | "On break · Lunch · since 13:05 (42 min) · Tracking paused" (neutral) | **End break** (filled), Check out (outlined) |
| Checked in, tracking off (reinstall, or the phone killed it) | "Checked in 09:12 · Tracking off" (warning) | **Resume tracking**, **Check out** |
| Rejected record (rare) | Error banner: "Check-in at 09:12 was not accepted: {error}" + **Dismiss** | — |

On app open: `checkedInAt != null && !isCheckedIn(session, timeKeeper.now())` → the day ended at midnight → `session.setBreak(null, null)` + `session.setCheckedIn(null)`, Home shows "Not checked in". The server already wrote the automatic check-out; the phone writes nothing.

Button logic:

```kotlin
val c = context.container
var punchType by rememberSaveable { mutableStateOf<String?>(null) }
var busy by remember { mutableStateOf(false) }

val selfieLauncher = rememberLauncherForActivityResult(TakeSelfie()) { ok ->
    val type = punchType ?: return@rememberLauncherForActivityResult
    if (ok) scope.launch {
        busy = true
        punch(context, type, Photos.cameraUri(context))?.let { snackbar.showSnackbar(it) }
        busy = false
    }
}

fun startPunch(type: String, breakType: String? = null, note: String? = null) = scope.launch {
    val profile = c.session.profile.first() ?: return@launch
    busy = true                                                   // "Getting location…"
    val cap = capture(context, waitMs = 20_000)                   // check before the selfie, not after
    busy = false
    val fix = cap.fix ?: return@launch snackbar.showSnackbar("No location. Turn on location (GPS) and try again.")
    if (type == "in") officeError(profile.attendance, fix)?.let { return@launch snackbar.showSnackbar(it) }

    if (type == "in" || (type == "out" && profile.attendance.selfieOnCheckout)) {
        punchType = type
        selfieLauncher.launch(Photos.cameraUri(context))
    } else {
        busy = true
        punch(context, type, null, breakType, note)?.let { snackbar.showSnackbar(it) }
        busy = false
    }
}

// Resume tracking (same day only; the service stops again at 12 midnight)
scope.launch {
    c.session.setOnDuty(true)
    TrackingService.start(context)
}
```

`punch()` asks for the fix again; `setMaxUpdateAgeMillis(30_000)` in `capture()` returns the fix from a moment ago at once, unless the selfie took longer.

Check-out asks for confirmation first: "Check out and stop tracking?" **Check out** / **Cancel**.

### Breaks

```
┌──────────────────────────────┐
│ Start break                  │  modal bottom sheet
│ (Lunch) (Tea) (Prayer)       │  chips from attendance.breakTypes
│ (Personal) (Other)           │
│ Note  [________________]     │  shown + required for Other
│ Tracking pauses until you    │
│ end the break.               │
│ ┏━━━━━━ Start break ━━━━━━┓  │
└──────────────────────────────┘
```

| Action | Code |
|---|---|
| Start break | `startPunch("break_start", breakType, note)` → GPS point saved, tracking service stopped |
| End break | `startPunch("break_end")` → GPS point saved, tracking service started (user tap → allowed) |
| New visit while on break | Dialog "End break and start visit?" → `punch(context, "break_end")`, then `newVisit()` |
| Check out while on break | `punch()` writes `break_end` + `out` together |
| Break timer on Home | `breakFlow` → "since 13:05 (42 min)", recomposed every minute |

No limit on number or length of breaks.

---

## 11.12 Android: changes to Step 9 / Step 10 code

### `TrackingService` — duty end

Replace the minute-ticker loop in `start()`:

```kotlin
launch {
    var minutes = 0
    var reminded = false
    while (isActive) {
        delay(60_000)
        minutes++
        if (minutes % config.uploadEveryMin == 0) UploadWorker.enqueue(this@TrackingService)

        val now = c.timeKeeper.now()
        if (!reminded && now >= c.session.remindAt && now < c.session.trackUntil) {
            reminded = true
            notifyCheckOutReminder()
        }
        if (now >= c.session.trackUntil) {           // 12 midnight: the day is over
            c.session.setOnDuty(false)
            c.session.setCheckedIn(null)
            notifyDutyEnded()
            stopSelf()
        }
    }
}
```

Also in `onStartCommand`, stop when the employee is not checked in (or the day already ended):

```kotlin
if (c.session.employeeId == null || c.session.token == null || !c.session.onDuty ||
    !isCheckedIn(c.session, c.timeKeeper.now()) || !hasLocationPermission(this)) {
    stopSelf()
    return START_NOT_STICKY
}
```

Notifications (both on `CHANNEL_DUTY`, open the app):

| Function | Title | Text |
|---|---|---|
| `notifyCheckOutReminder()` (new, id 4) | Duty time is over | Check out in the app when you finish work. |
| `notifyDutyEnded()` (changed text) | Day ended — checked out automatically | You didn't check out, so the day was closed at 12 midnight and tracking stopped. |

### Reminders (check-in + break)

The tracking service is stopped before check-in and during breaks, so a small periodic worker sends these reminders.

`attendance/ReminderWorker.kt`:

```kotlin
package com.tracker.field.attendance

import android.annotation.SuppressLint
import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.core.content.edit
import androidx.work.CoroutineWorker
import androidx.work.ExistingPeriodicWorkPolicy
import androidx.work.PeriodicWorkRequestBuilder
import androidx.work.WorkManager
import androidx.work.WorkerParameters
import com.tracker.field.App
import com.tracker.field.MainActivity
import com.tracker.field.R
import com.tracker.field.container
import com.tracker.field.data.orNull
import kotlinx.coroutines.flow.first
import java.time.Instant
import java.time.LocalTime
import java.time.ZoneId
import java.util.concurrent.TimeUnit

class ReminderWorker(context: Context, params: WorkerParameters) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        val c = applicationContext.container
        if (c.session.token == null) return Result.success()
        var profile = c.session.profile.first() ?: return Result.success()
        val prefs = applicationContext.getSharedPreferences("reminders", Context.MODE_PRIVATE)
        val now = c.timeKeeper.now()
        val local = Instant.ofEpochMilli(now).atZone(ZoneId.of(profile.attendance.timezone))

        // Day ended at 12 midnight: clear phone state (the server writes the automatic records)
        if (c.session.checkedInAt != null && !isCheckedIn(c.session, now)) {
            c.session.setBreak(null, null)
            c.session.setCheckedIn(null)
            return Result.success()
        }

        // "Still on break?" every breakReminderMin (first one breakReminderMin after the start)
        c.session.breakSince?.let { since ->
            val last = prefs.getLong("break_reminded_at", 0).coerceAtLeast(since)
            if (now - last >= profile.attendance.breakReminderMin * 60_000L) {
                notify(BREAK_ID, "Still on break?", "On break for ${(now - since) / 60_000} min. Tracking is paused. Tap to end the break.")
                prefs.edit { putLong("break_reminded_at", now) }
            }
            return Result.success()
        }

        // "Not checked in yet": once a day, duty start + N min … duty end, not an off day
        val today = local.toLocalDate().toString()
        val from = LocalTime.parse(profile.dutyStart).plusMinutes(profile.attendance.checkinReminderMin.toLong())
        if (c.session.checkedInAt == null && prefs.getString("checkin_reminded", null) != today &&
            local.toLocalTime() in from..LocalTime.parse(profile.dutyEnd)
        ) {
            if (profile.attendanceToday.date != today) {   // refresh today's off-day info (offline → keep cached)
                orNull { c.api.me().body() }?.employee?.let { c.session.saveProfile(it); profile = it }
            }
            val t = profile.attendanceToday
            if (!(t.date == today && (t.offReason != null || t.checkedIn))) {
                notify(CHECKIN_ID, "Not checked in yet", "Your duty started at ${profile.dutyStart.take(5)}. Open the app to check in.")
            }
            prefs.edit { putString("checkin_reminded", today) }
        }
        return Result.success()
    }

    @SuppressLint("MissingPermission")
    private fun notify(id: Int, title: String, text: String) {
        NotificationManagerCompat.from(applicationContext).notify(id,
            NotificationCompat.Builder(applicationContext, App.CHANNEL_DUTY)
                .setSmallIcon(R.drawable.ic_stat_tracking)
                .setContentTitle(title)
                .setContentText(text)
                .setAutoCancel(true)
                .setContentIntent(PendingIntent.getActivity(applicationContext, 0,
                    Intent(applicationContext, MainActivity::class.java), PendingIntent.FLAG_IMMUTABLE))
                .build())
    }

    companion object {
        private const val CHECKIN_ID = 5
        private const val BREAK_ID = 6

        /** App.onCreate(), next to UploadWorker.schedulePeriodic(). No network needed. */
        fun schedule(context: Context) {
            WorkManager.getInstance(context).enqueueUniquePeriodicWork(
                "reminders", ExistingPeriodicWorkPolicy.KEEP,
                PeriodicWorkRequestBuilder<ReminderWorker>(15, TimeUnit.MINUTES).build(),
            )
        }
    }
}
```

> `ponytail:` WorkManager's 15-min minimum means reminders arrive up to ~15 min late (break reminder at 30–45 min, check-in reminder at +10–25 min). Fine for nudges; switch to exact alarms only if someone needs minute precision.

### Home

Remove `startDuty()` / `endDuty()` buttons from Step 9.15; `punch()` does both. Keep the helper `endDuty()` for `signOut()`.

### Upload

`attendance/AttendanceUpload.kt` — same pattern as Step 10 visits:

```kotlin
package com.tracker.field.attendance

import android.content.Context
import androidx.work.ListenableWorker
import com.tracker.field.container
import com.tracker.field.tracking.TrackingService
import okhttp3.MediaType.Companion.toMediaType
import okhttp3.MultipartBody
import okhttp3.RequestBody.Companion.asRequestBody
import okhttp3.RequestBody.Companion.toRequestBody
import java.io.File
import java.io.IOException

/** null = done, carry on; else the worker result. */
suspend fun uploadAttendance(context: Context, employeeId: Long): ListenableWorker.Result? {
    val c = context.container
    val dao = c.db.attendance()

    while (true) {
        val row = dao.nextPending(employeeId) ?: return null
        val file = row.selfieFile?.let { File(selfieDir(context), it) }?.takeIf { it.exists() }

        val res = try {
            c.api.submitAttendance(
                row.payloadJson.toRequestBody("text/plain".toMediaType()),
                file?.let { MultipartBody.Part.createFormData("selfie", it.name, it.asRequestBody("image/jpeg".toMediaType())) },
            )
        } catch (e: IOException) {
            return ListenableWorker.Result.retry()
        }

        when {
            res.isSuccessful -> {
                dao.delete(row.uuid)
                file?.delete()
            }
            res.code() == 401 -> {
                c.session.clearToken()
                TrackingService.stop(context)
                return ListenableWorker.Result.success()
            }
            res.code() == 408 || res.code() == 429 || res.code() >= 500 -> return ListenableWorker.Result.retry()
            else -> dao.save(row.copy(status = "rejected", error = "HTTP ${res.code()}")) // shown on Home; never silent
        }
    }
}
```

`UploadWorker.doWork()` — attendance first:

```kotlin
uploadAttendance(applicationContext, employeeId)?.let { return it }
uploadVisits(applicationContext, employeeId)?.let { return it }
if (c.catalog.syncDue()) c.catalog.syncStores()
return uploadPoints(c, employeeId)
```

### Sign out

In `signOut()` (Step 10), count pending attendance too and clear it after:

```kotlin
if (c.db.points().pendingTotal() > 0 || c.db.visits().unfinishedTotal() > 0 || c.db.attendance().pendingTotal() > 0) { … }
…
c.db.attendance().deleteAll()
selfieDir(context).deleteRecursively()
c.session.setCheckedIn(null)
```

Signing out while checked in = automatic check-out at 12 midnight. The confirm dialog says so: "You are still checked in. Signing out will not check you out; the day will close automatically at 12 midnight."

### Play disclosure (Step 9.14)

Change "between Start duty and End duty" to "between check-in and check-out (at the latest 12 midnight)". Add lines: "A selfie is taken at check-in and shared with your employer." · "Location is not collected during breaks, except one point when a break starts and ends."

---

## 11.13 Not covered (later)

| Item | Note |
|---|---|
| Leave (requests, approval) | Status "On leave" instead of "Absent" |
| Make a normal off day a working day (e.g. Sunday before a launch) | `type = working` override rule in `holidays` |
| Different off days per employee / team | `holidays.employee_id` or team id |
| Multiple offices / branches, per-employee office | `offices` table + `employees.office_id` |
| Face present check | ML Kit face detection on the phone before accepting the selfie |
| "Not checked in by duty start + 30 min" alert, late alert | Alerts step |
| Attendance export (monthly sheet) | Reports step |
| Overnight shifts | Duty crossing midnight |

---

## 11.14 Tests

### `tests/Unit/AttendanceDayTest.php`

```php
<?php

namespace Tests\Unit;

use App\Tracking\AttendanceDay;
use DateTimeImmutable;
use PHPUnit\Framework\TestCase;

class AttendanceDayTest extends TestCase
{
    private const CFG = ['late_grace_min' => 15, 'early_checkout_grace_min' => 15, 'half_day_min' => 240];

    private function r(string $type, string $local, string $source = 'app', ?string $breakType = null): object
    {
        return (object) ['type' => $type, 'source' => $source, 'break_type' => $breakType,
            'at' => new DateTimeImmutable("2026-12-04 $local", new \DateTimeZone('Asia/Kolkata'))];
    }

    private function day(array $records, string $now = '2026-12-05 10:00', string $date = '2026-12-04', ?string $off = null): array
    {
        $tz = new \DateTimeZone('Asia/Kolkata');

        return AttendanceDay::summarize('09:00:00', '19:00:00', $records, $date, 'Asia/Kolkata', new DateTimeImmutable($now, $tz), self::CFG, $off);
    }

    public function test_present_on_time(): void
    {
        $d = $this->day([$this->r('out', '18:40'), $this->r('in', '09:10')]); // any order

        $this->assertSame('present', $d['status']);
        $this->assertSame('09:10', $d['in']->format('H:i'));
        $this->assertSame(570, $d['worked_min']);
        $this->assertNull($d['late_min']);
    }

    public function test_late_counted_from_duty_start(): void
    {
        $this->assertSame(32, $this->day([$this->r('in', '09:32'), $this->r('out', '18:00')])['late_min']);
    }

    public function test_working_until_midnight_then_auto_checkout(): void
    {
        $records = [$this->r('in', '09:05')];

        $this->assertSame('working', $this->day($records, '2026-12-04 23:30')['status']);
        $this->assertSame('auto_checkout', $this->day($records, '2026-12-05 00:01')['status']);

        $closed = $this->day([...$records, $this->r('out', '23:59:59', 'auto')]);
        $this->assertSame('auto_checkout', $closed['status']);
        $this->assertNull($closed['worked_min']);
    }

    public function test_real_checkout_uploaded_late_beats_auto_checkout(): void
    {
        $d = $this->day([$this->r('in', '09:00'), $this->r('out', '23:59:59', 'auto'), $this->r('out', '18:30')]);

        $this->assertSame('present', $d['status']);
        $this->assertSame(570, $d['worked_min']);
    }

    public function test_breaks_are_counted_and_subtracted(): void
    {
        $d = $this->day([
            $this->r('in', '09:00'),
            $this->r('break_start', '13:00', breakType: 'lunch'), $this->r('break_end', '13:40'),
            $this->r('break_start', '16:00', breakType: 'tea'), $this->r('break_end', '16:12'),
            $this->r('out', '18:30'),
        ]);

        $this->assertSame(2, count($d['breaks']));
        $this->assertSame(52, $d['break_min']);
        $this->assertSame(518, $d['worked_min']);   // 570 − 52
        $this->assertSame(30, $d['early_min']);     // left 18:30, duty ends 19:00
        $this->assertSame('present', $d['status']);
    }

    public function test_on_break_and_break_closed_at_midnight(): void
    {
        $records = [$this->r('in', '09:00'), $this->r('break_start', '13:00', breakType: 'lunch')];

        $now = $this->day($records, '2026-12-04 13:30');
        $this->assertSame('on_break', $now['status']);
        $this->assertSame(30, $now['break_min']);

        $closed = $this->day([...$records, $this->r('break_end', '23:59:59', 'auto'), $this->r('out', '23:59:59', 'auto')]);
        $this->assertSame('auto_checkout', $closed['status']);
        $this->assertSame('auto', $closed['breaks'][0]['ended']);
    }

    public function test_checkout_during_break_same_second(): void
    {
        $d = $this->day([$this->r('in', '09:00'), $this->r('break_start', '17:00', breakType: 'tea'),
            $this->r('out', '19:00'), $this->r('break_end', '19:00')]);   // same time, any order

        $this->assertSame('present', $d['status']);
        $this->assertSame(120, $d['break_min']);
        $this->assertSame(480, $d['worked_min']);
    }

    public function test_half_day(): void
    {
        $this->assertSame('half_day', $this->day([$this->r('in', '09:00'), $this->r('out', '12:00')])['status']);
    }

    public function test_recheck_in_after_checkout_is_working(): void
    {
        $d = $this->day([$this->r('in', '09:00'), $this->r('out', '12:00'), $this->r('in', '12:10')], '2026-12-04 15:00');

        $this->assertSame('working', $d['status']);
    }

    public function test_absent_not_yet_and_off_day(): void
    {
        $this->assertSame('absent', $this->day([])['status']);
        $this->assertSame('not_yet', $this->day([], '2026-12-04 09:10')['status']);
        $this->assertSame('off', $this->day([], off: 'Diwali')['status']);
    }

    public function test_work_on_off_day_counts_as_present(): void
    {
        $d = $this->day([$this->r('in', '10:00'), $this->r('out', '14:00')], off: 'Weekly off');

        $this->assertSame('present', $d['status']);
        $this->assertSame('Weekly off', $d['off_reason']);
    }
}
```

### `tests/Feature/AttendanceApiTest.php`

```php
<?php

namespace Tests\Feature;

use App\Models\Alert;
use App\Models\Attendance;
use App\Models\Employee;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;
use Laravel\Sanctum\Sanctum;
use Tests\TestCase;

class AttendanceApiTest extends TestCase
{
    use RefreshDatabase;

    private Employee $employee;

    protected function setUp(): void
    {
        parent::setUp();
        Storage::fake('local');
        config(['attendance.office' => ['lat' => 22.5726, 'lng' => 88.3639, 'radius_m' => 200]]);
        $this->employee = Employee::create(['name' => 'A', 'phone' => '9000000001', 'password' => 'x']);
        Sanctum::actingAs($this->employee);
    }

    private function send(array $override = [], bool $selfie = true)
    {
        $data = array_merge([
            'uuid' => (string) Str::uuid(), 'type' => 'in', 'at' => now()->getTimestampMs(),
            'lat' => 22.5726, 'lng' => 88.3639, 'accuracy' => 9, 'is_mock' => false,
            'location_at' => now()->getTimestampMs(), 'clock_suspect' => false,
        ], $override);

        return $this->post('http://'.config('app.api_domain').'/attendance', array_filter([
            'data' => json_encode($data),
            'selfie' => $selfie ? UploadedFile::fake()->image('s.jpg') : null,
        ]), ['Accept' => 'application/json']);
    }

    public function test_check_in_stores_private_selfie_and_distance(): void
    {
        $this->send(['lat' => 22.5826])->assertCreated();   // ~1.1 km north

        $a = Attendance::sole();
        Storage::disk('local')->assertExists($a->selfie_path);
        $this->assertEqualsWithDelta(1112, $a->distance_from_office_m, 5);
    }

    public function test_retry_is_idempotent(): void
    {
        $uuid = (string) Str::uuid();
        $id = $this->send(['uuid' => $uuid])->assertCreated()->json('id');
        $this->send(['uuid' => $uuid])->assertOk()->assertJsonPath('id', $id);
        $this->assertSame(1, Attendance::count());
    }

    public function test_selfie_required_for_check_in_optional_for_check_out_when_configured(): void
    {
        $this->send([], selfie: false)->assertUnprocessable()->assertJsonValidationErrors('selfie');

        // default: selfie_on_checkout = false
        $this->send(['type' => 'out'], selfie: false)->assertCreated();
    }

    public function test_mock_location_raises_alert(): void
    {
        $this->send(['is_mock' => true])->assertCreated();
        $this->assertTrue(Alert::where('type', 'mock_location')->exists());
    }

    public function test_midnight_auto_checkout(): void
    {
        $this->travelTo(Carbon::parse('2026-12-04 10:00', 'Asia/Kolkata'));
        $this->send()->assertCreated();
        $this->artisan('attendance:auto-checkout')->assertSuccessful();
        $this->assertSame(1, Attendance::count());                 // same day: still working

        $this->travelTo(Carbon::parse('2026-12-05 00:20', 'Asia/Kolkata'));
        $this->artisan('attendance:auto-checkout')->assertSuccessful();
        $this->artisan('attendance:auto-checkout')->assertSuccessful(); // safe to run again

        $out = Attendance::where('source', 'auto')->sole();
        $this->assertSame('out', $out->type);
        $this->assertSame('2026-12-04 23:59:59', $out->at->tz('Asia/Kolkata')->format('Y-m-d H:i:s'));
    }

    public function test_break_needs_a_type_and_midnight_closes_an_open_break(): void
    {
        $this->travelTo(Carbon::parse('2026-12-04 10:00', 'Asia/Kolkata'));
        $this->send()->assertCreated();
        $this->send(['type' => 'break_start'], selfie: false)
            ->assertUnprocessable()->assertJsonValidationErrors('break_type');
        $this->send(['type' => 'break_start', 'break_type' => 'lunch'], selfie: false)->assertCreated();

        $this->getJson('http://'.config('app.api_domain').'/me')
            ->assertJsonPath('employee.attendance_today.break_type', 'lunch');

        $this->travelTo(Carbon::parse('2026-12-05 00:20', 'Asia/Kolkata'));
        $this->artisan('attendance:auto-checkout')->assertSuccessful();

        $this->assertSame(['break_end', 'out'], Attendance::where('source', 'auto')->orderBy('id')->pluck('type')->all());
    }

    public function test_me_reports_checked_in_today(): void
    {
        $this->send()->assertCreated();

        $this->getJson('http://'.config('app.api_domain').'/me')
            ->assertJsonPath('employee.attendance_today.checked_in', true);
    }
}
```

```bash
php artisan test --filter='AttendanceDayTest|AttendanceApiTest|WorkCalendarTest'
./gradlew testDebugUnitTest     # + DutyWindowTest
```

### Real phone

| Test | Expected |
|---|---|
| Check in outdoors | Front camera opens, selfie stamped, tracking notification appears, admin Daily shows "Working" with selfie |
| Check in with airplane mode | Works; record + selfie upload after network returns, `at` = real check-in time |
| `OFFICE_REQUIRED=true`, 1 km away | Blocked with distance message, no selfie taken |
| Check out | Tracking stops; admin shows In / Out / worked hours, "Present" |
| Don't check out | Reminder at duty end; at 12 midnight IST tracking stops + "Day ended" notification; admin shows "Auto check-out 12 AM" (record 23:59:59, source auto); next morning app shows "Not checked in" |
| Check out offline at 18:30, reconnect next morning | Admin shows Present with Out 18:30 (real check-out wins over the automatic one) |
| Reinstall while checked in, then Resume tracking | Tracking runs until 12 midnight |
| Start break (Lunch), wait 35 min, end break | No location points during the break; tracking notification gone, back after End break; "Still on break?" after ~30–45 min; admin: "1 · 35 min", worked time reduced |
| Check out during a break | Break closed at check-out time, status Present |
| Forget to end a break | Reminders every ~30 min; at 12 midnight break + day closed; admin flag "Break not ended" |
| New visit during a break | "End break and start visit?" |
| Don't check in by 09:10 on a working day | "Not checked in yet" notification once (not on an off day) |
| Check out 17:00 (duty to 19:00) after 3 h of work | "Early 120 min", status Half day |
| Reinstall while checked in, log in | Home shows "Checked in 09:12 · Tracking stopped" + Resume |
| Check-in 09:40 with duty 09:00 | "Late 40 min" badge |
| No weekly off configured, open a Sunday on the Daily page | "Off · Weekly off (Sunday, default)", nobody absent |
| Add "2nd + 4th Saturday" weekly off and "Diwali" one-time | Calendar shows them in red with reasons; Daily page on those dates shows Off; Sunday is now a working day unless a Sunday rule is added |
| HR adds a check-out for a forgotten day | Status "Present", flag "Added by admin", note visible in Details |
| Staff without attendance permission opens a selfie URL | 403 |

---

## 11.15 Done when

- [ ] Migration run; `config/attendance.php` + office in `.env`
- [ ] `POST /attendance` works (private selfie, idempotent, mock alert); `/me` has `attendance` + `attendance_today`
- [ ] Holiday calendar: weekly / every-year / one-time rules with reasons; Sunday default when no weekly rule; month view add/remove
- [ ] Admin Daily page: statuses, late, off days, flags, details with selfies; Add record; All records page
- [ ] Selfie route returns 403 without permission; selfie cleanup scheduled
- [ ] App: Check in / Check out replace Start / End duty; office rule works when enabled
- [ ] Reminder at duty end; automatic check-out + tracking stop at 12 midnight IST; Resume tracking
- [ ] Breaks: type required, tracking paused, count + minutes on the Daily page, worked time excludes breaks, reminders, closed at check-out / midnight
- [ ] Check-in reminder; Early check-out badge; Half day status
- [ ] Offline check-in/out uploads in order; rejected records visible on Home
- [ ] Sign out blocked while attendance is pending; Play disclosure text updated
- [ ] `AttendanceDayTest`, `WorkCalendarTest`, `AttendanceApiTest`, `DutyWindowTest` pass
