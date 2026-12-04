# Step 11 — Attendance (Selfie Check-in / Check-out)

The employee checks in with a selfie + GPS, which starts tracking; checks out (GPS only, no selfie by default), which stops it. Works offline. Admin sees a daily attendance page: present, late, absent, off day, auto check-out, worked hours, selfies and location, and can add a record by hand.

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

         … duty …   at duty end: notification "Duty time is over — check out"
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
| Re-check-in same day | Allowed (checked out by mistake). Day = first check-in → last check-out | Simple, matches how people use it |
| Off days | Admin **Holiday calendar** (11.6): weekly offs (every Sunday, 2nd + 4th Saturday …), yearly holidays (26 Jan), one-time holidays (Diwali 2026), each with a reason. **No weekly off set → Sunday is off** | Company decides; no code change per year |
| Absent | No check-in on a working day | Off days never count as absent |
| Check-in on an off day | Allowed, flagged "Worked on off day" | Urgent work happens |
| Visits | Allowed without check-in (Step 10 unchanged) | A visit has its own GPS + time |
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
            $t->dropColumn(['is_mock', 'location_at', 'clock_suspect', 'distance_from_office_m', 'source', 'note']);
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

    // Report only
    'late_grace_min' => 15,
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
'attendance' => Arr::only(config('attendance'), ['office', 'office_required', 'selfie_on_checkout'])
    + ['timezone' => config('app.display_timezone')],   // the day ends at 12 midnight in this zone
'attendance_today' => $employee->attendanceToday(),
```

`app/Models/Employee.php`:

```php
// use App\Models\Holiday; use App\Tracking\WorkCalendar;

