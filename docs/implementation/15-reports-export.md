# Step 15 — Reports + Excel / PDF Export

Turn the data from Steps 6, 8 and 11 into the reports managers and HR actually use, each with filters and a download: **distance & time** per employee (day / week / month), the **monthly attendance sheet** (one row per employee, one column per day, totals for payroll), **sales by employee** and **sales by product**.

**Prerequisites:** Steps 6 (daily summaries), 7 (roles), 8 (visits), 11 (attendance + holiday calendar).

---

## 15.1 Reports

| Report | Page | Shows | Download |
|---|---|---|---|
| **Distance & time** | `DailySummaryResource` (new, view-only) | One row per employee per day: distance, moving, stopped, stops, longest stop, top speed, first/last point, fake-GPS points. Group by employee → totals per employee for the chosen dates | Excel |
| **Attendance sheet** | `AttendanceSheet` page (new) | Month grid: P / L / H / AC / A / O per day, totals: present, late, half days, absent, off, worked hours | Excel, **PDF** (print / sign) |
| **Sales by employee** | Visits resource (Step 8) + grouping and totals | Visits, orders, deal total, paid, pending, average rating, grouped by employee / store / outcome | Excel |
| **Sales by product** | `ProductSales` page (new) | Per product: visits, quantity, deal total, paid, pending | Excel |

Week and month = the date filter. There are no separate weekly / monthly pages.

---

## 15.2 Decisions

| Topic | Choice | Why |
|---|---|---|
| Excel | **OpenSpout** (already installed with Filament), streamed `.xlsx` | No new package; streams row by row, so a big month never runs out of memory on shared hosting |
| PDF | **barryvdh/laravel-dompdf** (PLAN §1) | Plain HTML → PDF, no server binaries |
| PDF for which reports | Attendance sheet only | It's the one that gets printed and signed. Other reports are read in Excel |
| Filament's built-in export action | Not used | Needs a queue worker + job batches; shared hosting has only cron |
| Exported rows | Exactly what the table shows (current filters, search, sort) | "What you see is what you download" |
| Who can export | Anyone who can view the report | Same data either way. Restrict later if needed |
| Totals | Filament column summarizers + table grouping | Built in, no custom SQL |
| Attendance logic | Same `AttendanceDay::summarize()` as the Daily page (Step 11) | The sheet can never disagree with the Daily page |
| Days before an employee was added | Blank, not Absent | New joiners shouldn't show 20 absents |

---

## 15.3 Setup

```bash
composer require barryvdh/laravel-dompdf
composer show openspout/openspout     # should already be there (Filament dependency); if not: composer require openspout/openspout
```

### Admin theme (once)

Custom Blade views (Step 11 calendar, Step 14 map, this step) use Tailwind classes that Filament's stock CSS doesn't include. Create the panel theme so they're compiled:

```bash
php artisan make:filament-theme      # panel: admin
```

Follow the command's output: add the generated `resources/css/filament/admin/theme.css` to `vite.config.js` inputs, add `->viteTheme('resources/css/filament/admin/theme.css')` to `AdminPanelProvider`, make sure the theme scans `resources/views/filament/**` (`@source` in v4, `content` in `tailwind.config.js` in v3), then `npm run build`. Deploy the built `public/build` folder (Step 2.9).

---

## 15.4 Export helper

`app/Reports/Export.php`:

```php
<?php

namespace App\Reports;

use Barryvdh\DomPDF\Facade\Pdf;
use OpenSpout\Common\Entity\Row;
use OpenSpout\Writer\XLSX\Writer;
use Symfony\Component\HttpFoundation\StreamedResponse;

final class Export
{
    /** Streams an .xlsx. $rows can be a generator / LazyCollection → constant memory. */
    public static function xlsx(string $filename, array $headings, iterable $rows): StreamedResponse
    {
        return response()->streamDownload(function () use ($headings, $rows) {
            $writer = new Writer;
            $writer->openToFile('php://output');
            $writer->addRow(Row::fromValues($headings));
            foreach ($rows as $row) {
                $writer->addRow(Row::fromValues(array_values($row)));
            }
            $writer->close();
        }, $filename, ['Content-Type' => 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet']);
    }

    public static function pdf(string $filename, string $view, array $data, string $orientation = 'portrait'): StreamedResponse
    {
        $pdf = Pdf::loadView($view, $data)->setPaper('a4', $orientation);

        return response()->streamDownload(fn () => print($pdf->output()), $filename, ['Content-Type' => 'application/pdf']);
    }
}
```

Numbers go into Excel as numbers (not "12.5 km" text), so managers can sum and chart them. Units are in the headings.

