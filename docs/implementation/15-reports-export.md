# Step 15 — Reports + Excel Export / Print

Turn the data from Steps 6, 8 and 11 into the reports managers and HR actually use, each with filters and a download: **distance & time** per employee (day / week / month), the **monthly attendance sheet** (one row per employee, one column per day, totals for payroll), **sales by employee** and **sales by product**.

**Prerequisites:** Steps 6 (daily summaries), 7 (roles), 8 (visits), 11 (attendance + holiday calendar).

---

## 15.1 Reports

| Report | Page | Shows | Download |
|---|---|---|---|
| **Distance & time** | `DailySummaryResource` (view-only, built in Step 14.7) | One row per employee per day: distance, moving, stopped, stops, longest stop, top speed, first/last point, fake-GPS points. Group by employee → totals per employee for the chosen dates | Excel |
| **Attendance sheet** | `AttendanceSheet` page (new) | Month grid: P / LT / H / AC / A / O / L per day, totals: present, late, half days, absent, off, leave, worked hours | Excel, **Print / Save as PDF** (browser, to sign) |
| **Sales by employee** | Visits resource (Step 8) + grouping and totals | Visits, orders, deal total, paid, pending, average rating, grouped by employee / store / outcome | Excel |
| **Sales by product** | `ProductSales` page (new) | Per product: visits, quantity, deal total, paid, pending | Excel |

Week and month = the date filter. There are no separate weekly / monthly pages.

---

## 15.2 Decisions

| Topic | Choice | Why |
|---|---|---|
| Excel | **OpenSpout** (already installed with Filament), `.xlsx` written row by row | No new package |
| Download | Plain **GET** link (`/export/{report}?filters[...]`) to a small controller, same `can()` check as the page. Filament actions only point at it (`->url()`) | A file streamed from a Livewire action goes through Livewire's response (buffered, base64 in JSON); a GET response streams straight to the browser |
| PDF | **None on the server.** The attendance sheet has print CSS (A4 landscape, signature lines) and a **Print / Save as PDF** button (`window.print()`) | No PDF package, fonts or memory limits on shared hosting; every browser saves a PDF from the print dialog, Indian scripts included |
| Print for which reports | Attendance sheet only | It's the one that gets printed and signed. Other reports are read in Excel |
| Filament's built-in export action | Not used | Needs a queue worker + job batches; shared hosting has only cron |
| Exported rows | The table's **filters** (dates, employee, outcome), carried in the download link. Search box and column sort are not carried; the file has a fixed sort | A GET link can't see Livewire state; filters are what managers actually set |
| Who can export | Anyone who can view the report | Same data either way. Restrict later if needed |
| Totals | Filament column summarizers + table grouping | Built in, no custom SQL |
| Attendance logic | Same `Employee::attendanceDays()` as the Daily page (Step 11.8): who is listed, join date, leave, `AttendanceDay::summarize()` | The sheet can never disagree with the Daily page |
| Days before an employee was added / after they were deactivated | Blank, not Absent (`Employee::attendanceDays()`, Step 11.8) | New joiners and leavers shouldn't show 20 absents |

---

## 15.3 Setup

```bash
composer show openspout/openspout     # should already be there (Filament dependency); if not: composer require openspout/openspout
```

### Admin theme (once)

Custom Blade views (Step 11 calendar, Step 14 map, this step) use Tailwind classes that Filament's stock CSS doesn't include. Create the panel theme so they're compiled:

```bash
php artisan make:filament-theme      # panel: admin
```

Follow the command's output: add the generated `resources/css/filament/admin/theme.css` to `vite.config.js` inputs, add `->viteTheme('resources/css/filament/admin/theme.css')` to `AdminPanelProvider`, make sure the theme scans `resources/views/filament/**` (`@source` in v4, `content` in `tailwind.config.js` in v3), then `npm run build`. Deploy the built `public/build` folder (Step 2.9).

---

## 15.4 Export helper + download route