/** Used after login on a new phone / reinstall to restore "checked in" (11.10); off_reason for the Home card. */
public function attendanceToday(): array
{
    $last = $this->attendances()
        ->where('at', '>=', now(config('app.display_timezone'))->startOfDay()->utc())
        ->latest('at')
        ->first(['type', 'at']);

    $in = $last?->type === 'in';

    return [
        'checked_in' => $in,
        'since' => $in ? $last->at->getTimestampMs() : null,
        'off_reason' => WorkCalendar::offReason(now(config('app.display_timezone')), Holiday::all()), // "Diwali" or null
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
  "at": 1764820320000,
  "lat": 22.5726, "lng": 88.3639, "accuracy": 9,
  "is_mock": false,
  "location_at": 1764820310000,
  "clock_suspect": false
}
```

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
            'type' => ['required', 'in:in,out'],
            'at' => ['required', 'integer'],
            'lat' => ['required', 'numeric', 'between:-90,90'],
            'lng' => ['required', 'numeric', 'between:-180,180'],
            'accuracy' => ['nullable', 'numeric', 'min:0'],
            'is_mock' => ['nullable', 'boolean'],
            'location_at' => ['nullable', 'integer'],
            'clock_suspect' => ['nullable', 'boolean'],
            'selfie' => [
                Rule::requiredIf(($payload['type'] ?? null) === 'in' || config('attendance.selfie_on_checkout')),
                'nullable', 'image', 'mimes:jpeg,png,webp', 'max:5120',
            ],
        ])->validate();

        $ms = fn (int $v) => Carbon::createFromTimestampMs($v)->utc();
        $office = config('attendance.office');

        $attendance = $employee->attendances()->create([
            'uuid' => $data['uuid'],
            'type' => $data['type'],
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
            $employee->raiseAlert('mock_location', 'Fake GPS at '.($attendance->type === 'in' ? 'check-in' : 'check-out'));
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
    /**
     * One employee, one local date.
     *
     * status: working | present | auto_checkout | absent | not_yet | off
     *
     * @param  iterable<object>  $records  objects with ->type ('in'|'out'), ->at (DateTimeInterface), ->source ('app'|'admin'|'auto')
     * @param  array{late_grace_min:int}  $cfg
     * @param  ?string  $offReason  WorkCalendar::offReason() for $date; null = working day
     */
    public static function summarize(
        string $dutyStart, iterable $records, string $date, string $tz,
        DateTimeInterface $now, array $cfg, ?string $offReason = null,
    ): array {
        $zone = new DateTimeZone($tz);
        $at = fn (string $time) => new DateTimeImmutable("$date $time", $zone);
        $local = fn (DateTimeInterface $t) => DateTimeImmutable::createFromInterface($t)->setTimezone($zone);

        $list = [];
        foreach ($records as $r) {
            $list[] = $r;
        }
        usort($list, fn ($a, $b) => $a->at->getTimestamp() <=> $b->at->getTimestamp());

        // Real actions only: the midnight auto check-out (11.7) never beats a real check-out that arrived late
        $real = array_values(array_filter($list, fn ($r) => ($r->source ?? 'app') !== 'auto'));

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

        if ($out && end($real)->type === 'out') {
            $result['status'] = 'present';
            $result['worked_min'] = intdiv($out->at->getTimestamp() - $in->at->getTimestamp(), 60);
        } else {
            // Still checked in: working until 12 midnight, then the day is closed automatically
            $midnight = $at('00:00')->modify('+1 day');
            $result['status'] = $now->getTimestamp() < $midnight->getTimestamp() ? 'working' : 'auto_checkout';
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
        if ($last?->type !== 'in' || $last->at->gte($todayStart)) {
            continue; // checked out, or checked in today (still working)
        }

        Attendance::create([
            'uuid' => (string) Str::uuid(),
            'employee_id' => $employeeId,
            'type' => 'out',
            'at' => $last->at->copy()->tz($tz)->endOfDay()->startOfSecond()->utc(),
            'source' => 'auto',
            'note' => 'No check-out by 12 midnight',
        ]);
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
        'present' => ['Present', 'success'],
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
                TextColumn::make('status')->badge()
                    ->state(fn (Employee $e) => $day($e)['status'] === 'off'
                        ? 'Off · '.$day($e)['off_reason'] : self::STATUS[$day($e)['status']][0])
                    ->color(fn (Employee $e) => self::STATUS[$day($e)['status']][1]),
                TextColumn::make('late')->badge()->color('warning')
                    ->state(fn (Employee $e) => ($m = $day($e)['late_min']) ? "Late {$m} min" : null),
                TextColumn::make('flags')->badge()->color('danger')->state(fn (Employee $e) => array_merge(
                    $day($e)['off_reason'] && $day($e)['in'] ? ['Worked on off day'] : [],
                    $this->flags($day($e)['records']),
                )),
            ])
            ->recordActions([
                Action::make('details')
                    ->icon('heroicon-o-eye')
                    ->modalHeading(fn (Employee $e) => "{$e->name} · ".Carbon::parse($this->date)->format('j M'))
                    ->modalContent(fn (Employee $e) => view('filament.attendance.details', ['records' => $day($e)['records']]))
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
                    $e->duty_start, $records->get($e->id, []),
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
                ? ($a->type === 'in' ? 'In' : 'Out').' '.round($a->distance_from_office_m / 1000, 1).' km from office' : null,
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
                    {{ $a->type === 'in' ? 'Check-in' : 'Check-out' }} · {{ $a->at->tz($tz)->format('H:i') }}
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
    TextColumn::make('type')->badge()->formatStateUsing(fn ($state) => $state === 'in' ? 'Check-in' : 'Check-out'),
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
    val timezone: String = "Asia/Kolkata",   // company time zone: the day ends at 12 midnight here
)

@Serializable data class AttendanceToday(val checkedIn: Boolean = false, val since: Long? = null, val offReason: String? = null)

@Serializable
data class AttendancePayload(
    val uuid: String, val type: String, val at: Long,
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
    val type: String,            // in | out
    val at: Long,
    val status: String,          // pending | rejected (uploaded rows are deleted)
    val payloadJson: String,     // AttendancePayload
    val selfieFile: String?,     // in files/attendance/
    val error: String? = null,
)

@Dao
interface AttendanceDao {
    @Upsert suspend fun save(a: AttendanceEntity)

    @Query("SELECT * FROM attendance WHERE employeeId = :employeeId AND status = 'pending' ORDER BY at LIMIT 1")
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
```

```kotlin
@Volatile var checkedInAt: Long? = null
    private set
@Volatile var remindAt: Long = Long.MAX_VALUE
    private set
@Volatile var trackUntil: Long = Long.MAX_VALUE
    private set

// in init { runBlocking { … } }:
checkedInAt = p[K.CHECKED_IN_AT]
remindAt = p[K.REMIND_AT] ?: Long.MAX_VALUE
trackUntil = p[K.TRACK_UNTIL] ?: Long.MAX_VALUE

val checkedInFlow: Flow<Long?> = context.store.data.map { it[K.CHECKED_IN_AT] }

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
 * Saves a check-in / check-out (offline OK) and starts / stops tracking.
 * Returns an error message, or null on success.
 */
suspend fun punch(context: Context, type: String, selfie: Uri?): String? {
    val c = context.container
    val employeeId = c.session.employeeId ?: return "Not logged in."
    val profile = c.session.profile.first() ?: return "Not logged in."

    val cap = capture(context, waitMs = 20_000)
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

    val payload = AttendancePayload(uuid, type, cap.now, fix.lat, fix.lng, fix.accuracy, fix.isMock, fix.time, cap.clockSuspect)
    c.db.attendance().save(AttendanceEntity(
        uuid = uuid, employeeId = employeeId, type = type, at = cap.now, status = "pending",
        payloadJson = AppJson.encodeToString(AttendancePayload.serializer(), payload), selfieFile = file,
    ))

    if (type == "in") {
        val (remindAt, until) = DutyWindow.compute(cap.now, LocalTime.parse(profile.dutyEnd), ZoneId.of(profile.attendance.timezone))
        c.session.setCheckedIn(cap.now, remindAt, until)
        c.session.setOnDuty(true)
        TrackingService.start(context)       // user tap → app in foreground → allowed (Step 9)
    } else {
        c.session.setCheckedIn(null)
        c.session.setOnDuty(false)
        TrackingService.stop(context)        // onDestroy flushes uploads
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
| Checked in, tracking on | "Checked in 09:12 · Tracking on" | New visit (filled), **Check out** (tonal) |
| Checked in, tracking off (reinstall, or the phone killed it) | "Checked in 09:12 · Tracking off" (warning) | **Resume tracking**, **Check out** |
| Rejected record (rare) | Error banner: "Check-in at 09:12 was not accepted: {error}" + **Dismiss** | — |

On app open: `checkedInAt != null && !isCheckedIn(session, timeKeeper.now())` → the day ended at midnight → `session.setCheckedIn(null)`, Home shows "Not checked in". The server already wrote the automatic check-out; the phone writes nothing.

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

fun startPunch(type: String) = scope.launch {
    val profile = c.session.profile.first() ?: return@launch
    busy = true                                                   // "Getting location…"
    val cap = capture(context, waitMs = 20_000)                   // check before the selfie, not after
    busy = false
    val fix = cap.fix ?: return@launch snackbar.showSnackbar("No location. Turn on location (GPS) and try again.")
    if (type == "in") officeError(profile.attendance, fix)?.let { return@launch snackbar.showSnackbar(it) }

    if (type == "in" || profile.attendance.selfieOnCheckout) {
        punchType = type
        selfieLauncher.launch(Photos.cameraUri(context))
    } else {
        busy = true
        punch(context, type, null)?.let { snackbar.showSnackbar(it) }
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

Change "between Start duty and End duty" to "between check-in and check-out (at the latest 12 midnight)". Add a line: "A selfie is taken at check-in and shared with your employer."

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
    private const CFG = ['late_grace_min' => 15];

    private function r(string $type, string $local, string $source = 'app'): object
    {
        return (object) ['type' => $type, 'source' => $source,
            'at' => new DateTimeImmutable("2026-12-04 $local", new \DateTimeZone('Asia/Kolkata'))];
    }

    private function day(array $records, string $now = '2026-12-05 10:00', string $date = '2026-12-04', ?string $off = null): array
    {
        $tz = new \DateTimeZone('Asia/Kolkata');

        return AttendanceDay::summarize('09:00:00', $records, $date, 'Asia/Kolkata', new DateTimeImmutable($now, $tz), self::CFG, $off);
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
- [ ] Offline check-in/out uploads in order; rejected records visible on Home
- [ ] Sign out blocked while attendance is pending; Play disclosure text updated
- [ ] `AttendanceDayTest`, `WorkCalendarTest`, `AttendanceApiTest`, `DutyWindowTest` pass