Livewire sends a `StreamedResponse` returned from an action to the browser as a download.

---

## 15.5 Distance & time (`DailySummaryResource`)

```bash
php artisan make:filament-resource DailySummary
php artisan shield:generate --all
php artisan db:seed --class=RoleSeeder      # Step 7 matrix already has `dailysummary` (Manager, HR: view)
```

Delete the generated Create / Edit pages. Keep only `index`.

This resource is also what gives `DailySummary` its Shield policy, which the Live map (Step 14) uses for access.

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
        ])
        ->headerActions([
            Action::make('excel')->label('Excel')->icon('heroicon-o-arrow-down-tray')->color('gray')
                ->action(fn (HasTable $livewire) => Export::xlsx(
                    'distance-'.now($tz)->format('Y-m-d').'.xlsx',
                    ['Date', 'Employee', 'Distance (km)', 'Moving (h)', 'Stopped (h)', 'Stops', 'Longest stop (min)',
                        'Top speed (km/h)', 'First', 'Last', 'Fake GPS points'],
                    $livewire->getFilteredSortedTableQuery()->with('employee:id,name')->lazy()
                        ->map(fn (DailySummary $s) => [
                            $s->date, $s->employee->name,
                            round($s->distance_m / 1000, 2), round($s->moving_sec / 3600, 2), round($s->stopped_sec / 3600, 2),
                            $s->stop_count, intdiv($s->longest_stop_sec, 60), round($s->max_speed * 3.6),
                            $s->first_at?->tz($tz)->format('H:i'), $s->last_at?->tz($tz)->format('H:i'), $s->mock_points,
                        ]),
                )),
        ]);
}
```

**Monthly per employee** = set the dates to the month and group by Employee. Each group gets its own totals row, plus a grand total at the bottom.

> Filament v3: `Filament\Tables\Actions\Action`, `->form()` on the filter, `protected static ?string $navigationGroup`. Summarizers: `Filament\Tables\Columns\Summarizers\{Sum, Max}`, grouping: `Filament\Tables\Grouping\Group`.

---

## 15.6 Attendance sheet

### Data (one place for page, Excel and PDF)

`app/Reports/AttendanceSheet.php`:

```php
<?php

namespace App\Reports;

use App\Models\Attendance;
use App\Models\Employee;
use App\Models\Holiday;
use App\Tracking\AttendanceDay;
use App\Tracking\WorkCalendar;
use Illuminate\Support\Carbon;

/** Monthly attendance grid: one row per employee, one cell per day. */
final class AttendanceSheet
{
    /** AttendanceDay status → cell code ('L' = present but late, set below) */
    private const CODES = [
        'present' => 'P', 'half_day' => 'H', 'auto_checkout' => 'AC', 'absent' => 'A',
        'off' => 'O', 'working' => 'W', 'on_break' => 'W', 'not_yet' => '',
    ];

    public const LEGEND = [
        'P' => 'Present', 'L' => 'Present, late', 'H' => 'Half day', 'AC' => 'Forgot to check out (auto check-out)',
        'A' => 'Absent', 'O' => 'Off day / holiday', 'W' => 'Working now',
    ];