`app/Reports/Export.php`:

```php
<?php

namespace App\Reports;

use OpenSpout\Common\Entity\Row;
use OpenSpout\Writer\XLSX\Writer;
use Symfony\Component\HttpFoundation\StreamedResponse;

final class Export
{
    /** Streams an .xlsx. $rows can be a generator / LazyCollection: rows are written one by one. */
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
}
```

Numbers go into Excel as numbers (not "12.5 km" text), so managers can sum and chart them. Units are in the headings.

`app/Http/Controllers/ExportController.php` — every download, one place. The page's filter state comes in the query string (`filters[dates][from]=…`, the same shape as Filament's `$tableFilters`):

```php
<?php

namespace App\Http\Controllers;

use App\Models\Attendance;
use App\Models\DailySummary;
use App\Models\Visit;
use App\Models\VisitItem;
use App\Reports\AttendanceSheet;
use App\Reports\Export;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;

class ExportController extends Controller
{
    private const MODEL = [   // report => model whose viewAny the page itself checks
        'distance' => DailySummary::class,
        'attendance' => Attendance::class,
        'visits' => Visit::class,
        'products' => Visit::class,
    ];

    public function __invoke(Request $request, string $report)
    {
        abort_unless(isset(self::MODEL[$report]), 404);
        abort_unless($request->user()?->is_active && $request->user()->can('viewAny', self::MODEL[$report]), 403);

        $tz = config('app.display_timezone');
        $f = fn (string $key) => $request->input("filters.$key");
        $day = fn (?string $d, int $add = 0) => Carbon::parse($d, $tz)->addDays($add)->startOfDay()->utc();
        $stamp = now($tz)->format('Y-m-d');

        return match ($report) {
            'distance' => Export::xlsx("distance-$stamp.xlsx",
                ['Date', 'Employee', 'Distance (km)', 'Moving (h)', 'Stopped (h)', 'Stops', 'Longest stop (min)',
                    'Top speed (km/h)', 'First', 'Last', 'Fake GPS points'],
                DailySummary::with('employee:id,name')
                    ->when($f('dates.from'), fn ($q, $d) => $q->where('date', '>=', $d))
                    ->when($f('dates.until'), fn ($q, $d) => $q->where('date', '<=', $d))
                    ->when($f('employee.value'), fn ($q, $id) => $q->where('employee_id', $id))
                    ->orderByDesc('date')->orderBy('id')->lazy()          // id: stable pages for lazy()
                    ->map(fn (DailySummary $s) => [
                        $s->date, $s->employee->name,
                        round($s->distance_m / 1000, 2), round($s->moving_sec / 3600, 2), round($s->stopped_sec / 3600, 2),
                        $s->stop_count, intdiv($s->longest_stop_sec, 60), round($s->max_speed * 3.6),
                        $s->first_at?->tz($tz)->format('H:i'), $s->last_at?->tz($tz)->format('H:i'), $s->mock_points,
                    ])),

            'attendance' => AttendanceSheet::xlsx((string) $request->query('month')),   // 15.6

            'visits' => Export::xlsx("visits-$stamp.xlsx",
                ['Date', 'Time', 'Employee', 'Store', 'Store phone', 'City', 'Outcome', 'Products', 'Deal (₹)', 'Paid (₹)',
                    'Pending (₹)', 'Payment', 'Follow-up on', 'Employee rating', 'Store review', 'Flags'],
                Visit::with(['employee:id,name', 'customer:id,name,phone,city', 'items', 'review'])
                    ->when($f('dates.from'), fn ($q, $d) => $q->where('started_at', '>=', $day($d)))
                    ->when($f('dates.until'), fn ($q, $d) => $q->where('started_at', '<', $day($d, 1)))
                    ->when($f('employee.value'), fn ($q, $id) => $q->where('employee_id', $id))
                    ->when($f('outcome.value'), fn ($q, $o) => $q->where('outcome', $o))
                    ->orderByDesc('submitted_at')->orderBy('id')->lazy()
                    ->map(function (Visit $v) use ($tz) {
                        $at = $v->submitted_at->tz($tz);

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
                    })),

            'products' => Export::xlsx("product-sales-$stamp.xlsx",
                ['Product', 'Visits', 'Quantity', 'Deal (₹)', 'Paid (₹)', 'Pending (₹)'],
                VisitItem::productSales()                                  // 15.8, one row per product (small)
                    ->when($f('dates.from'), fn ($q, $d) => $q->where('visits.started_at', '>=', $day($d)))
                    ->when($f('dates.until'), fn ($q, $d) => $q->where('visits.started_at', '<', $day($d, 1)))
                    ->when($f('employee.value'), fn ($q, $id) => $q->where('visits.employee_id', $id))
                    ->when($f('outcome.value'), fn ($q, $o) => $q->where('visits.outcome', $o))
                    ->orderByDesc('deal')->get()
                    ->map(fn (VisitItem $i) => [
                        $i->product_name, (int) $i->visit_count, (float) $i->qty, (float) $i->deal, (float) $i->paid, (float) ($i->deal - $i->paid),
                    ])),
        };
    }
}
```