    /**
     * @param  string  $month  Y-m
     * @return array{month: Carbon, days: array<string, ?string>, rows: array}
     *   days: date => off reason (null = working day)
     *   rows: [employee, cells: date => [code, title], totals: [present, late, half_day, absent, off, worked_min]]
     */
    public static function build(string $month): array
    {
        $tz = config('app.display_timezone');
        $first = Carbon::parse("$month-01", $tz);
        $end = $first->copy()->addMonth();
        $now = now();
        $today = $now->copy()->tz($tz)->toDateString();
        $holidays = Holiday::all();

        $records = Attendance::where('at', '>=', $first->copy()->utc())->where('at', '<', $end->copy()->utc())
            ->orderBy('at')->orderBy('id')->get()
            ->groupBy(fn (Attendance $a) => $a->employee_id.'|'.$a->at->copy()->tz($tz)->toDateString());

        // Active employees + anyone deactivated later who still has records this month
        $withRecords = $records->keys()->map(fn ($key) => (int) strtok($key, '|'))->unique();
        $employees = Employee::where('is_active', true)->orWhereIn('id', $withRecords)->orderBy('name')->get();

        $days = [];
        for ($d = $first->copy(); $d->lt($end); $d->addDay()) {
            $days[$d->toDateString()] = WorkCalendar::offReason($d, $holidays);
        }

        $rows = $employees->map(function (Employee $e) use ($days, $records, $tz, $now, $today) {
            $joined = $e->created_at->copy()->tz($tz)->toDateString();
            $cells = [];
            $totals = ['present' => 0, 'late' => 0, 'half_day' => 0, 'absent' => 0, 'off' => 0, 'worked_min' => 0];

            foreach ($days as $date => $off) {
                if ($date > $today || $date < $joined) {
                    $cells[$date] = ['code' => '', 'title' => ''];
                    continue;
                }

                $s = AttendanceDay::summarize($e->duty_start, $e->duty_end, $records->get("{$e->id}|$date", []),
                    $date, $tz, $now, config('attendance'), $off);

                $code = $s['status'] === 'present' && $s['late_min'] ? 'L' : self::CODES[$s['status']];
                $cells[$date] = ['code' => $code, 'title' => implode(' · ', array_filter([
                    $s['in'] ? $s['in']->format('H:i').($s['out'] ? '–'.$s['out']->format('H:i') : '') : null,
                    $s['late_min'] ? "late {$s['late_min']} min" : null,
                    $s['worked_min'] !== null ? sprintf('%d:%02d worked', intdiv($s['worked_min'], 60), $s['worked_min'] % 60) : null,
                    $s['status'] === 'off' ? $s['off_reason'] : null,
                ]))];

                match ($s['status']) {
                    'present', 'auto_checkout', 'working', 'on_break' => $totals['present']++,
                    'half_day' => $totals['half_day']++,
                    'absent' => $totals['absent']++,
                    'off' => $totals['off']++,
                    default => null,
                };
                $totals['late'] += $s['late_min'] ? 1 : 0;
                $totals['worked_min'] += $s['worked_min'] ?? 0;
            }

            return ['employee' => $e, 'cells' => $cells, 'totals' => $totals];
        });

        return ['month' => $first, 'days' => $days, 'rows' => $rows->all()];
    }
}
```

Counting rules:
- **Present** includes late days, auto check-out days (the employee did come) and days worked on an off day.
- **Half day** is separate. HR decides how it counts for pay.
- **Worked hours** exclude auto check-out days. Their end time is unknown (Step 11).

> `ponytail:` one `AttendanceDay::summarize()` per employee per day (100 employees × 31 days ≈ 3,000 calls, pure PHP, well under a second). Cache per month if it ever gets slow.

### Page

`app/Filament/Pages/AttendanceSheet.php`:

```php
<?php

namespace App\Filament\Pages;

use App\Models\Attendance;
use App\Reports\AttendanceSheet as Sheet;
use App\Reports\Export;
use BackedEnum;
use Filament\Actions\Action;
use Filament\Pages\Page;
use Filament\Support\Enums\Width;
use Illuminate\Support\Carbon;
use Livewire\Attributes\Url;
use UnitEnum;

class AttendanceSheet extends Page
{
    protected string $view = 'filament.pages.attendance-sheet';

    protected static string|BackedEnum|null $navigationIcon = 'heroicon-o-table-cells';

    protected static string|UnitEnum|null $navigationGroup = 'Reports';

    protected static ?string $navigationLabel = 'Attendance sheet';

    protected Width|string|null $maxContentWidth = Width::Full;

    #[Url]
    public ?string $month = null;   // Y-m

    public static function canAccess(): bool
    {
        return auth()->user()?->can('viewAny', Attendance::class) ?? false;   // Step 7: Super Admin, Manager, HR
    }

    public function mount(): void
    {
        $this->month ??= now(config('app.display_timezone'))->format('Y-m');
        abort_unless(preg_match('/^\d{4}-(0[1-9]|1[0-2])$/', $this->month) === 1, 404);
    }

    public function getTitle(): string
    {
        return 'Attendance · '.Carbon::parse($this->month.'-01')->format('F Y');
    }

    public function sheet(): array
    {
        return Sheet::build($this->month);
    }

    protected function getHeaderActions(): array
    {
        $shift = fn (int $months) => $this->month = Carbon::parse($this->month.'-01')->addMonths($months)->format('Y-m');

        return [
            Action::make('previous')->icon('heroicon-o-chevron-left')->color('gray')->action(fn () => $shift(-1)),
            Action::make('next')->icon('heroicon-o-chevron-right')->color('gray')->action(fn () => $shift(1))
                ->disabled(fn () => $this->month >= now(config('app.display_timezone'))->format('Y-m')),
            Action::make('excel')->label('Excel')->icon('heroicon-o-arrow-down-tray')->color('gray')
                ->action(fn () => $this->excel()),
            Action::make('pdf')->label('PDF')->icon('heroicon-o-document-arrow-down')->color('gray')
                ->action(fn () => Export::pdf("attendance-{$this->month}.pdf", 'reports.attendance-sheet-pdf',
                    ['sheet' => $this->sheet(), 'legend' => Sheet::LEGEND], 'landscape')),
        ];
    }

    private function excel()
    {
        $sheet = $this->sheet();

        return Export::xlsx(
            "attendance-{$this->month}.xlsx",
            array_merge(['Employee', 'Phone'], array_map(fn ($d) => (int) substr($d, 8), array_keys($sheet['days'])),
                ['Present', 'Late', 'Half day', 'Absent', 'Off', 'Worked (h)']),
            array_map(fn (array $r) => array_merge(
                [$r['employee']->name, $r['employee']->phone],
                array_column($r['cells'], 'code'),
                [$r['totals']['present'], $r['totals']['late'], $r['totals']['half_day'], $r['totals']['absent'],
                    $r['totals']['off'], round($r['totals']['worked_min'] / 60, 1)],
            ), $sheet['rows']),
        );
    }
}
```

The Daily attendance page (Step 11) gets a header link to this sheet:

```php
Action::make('sheet')->label('Monthly sheet')->icon('heroicon-o-table-cells')->color('gray')
    ->url(fn () => AttendanceSheet::getUrl(['month' => substr($this->date, 0, 7)])),
```

### Screen view

`resources/views/filament/pages/attendance-sheet.blade.php`:

```blade
<x-filament-panels::page>
    @php($sheet = $this->sheet())
    <style>
        .as-wrap { overflow:auto; max-height:calc(100vh - 12rem); border-radius:.75rem; border:1px solid rgba(127,127,127,.2); }
        .as { border-collapse:collapse; font-size:12px; font-variant-numeric:tabular-nums; }
        .as th, .as td { padding:4px 6px; text-align:center; border-bottom:1px solid rgba(127,127,127,.15); white-space:nowrap; }
        .as thead th { position:sticky; top:0; z-index:1; background:var(--as-bg, #fff); }
        .as .name { position:sticky; left:0; z-index:2; text-align:left; background:var(--as-bg, #fff); min-width:160px; }
        .dark .as-wrap { --as-bg:#18181b; }
        .as .off { background:rgba(127,127,127,.08); }
        .c-P { color:#0F7A4F; } .c-L { color:#B45309; font-weight:600; } .c-H { color:#B45309; } .c-AC { color:#B45309; }
        .c-A { color:#DC2626; font-weight:600; } .c-O { color:#6B7280; } .c-W { color:#2563EB; }
        .dark .c-P { color:#34D399; } .dark .c-A { color:#F87171; } .dark .c-L, .dark .c-H, .dark .c-AC { color:#F2B95A; }
    </style>

    <div class="as-wrap">
        <table class="as">
            <thead>
                <tr>
                    <th class="name">Employee</th>
                    @foreach ($sheet['days'] as $date => $off)
                        <th @class(['off' => $off]) title="{{ $off }}">
                            {{ (int) substr($date, 8) }}<br><small>{{ \Illuminate\Support\Carbon::parse($date)->format('D')[0] }}</small>
                        </th>
                    @endforeach
                    <th>Present</th><th>Late</th><th>Half</th><th>Absent</th><th>Off</th><th>Hours</th>
                </tr>
            </thead>
            <tbody>
                @forelse ($sheet['rows'] as $row)
                    <tr>
                        <td class="name">{{ $row['employee']->name }}</td>
                        @foreach ($row['cells'] as $date => $cell)
                            <td @class(['off' => $sheet['days'][$date], 'c-'.$cell['code'] => $cell['code']]) title="{{ $cell['title'] }}">{{ $cell['code'] }}</td>
                        @endforeach
                        <td>{{ $row['totals']['present'] }}</td>
                        <td>{{ $row['totals']['late'] }}</td>
                        <td>{{ $row['totals']['half_day'] }}</td>
                        <td>{{ $row['totals']['absent'] }}</td>
                        <td>{{ $row['totals']['off'] }}</td>
                        <td>{{ number_format($row['totals']['worked_min'] / 60, 1) }}</td>
                    </tr>
                @empty
                    <tr><td colspan="40" class="name">No employees.</td></tr>
                @endforelse
            </tbody>
        </table>
    </div>

    <p class="text-xs text-gray-500">
        @foreach (\App\Reports\AttendanceSheet::LEGEND as $code => $label)
            <b class="c-{{ $code }}">{{ $code }}</b> {{ $label }}@if (! $loop->last) · @endif
        @endforeach
        · Hover a cell for times.
    </p>
</x-filament-panels::page>
```

### PDF view

`resources/views/reports/attendance-sheet-pdf.blade.php` (Dompdf: plain tables + inline CSS, no flex/grid):

```blade
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <style>
        @page { margin: 24px; }
        body { font-family: DejaVu Sans, sans-serif; font-size: 7pt; color: #111; }
        h1 { font-size: 12pt; margin: 0 0 6px; }
        table { width: 100%; border-collapse: collapse; }
        th, td { border: 0.5px solid #bbb; padding: 2px; text-align: center; }
        td.name, th.name { text-align: left; white-space: nowrap; }
        .off { background: #eee; }
        .A { color: #c00; font-weight: bold; } .L { color: #b45309; font-weight: bold; }
        .sign { margin-top: 28px; width: 100%; } .sign td { border: 0; text-align: left; padding-top: 24px; }
    </style>
</head>
<body>
    <h1>{{ config('app.name') }} · Attendance {{ $sheet['month']->format('F Y') }}</h1>
    <table>
        <thead>
            <tr>
                <th class="name">Employee</th>
                @foreach ($sheet['days'] as $date => $off)
                    <th class="{{ $off ? 'off' : '' }}">{{ (int) substr($date, 8) }}</th>
                @endforeach
                <th>P</th><th>Late</th><th>Half</th><th>Abs</th><th>Off</th><th>Hours</th>
            </tr>
        </thead>
        <tbody>
            @foreach ($sheet['rows'] as $row)
                <tr>
                    <td class="name">{{ $row['employee']->name }}</td>
                    @foreach ($row['cells'] as $date => $cell)
                        <td class="{{ $sheet['days'][$date] ? 'off' : '' }} {{ $cell['code'] }}">{{ $cell['code'] }}</td>
                    @endforeach
                    <td>{{ $row['totals']['present'] }}</td>
                    <td>{{ $row['totals']['late'] }}</td>
                    <td>{{ $row['totals']['half_day'] }}</td>
                    <td>{{ $row['totals']['absent'] }}</td>
                    <td>{{ $row['totals']['off'] }}</td>
                    <td>{{ number_format($row['totals']['worked_min'] / 60, 1) }}</td>
                </tr>
            @endforeach
        </tbody>
    </table>
    <p>
        @foreach ($legend as $code => $label){{ $code }} = {{ $label }}@if (! $loop->last) · @endif @endforeach
        · Generated {{ now(config('app.display_timezone'))->format('j M Y, H:i') }}
    </p>
    <table class="sign"><tr><td>Prepared by: ____________________</td><td>Approved by: ____________________</td></tr></table>
</body>
</html>
```

`DejaVu Sans` ships with Dompdf and covers ₹ and Indian names in Latin script. Names in Hindi / Bengali script need a Noto font registered in Dompdf (add when needed).

---

## 15.7 Sales by employee (Visits resource, Step 8)

Add to the Step 8 `VisitResource` table (keep its columns, filters and view page):

```php
use Filament\Tables\Columns\Summarizers\{Average, Count, Sum, Summarizer};
use Filament\Tables\Grouping\Group;
use Illuminate\Support\Facades\DB;

// Columns: add summarizers
TextColumn::make('outcome')->badge()->formatStateUsing(fn (string $state) => config('visits.outcomes')[$state])
    ->summarize([
        Count::make()->label('Visits'),
        Count::make()->label('Orders')->query(fn ($query) => $query->where('outcome', 'order')),
    ]),
TextColumn::make('total_amount')->label('Deal')->money('INR')->sortable()
    ->summarize(Sum::make()->label('Total')->money('INR')),
TextColumn::make('paid_amount')->label('Paid')->money('INR')
    ->summarize(Sum::make()->label('Total')->money('INR')),
TextColumn::make('pending')->label('Pending')->money('INR')
    ->state(fn (Visit $v) => $v->total_amount - $v->paid_amount)
    ->summarize(Summarizer::make()->label('Total')->money('INR')
        ->using(fn ($query) => $query->sum(DB::raw('total_amount - paid_amount')))),
TextColumn::make('rating')->label('★')
    ->summarize(Average::make()->label('Avg')->numeric(decimalPlaces: 1)),

// Table: grouping
->groups([
    Group::make('employee.name')->label('Employee')->collapsible(),
    Group::make('customer.name')->label('Store')->collapsible(),
    Group::make('outcome')->label('Outcome')
        ->getTitleFromRecordUsing(fn (Visit $v) => config('visits.outcomes')[$v->outcome]),
])

// Table: download
->headerActions([
    Action::make('excel')->label('Excel')->icon('heroicon-o-arrow-down-tray')->color('gray')
        ->action(fn (HasTable $livewire) => Export::xlsx(
            'visits-'.now(config('app.display_timezone'))->format('Y-m-d').'.xlsx',
            ['Date', 'Time', 'Employee', 'Store', 'Store phone', 'City', 'Outcome', 'Products', 'Deal (₹)', 'Paid (₹)',
                'Pending (₹)', 'Payment', 'Follow-up on', 'Employee rating', 'Store review', 'Flags'],
            $livewire->getFilteredSortedTableQuery()->with(['employee:id,name', 'customer:id,name,phone,city', 'items', 'review'])->lazy()
                ->map(function (Visit $v) {
                    $at = $v->submitted_at->tz(config('app.display_timezone'));

                    return [
                        $at->format('Y-m-d'), $at->format('H:i'), $v->employee->name,
                        $v->customer->name, $v->customer->phone, $v->customer->city,
                        config('visits.outcomes')[$v->outcome],
                        $v->items->map(fn ($i) => $i->product_name.($i->quantity ? ' × '.(float) $i->quantity : ''))->join(', '),
                        (float) $v->total_amount, (float) $v->paid_amount, (float) ($v->total_amount - $v->paid_amount),
                        $v->payment_mode, $v->follow_up_on?->format('Y-m-d'), $v->rating, $v->review?->rating,
                        implode(', ', array_filter([
                            $v->is_mock ? 'fake GPS' : null,
                            $v->distance_from_store_m > config('visits.far_from_store_m') ? "far from store ({$v->distance_from_store_m} m)" : null,
                            $v->clock_suspect ? 'clock changed' : null,
                        ])),
                    ];
                }),
        )),
])
```

Typical use: filter **this month**, group by **Employee** → each employee's visits, orders, deal, paid, pending and average rating.

> Filament v3: same summarizer and group classes; `->headerActions([Tables\Actions\Action::make(...)])`. If `Count::make()->query()` is missing in the installed version, drop the "Orders" count and use the Outcome filter instead.

---

## 15.8 Sales by product

`app/Filament/Pages/ProductSales.php`:

```php
<?php

namespace App\Filament\Pages;

use App\Models\Employee;
use App\Models\Visit;
use App\Models\VisitItem;
use App\Reports\Export;
use BackedEnum;
use Filament\Actions\Action;
use Filament\Forms\Components\DatePicker;
use Filament\Pages\Page;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Concerns\InteractsWithTable;
use Filament\Tables\Contracts\HasTable;
use Filament\Tables\Filters\Filter;
use Filament\Tables\Filters\SelectFilter;
use Filament\Tables\Table;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Support\Carbon;
use UnitEnum;

class ProductSales extends Page implements HasTable
{
    use InteractsWithTable;

    protected string $view = 'filament.pages.product-sales';   // contains only: <x-filament-panels::page>{{ $this->table }}</x-filament-panels::page>

    protected static string|BackedEnum|null $navigationIcon = 'heroicon-o-cube';

    protected static string|UnitEnum|null $navigationGroup = 'Reports';

    protected static ?string $navigationLabel = 'Sales by product';

    public static function canAccess(): bool
    {
        return auth()->user()?->can('viewAny', Visit::class) ?? false;   // Step 7: Super Admin, Manager, Sales Coordinator
    }

    public function table(Table $table): Table
    {
        $tz = config('app.display_timezone');

        return $table
            ->query(VisitItem::query()
                ->join('visits', 'visits.id', '=', 'visit_items.visit_id')
                ->selectRaw('MIN(visit_items.id) AS id, visit_items.product_name,
                    COUNT(DISTINCT visit_items.visit_id) AS visit_count, SUM(visit_items.quantity) AS qty,
                    SUM(visit_items.deal_amount) AS deal, SUM(visit_items.paid_amount) AS paid')
                ->groupBy('visit_items.product_name'))
            ->defaultSort('deal', 'desc')
            ->columns([
                TextColumn::make('product_name')->label('Product')->searchable(),
                TextColumn::make('visit_count')->label('Visits')->sortable(),
                TextColumn::make('qty')->label('Quantity')->numeric(decimalPlaces: 0)->sortable(),
                TextColumn::make('deal')->label('Deal')->money('INR')->sortable(),
                TextColumn::make('paid')->label('Paid')->money('INR')->sortable(),
                TextColumn::make('pending')->label('Pending')->money('INR')
                    ->state(fn (VisitItem $i) => $i->deal - $i->paid),
            ])
            ->filters([
                Filter::make('dates')
                    ->schema([                                        // v3: ->form([...])
                        DatePicker::make('from')->default(now($tz)->startOfMonth()),
                        DatePicker::make('until')->default(now($tz)),
                    ])
                    ->query(fn (Builder $q, array $data) => $q
                        ->when($data['from'], fn ($q, $d) => $q->where('visits.started_at', '>=', Carbon::parse($d, $tz)->startOfDay()->utc()))
                        ->when($data['until'], fn ($q, $d) => $q->where('visits.started_at', '<', Carbon::parse($d, $tz)->addDay()->startOfDay()->utc()))),
                SelectFilter::make('employee')->options(fn () => Employee::orderBy('name')->pluck('name', 'id'))
                    ->query(fn (Builder $q, array $data) => $q->when($data['value'], fn ($q, $id) => $q->where('visits.employee_id', $id))),
                SelectFilter::make('outcome')->options(config('visits.outcomes'))->default('order')
                    ->query(fn (Builder $q, array $data) => $q->when($data['value'], fn ($q, $o) => $q->where('visits.outcome', $o))),
            ])
            ->headerActions([
                Action::make('excel')->label('Excel')->icon('heroicon-o-arrow-down-tray')->color('gray')
                    ->action(fn () => Export::xlsx(
                        'product-sales-'.now($tz)->format('Y-m-d').'.xlsx',
                        ['Product', 'Visits', 'Quantity', 'Deal (₹)', 'Paid (₹)', 'Pending (₹)'],
                        $this->getFilteredSortedTableQuery()->get()->map(fn (VisitItem $i) => [
                            $i->product_name, (int) $i->visit_count, (float) $i->qty, (float) $i->deal, (float) $i->paid, (float) ($i->deal - $i->paid),
                        ]),
                    )),
            ]);
    }
}
```

Groups by `product_name` (the snapshot saved on each deal line, Step 3), so renamed or deleted products still report under the name they were sold as. Default filter **Outcome = Order** means "sold". Switch to *Follow-up* to see which products customers are interested in.

> Filament v3: the page also needs `implements HasForms` + `use InteractsWithForms`, and table actions are `Filament\Tables\Actions\Action`.

---

## 15.9 Menu and permissions

```
Reports
├── Distance & time      DailySummary view      Super Admin, Manager, HR
├── Attendance sheet     Attendance view        Super Admin, Manager, HR
└── Sales by product     Visit view             Super Admin, Manager, Sales Coordinator
Visits (Step 8)          Visit view             … + group by employee = sales by employee
```

No new permissions beyond the `dailysummary` ones Shield generates for the new resource (already in the Step 7 matrix).

---

## 15.10 Not covered (later)

| Item | When |
|---|---|
| Scheduled email of reports (e.g. attendance sheet on the 1st) | If HR asks; a monthly scheduled command calling the same `Export` |
| PDF for distance / sales | When someone needs to print them; same `Export::pdf()` + a view |
| Targets vs achievement | Needs targets per employee (PLAN §3 "Sales and visits") |
| Charts on the dashboard (km per day, sales per week) | Filament chart widgets on these same queries, if wanted |
| Leave days in the sheet | When leave requests exist (Step 11 "Not covered") |

---

## 15.11 Tests

### `tests/Feature/AttendanceSheetTest.php`

```php
<?php

namespace Tests\Feature;

use App\Models\Employee;
use App\Reports\AttendanceSheet;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Str;
use Tests\TestCase;

class AttendanceSheetTest extends TestCase
{
    use RefreshDatabase;

    private function ist(string $time): Carbon
    {
        return Carbon::parse($time, 'Asia/Kolkata')->utc();
    }

    private function punch(Employee $e, string $type, string $at): void
    {
        $e->attendances()->create(['uuid' => (string) Str::uuid(), 'type' => $type, 'at' => $this->ist($at), 'lat' => 22.57, 'lng' => 88.36]);
    }

    public function test_month_grid_codes_and_totals(): void
    {
        $this->travelTo($this->ist('2026-12-10 08:00'));   // Thursday, before duty
        $rahul = Employee::create(['name' => 'Rahul', 'phone' => '9000000001', 'password' => 'x',
            'created_at' => $this->ist('2026-11-20 10:00')]);
        $priya = Employee::create(['name' => 'Priya', 'phone' => '9000000002', 'password' => 'x',
            'created_at' => $this->ist('2026-12-05 10:00')]);

        $this->punch($rahul, 'in', '2026-12-01 09:05');  $this->punch($rahul, 'out', '2026-12-01 18:00');   // P
        $this->punch($rahul, 'in', '2026-12-02 09:40');  $this->punch($rahul, 'out', '2026-12-02 18:00');   // L (late 40)
        $this->punch($rahul, 'in', '2026-12-04 09:00');  $this->punch($rahul, 'out', '2026-12-04 12:00');   // H (3 h)

        $sheet = AttendanceSheet::build('2026-12');
        $rows = collect($sheet['rows'])->keyBy(fn ($r) => $r['employee']->name);
        $codes = fn (string $name) => array_column($rows[$name]['cells'], 'code');

        // Dec 1–10: Tue P, Wed L, Thu A, Fri H, Sat A, Sun O, Mon–Wed A, Thu (today, not yet) blank
        $this->assertSame(['P', 'L', 'A', 'H', 'A', 'O', 'A', 'A', 'A', ''], array_slice($codes('Rahul'), 0, 10));
        $this->assertSame('', $codes('Rahul')[10]);                                   // future
        $this->assertSame(
            ['present' => 2, 'late' => 1, 'half_day' => 1, 'absent' => 5, 'off' => 1, 'worked_min' => 535 + 500 + 180],
            $rows['Rahul']['totals'],
        );

        // Priya added on Dec 5 → blank before, absent after
        $this->assertSame(['', '', '', '', 'A', 'O'], array_slice($codes('Priya'), 0, 6));
        $this->assertCount(31, $sheet['days']);
        $this->assertSame('Weekly off (Sunday, default)', $sheet['days']['2026-12-06']);
    }
}
```

### `tests/Feature/ExportTest.php`

```php
<?php

namespace Tests\Feature;

use App\Filament\Pages\AttendanceSheet;
use App\Filament\Pages\ProductSales;
use App\Models\User;
use App\Reports\Export;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Role;
use Symfony\Component\HttpFoundation\StreamedResponse;
use Tests\TestCase;

class ExportTest extends TestCase
{
    use RefreshDatabase;

    private function body(StreamedResponse $response): string
    {
        ob_start();
        $response->sendContent();

        return ob_get_clean();
    }

    public function test_xlsx_is_a_real_spreadsheet(): void
    {
        $response = Export::xlsx('t.xlsx', ['Name', 'Km'], (function () {
            yield ['Rahul', 12.5];
            yield ['Priya', 3];
        })());

        $this->assertStringContainsString('attachment; filename=t.xlsx', $response->headers->get('Content-Disposition'));
        $this->assertStringStartsWith('PK', $this->body($response));   // xlsx = zip
    }

    public function test_pdf_renders(): void
    {
        $this->travelTo(now()->setDate(2026, 12, 10));
        $sheet = \App\Reports\AttendanceSheet::build('2026-12');

        $pdf = $this->body(Export::pdf('a.pdf', 'reports.attendance-sheet-pdf',
            ['sheet' => $sheet, 'legend' => \App\Reports\AttendanceSheet::LEGEND], 'landscape'));

        $this->assertStringStartsWith('%PDF', $pdf);
    }

    public function test_report_pages_follow_role_permissions(): void
    {
        $editor = User::create(['name' => 'E', 'email' => 'e@test.local', 'password' => 'x', 'is_active' => true]);
        $editor->assignRole(Role::findOrCreate('website_editor', 'web'));
        $this->actingAs($editor);

        $this->assertFalse(AttendanceSheet::canAccess());
        $this->assertFalse(ProductSales::canAccess());
    }
}
```

### Manual

| Test | Expected |
|---|---|
| Distance & time, dates = last month, group by Employee | Per-employee totals match the sum of their daily rows; grand total at the bottom |
| Excel on Distance & time with an employee filter | File has only that employee's rows; km column sums in Excel |
| Attendance sheet for the current month | Same status per day as the Daily page for any date you spot-check |
| A holiday added in Step 11 | Column greyed, everyone shows **O**, not **A** |
| Employee who checked in on a Sunday | **P** on that Sunday, counted in Present |
| Attendance PDF | One landscape A4 (or a few pages for many employees), legend and signature lines |
| Visits: this month, group by Employee | Each group shows visits, orders, deal, paid, pending, average ★ |
| Sales by product, outcome Order | Products ranked by deal amount; totals match the Visits page for the same dates |
| Website Editor | No "Reports" menu |

---

## 15.12 Done when

- [ ] `barryvdh/laravel-dompdf` installed; OpenSpout available; admin theme built
- [ ] `App\Reports\Export` (xlsx stream + pdf)
- [ ] Distance & time resource with grouping, totals, Excel; Shield `dailysummary` permissions seeded (Live map access works)
- [ ] Attendance sheet page: month grid, legend, prev/next, Excel, PDF; link from the Daily page
- [ ] Visits table: grouping, totals, Excel
- [ ] Sales by product page with filters and Excel
- [ ] `AttendanceSheetTest`, `ExportTest` and earlier tests pass; manual checks done