The filter keys (`dates`, `employee`, `outcome`) must match the filter names on each table (15.7: the Step 8 Visits filters; rename here if they differ). Filters not listed (e.g. "flagged") are not carried.

`routes/web.php` — inside the admin domain group (next to the Step 11 selfie route):

```php
use App\Http\Controllers\ExportController;

Route::get('/export/{report}', ExportController::class)->name('export');
```

Same session as the panel; a guest or a role without the page's permission gets 403. Each page's download action is a link:

```php
Action::make('excel')->label('Excel')->icon('heroicon-o-arrow-down-tray')->color('gray')
    ->url(fn (HasTable $livewire) => route('export', ['report' => 'distance', 'filters' => $livewire->tableFilters])),
```

---

## 15.5 Distance & time (`DailySummaryResource`)

The resource itself (columns, totals, grouping, filters) is built in Step 14.7, because the Live map needs its policy. This step only adds the download, in `table()`:

```php
->headerActions([
    Action::make('excel')->label('Excel')->icon('heroicon-o-arrow-down-tray')->color('gray')
        ->url(fn (HasTable $livewire) => route('export', ['report' => 'distance', 'filters' => $livewire->tableFilters])),
])
```

> Filament v3: `Filament\Tables\Actions\Action`.

---

## 15.6 Attendance sheet

### Data (one place for page, Excel and print)

`app/Reports/AttendanceSheet.php`:

```php
<?php

namespace App\Reports;

use App\Models\Employee;
use App\Models\Holiday;
use App\Tracking\WorkCalendar;
use Illuminate\Support\Carbon;
use Symfony\Component\HttpFoundation\StreamedResponse;

/** Monthly attendance grid: one row per employee, one cell per day. */
final class AttendanceSheet
{
    /** AttendanceDay status → cell code ('LT' = present but late, set below) */
    private const CODES = [
        'present' => 'P', 'half_day' => 'H', 'auto_checkout' => 'AC', 'absent' => 'A',
        'off' => 'O', 'leave' => 'L', 'working' => 'W', 'on_break' => 'W', 'not_yet' => '',
    ];

    public const LEGEND = [
        'P' => 'Present', 'LT' => 'Present, late', 'H' => 'Half day', 'AC' => 'Forgot to check out (auto check-out)',
        'A' => 'Absent', 'O' => 'Off day / holiday', 'L' => 'Leave', 'W' => 'Working now',
    ];

    /**
     * @param  string  $month  Y-m
     * @return array{month: Carbon, days: array<string, ?string>, rows: array}
     *   days: date => company off reason (null = working day)
     *   rows: [employee, cells: date => [code, title], totals: [present, late, half_day, absent, off, leave, worked_min]]
     */
    public static function build(string $month): array
    {
        $tz = config('app.display_timezone');
        $first = Carbon::parse("$month-01", $tz);
        $holidays = Holiday::all();

        $days = [];
        for ($d = $first->copy(); $d->month === $first->month; $d->addDay()) {
            $days[$d->toDateString()] = WorkCalendar::offReason($d, $holidays);   // column tint: company calendar
        }

        // Same people, join dates, leave and day logic as the Daily page (Step 11.8)
        $rows = Employee::attendanceDays(array_key_first($days), array_key_last($days))->map(function (array $row) {
            $cells = [];
            $totals = ['present' => 0, 'late' => 0, 'half_day' => 0, 'absent' => 0, 'off' => 0, 'leave' => 0, 'worked_min' => 0];

            foreach ($row['days'] as $date => $s) {
                if ($s === null) {                                  // future, or before the employee was added
                    $cells[$date] = ['code' => '', 'title' => ''];
                    continue;
                }

                $code = $s['status'] === 'present' && $s['late_min'] ? 'LT' : self::CODES[$s['status']];
                $cells[$date] = ['code' => $code, 'title' => implode(' · ', array_filter([
                    $s['in'] ? $s['in']->format('H:i').($s['out'] ? '–'.$s['out']->format('H:i') : '') : null,
                    $s['late_min'] ? "late {$s['late_min']} min" : null,
                    $s['worked_min'] !== null ? sprintf('%d:%02d worked', intdiv($s['worked_min'], 60), $s['worked_min'] % 60) : null,
                    in_array($s['status'], ['off', 'leave'], true) ? $s['off_reason'] : null,
                ]))];

                match ($s['status']) {
                    'present', 'auto_checkout', 'working', 'on_break' => $totals['present']++,
                    'half_day' => $totals['half_day']++,
                    'absent' => $totals['absent']++,
                    'off' => $totals['off']++,
                    'leave' => $totals['leave']++,
                    default => null,
                };
                $totals['late'] += $s['late_min'] ? 1 : 0;
                $totals['worked_min'] += $s['worked_min'] ?? 0;
            }

            return ['employee' => $row['employee'], 'cells' => $cells, 'totals' => $totals];
        });

        return ['month' => $first, 'days' => $days, 'rows' => $rows->values()->all()];
    }

    /** Excel download (ExportController, 15.4). */
    public static function xlsx(string $month): StreamedResponse
    {
        abort_unless(preg_match('/^\d{4}-(0[1-9]|1[0-2])$/', $month) === 1, 404);
        $sheet = self::build($month);

        return Export::xlsx(
            "attendance-{$month}.xlsx",
            array_merge(['Employee', 'Phone'], array_map(fn ($d) => (int) substr($d, 8), array_keys($sheet['days'])),
                ['Present', 'Late', 'Half day', 'Absent', 'Off', 'Leave', 'Worked (h)']),
            array_map(fn (array $r) => array_merge(
                [$r['employee']->name, $r['employee']->phone],
                array_column($r['cells'], 'code'),
                [$r['totals']['present'], $r['totals']['late'], $r['totals']['half_day'], $r['totals']['absent'],
                    $r['totals']['off'], $r['totals']['leave'], round($r['totals']['worked_min'] / 60, 1)],
            ), $sheet['rows']),
        );
    }
}
```

Counting rules:
- **Present** includes late days, auto check-out days (the employee did come) and days worked on an off day or leave.
- **Leave** (L) is a per-employee rule in the holiday calendar (Step 11.6); the column isn't tinted because others work that day.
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
                ->url(fn () => route('export', ['report' => 'attendance', 'month' => $this->month])),
            Action::make('print')->label('Print / Save as PDF')->icon('heroicon-o-printer')->color('gray')
                ->alpineClickHandler('window.print()'),                // browser print dialog → printer or "Save as PDF"
        ];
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
        .c-P { color:#0F7A4F; } .c-LT { color:#B45309; font-weight:600; } .c-H { color:#B45309; } .c-AC { color:#B45309; }
        .c-A { color:#DC2626; font-weight:600; } .c-O, .c-L { color:#6B7280; } .c-W { color:#2563EB; }
        .dark .c-P { color:#34D399; } .dark .c-A { color:#F87171; } .dark .c-LT, .dark .c-H, .dark .c-AC { color:#F2B95A; }
        .as-print { display:none; }

        /* Print / Save as PDF: only the sheet, A4 landscape, black on white, signature lines */
        @media print {
            @page { size: A4 landscape; margin: 10mm; }
            body * { visibility:hidden; }
            .as-sheet, .as-sheet * { visibility:visible; }
            .as-sheet { position:absolute; left:0; top:0; width:100%; }
            .as-print { display:block; }
            .as-wrap { overflow:visible; max-height:none; border:0; border-radius:0; }
            .as { width:100%; font-size:7pt; }
            .as th, .as td { padding:1px 2px; border:.5px solid #999; color:#000 !important; background:#fff; }
            .as thead th, .as .name { position:static; }
            .as .off { background:#eee; }
            .as thead { display:table-header-group; }        /* header row repeats on every page */
            .as tr { break-inside:avoid; }
            .as-sign { display:flex; gap:4rem; margin-top:2rem; font-size:9pt; }
        }
    </style>

    <div class="as-sheet">
    <h1 class="as-print" style="font-size:12pt; margin:0 0 6px;">{{ config('app.name') }} · Attendance {{ $sheet['month']->format('F Y') }}</h1>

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
                    <th>Present</th><th>Late</th><th>Half</th><th>Absent</th><th>Off</th><th>Leave</th><th>Hours</th>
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
                        <td>{{ $row['totals']['leave'] }}</td>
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
        <span class="as-print">Printed {{ now(config('app.display_timezone'))->format('j M Y, H:i') }}</span>
    </p>
    <div class="as-print as-sign">
        <span>Prepared by: ____________________</span><span>Approved by: ____________________</span>
    </div>
    </div>
</x-filament-panels::page>
```

**Print / Save as PDF** opens the browser's print dialog; the print CSS hides the panel (menu, top bar, buttons) and prints only the sheet with a title and signature lines. Chrome / Edge: set Destination "Save as PDF" for a file. Many employees → several pages, each with the day header. The browser's own fonts render Hindi / Bengali names too.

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

// Table: download (rows built in ExportController, 15.4 — same columns as before: date, store, products, deal, paid, pending, flags …)
->headerActions([
    Action::make('excel')->label('Excel')->icon('heroicon-o-arrow-down-tray')->color('gray')
        ->url(fn (HasTable $livewire) => route('export', ['report' => 'visits', 'filters' => $livewire->tableFilters])),
])
```

Typical use: filter **this month**, group by **Employee** → each employee's visits, orders, deal, paid, pending and average rating.

> Filament v3: same summarizer and group classes; `->headerActions([Tables\Actions\Action::make(...)])`. Step 8's filter names must be `dates` (from / until), `employee`, `outcome` for the download to carry them (15.4). If `Count::make()->query()` is missing in the installed version, drop the "Orders" count and use the Outcome filter instead.

---

## 15.8 Sales by product

`app/Filament/Pages/ProductSales.php`:

```php
<?php

namespace App\Filament\Pages;

use App\Models\Employee;
use App\Models\Visit;
use App\Models\VisitItem;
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
            ->query(VisitItem::productSales())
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
                    ->url(fn () => route('export', ['report' => 'products', 'filters' => $this->tableFilters])),
            ]);
    }
}
```

`app/Models/VisitItem.php` — add (one query for the page and the download):

```php
use Illuminate\Database\Eloquent\Builder;

/** One row per product name: visits, quantity, deal, paid. Filters go on `visits.*` columns. */
public static function productSales(): Builder
{
    return static::query()
        ->join('visits', 'visits.id', '=', 'visit_items.visit_id')
        ->selectRaw('MIN(visit_items.id) AS id, visit_items.product_name,
            COUNT(DISTINCT visit_items.visit_id) AS visit_count, SUM(visit_items.quantity) AS qty,
            SUM(visit_items.deal_amount) AS deal, SUM(visit_items.paid_amount) AS paid')
        ->groupBy('visit_items.product_name');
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
| Print view for distance / sales | When someone needs to print them; same print CSS approach as the attendance sheet |
| Targets vs achievement | Needs targets per employee (PLAN §3 "Sales and visits") |
| Charts on the dashboard (km per day, sales per week) | Filament chart widgets on these same queries, if wanted |

---

## 15.11 Tests

### `tests/Feature/AttendanceSheetTest.php`

```php
<?php

namespace Tests\Feature;

use App\Filament\Resources\Attendances\Pages\DailyAttendance;
use App\Models\Employee;
use App\Models\Holiday;
use App\Models\User;
use App\Reports\AttendanceSheet;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Str;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;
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
        Holiday::create(['type' => 'once', 'date' => '2026-12-07', 'employee_id' => $rahul->id, 'reason' => 'Sick']); // L

        $sheet = AttendanceSheet::build('2026-12');
        $rows = collect($sheet['rows'])->keyBy(fn ($r) => $r['employee']->name);
        $codes = fn (string $name) => array_column($rows[$name]['cells'], 'code');

        // Dec 1–10: Tue P, Wed LT (late), Thu A, Fri H, Sat A, Sun O, Mon L (leave), Tue–Wed A, Thu (today, not yet) blank
        $this->assertSame(['P', 'LT', 'A', 'H', 'A', 'O', 'L', 'A', 'A', ''], array_slice($codes('Rahul'), 0, 10));
        $this->assertSame('', $codes('Rahul')[10]);                                   // future
        $this->assertSame(
            ['present' => 2, 'late' => 1, 'half_day' => 1, 'absent' => 4, 'off' => 1, 'leave' => 1, 'worked_min' => 535 + 500 + 180],
            $rows['Rahul']['totals'],
        );

        // Priya added on Dec 5 → blank before, absent after
        $this->assertSame(['', '', '', '', 'A', 'O', 'A'], array_slice($codes('Priya'), 0, 7));   // Rahul's leave isn't hers
        $this->assertCount(31, $sheet['days']);
        $this->assertSame('Weekly off', $sheet['days']['2026-12-06']);          // seeded rule (Step 11.6)
        $this->assertNull($sheet['days']['2026-12-07']);                        // leave doesn't tint the column
    }

    public function test_daily_page_lists_the_same_people_as_the_sheet(): void
    {
        $this->travelTo($this->ist('2026-12-03 18:00'));
        Employee::create(['name' => 'Rahul', 'phone' => '9000000001', 'password' => 'x', 'created_at' => $this->ist('2026-11-20 10:00')]);
        Employee::create(['name' => 'Priya', 'phone' => '9000000002', 'password' => 'x', 'created_at' => $this->ist('2026-12-05 10:00')]);
        $gone = Employee::create(['name' => 'Old', 'phone' => '9000000003', 'password' => 'x', 'created_at' => $this->ist('2026-11-01 10:00')]);
        $this->punch($gone, 'in', '2026-12-02 09:00');
        $gone->update(['is_active' => false]);                                  // deactivated Dec 3 (Step 7 sets deactivated_at)
        $this->travelTo($this->ist('2026-12-10 12:00'));

        $admin = User::create(['name' => 'A', 'email' => 'a@test.local', 'password' => 'x', 'is_active' => true]);
        $admin->assignRole(Role::findOrCreate('super_admin', 'web'));
        $this->actingAs($admin);
        Filament::setCurrentPanel(Filament::getPanel('admin'));
        $sheet = AttendanceSheet::build('2026-12');

        foreach (['2026-12-02', '2026-12-04', '2026-12-06', '2026-12-08'] as $date) {   // before / after joining and leaving
            $listed = collect($sheet['rows'])->filter(fn ($r) => $r['cells'][$date]['code'] !== '')->pluck('employee');

            Livewire::withQueryParams(['date' => $date])->test(DailyAttendance::class)
                ->assertCanSeeTableRecords($listed)
                ->assertCountTableRecords($listed->count());
        }
    }
}
```

### `tests/Feature/ExportTest.php`

```php
<?php

namespace Tests\Feature;

use App\Filament\Pages\AttendanceSheet;
use App\Filament\Pages\ProductSales;
use App\Models\DailySummary;
use App\Models\Employee;
use App\Models\User;
use App\Reports\Export;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Role;
use Symfony\Component\HttpFoundation\StreamedResponse;
use Tests\TestCase;

class ExportTest extends TestCase
{
    use RefreshDatabase;

    private function staff(string $role): User
    {
        $user = User::create(['name' => $role, 'email' => $role.'@test.local', 'password' => 'x', 'is_active' => true]);
        $user->assignRole(Role::findOrCreate($role, 'web'));

        return $user;
    }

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

    public function test_download_through_the_get_route(): void
    {
        $this->travelTo(now()->setDate(2026, 12, 10));
        $rahul = Employee::create(['name' => 'Rahul', 'phone' => '9000000001', 'password' => 'x']);
        DailySummary::create(['employee_id' => $rahul->id, 'date' => '2026-12-01', 'distance_m' => 12500]);
        $admin = 'http://'.config('app.admin_domain');
        $url = $admin.'/export/distance?'.http_build_query(['filters' => ['dates' => ['from' => '2026-12-01', 'until' => '2026-12-31']]]);

        $this->get($url)->assertForbidden();                                            // not logged in
        $this->actingAs($this->staff('website_editor'))->get($url)->assertForbidden();  // no Distance & time permission

        $this->actingAs($this->staff('super_admin'));
        $res = $this->get($url)->assertOk();
        $this->assertStringContainsString('attachment; filename=distance-', $res->headers->get('Content-Disposition'));
        $this->assertStringStartsWith('PK', $res->streamedContent());

        $this->get($admin.'/export/attendance?month=2026-12')->assertOk();
        $this->get($admin.'/export/attendance?month=2026-13')->assertNotFound();
        $this->get($admin.'/export/nope')->assertNotFound();
    }

    public function test_report_pages_follow_role_permissions(): void
    {
        $this->actingAs($this->staff('website_editor'));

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
| Attendance sheet → **Print / Save as PDF** (Chrome: Save as PDF) | Only the sheet: one landscape A4 (or a few pages with the header repeated), title, legend, signature lines; no menu or buttons; readable in dark mode too |
| Excel on any report with a 200-day date range | Download starts at once (GET link), file opens in Excel |
| Employee with leave on a working day | **L** in the sheet, counted in Leave, not Absent; Daily page shows "Leave · reason" |
| Visits: this month, group by Employee | Each group shows visits, orders, deal, paid, pending, average ★ |
| Sales by product, outcome Order | Products ranked by deal amount; totals match the Visits page for the same dates |
| Website Editor | No "Reports" menu |

---

## 15.12 Done when

- [ ] OpenSpout available (no PDF package); admin theme built
- [ ] `App\Reports\Export` (xlsx stream) + `ExportController` GET route `/export/{report}` with the page's permission check; all Excel actions are `->url()` links
- [ ] Excel on the Distance & time resource (built in Step 14.7)
- [ ] Attendance sheet page: month grid (LT late, L leave), legend, prev/next, Excel, Print / Save as PDF (print CSS, signature lines); same people and days as the Daily page; link from the Daily page
- [ ] Visits table: grouping, totals, Excel
- [ ] Sales by product page with filters and Excel
- [ ] `AttendanceSheetTest`, `ExportTest` and earlier tests pass; manual checks done
