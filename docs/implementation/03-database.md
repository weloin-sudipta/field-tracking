# Step 3 — Database Schema

All tables for tracking, attendance, visit reports (deals, photos, store reviews), products. One migration, models, seed data.

**Prerequisite:** Step 2 done (`php artisan migrate` works).

---

## 3.1 Design rules

| Rule | Why |
|---|---|
| Event times stored as `dateTime` in **UTC** | App timezone is UTC (Step 2); `dateTime` avoids MySQL `TIMESTAMP` timezone conversion and the 2038 limit |
| Coordinates `DECIMAL(10,7)` | ~1 cm precision, exact (no float rounding) |
| `locations` primary key `(employee_id, recorded_at)`, no `id` | Phone retries a failed batch upload → duplicates silently ignored (`insertOrIgnore`); the PK is also the main query index, so no extra unique key |
| `uuid` column on records created offline by the app (attendance, visits) | Same retry safety for everything else the app uploads |
| Latest position copied to `employees.last_*` | Live map reads one row per employee instead of scanning millions of `locations` |
| Visit deal lines store a `product_name` snapshot | Old visits stay correct when products are renamed |
| Products never hard-deleted (`is_active` flag) | Keeps history intact |
| Raw `locations` auto-deleted after `tracker.retention_days` (90) | Shared hosting disk; totals stay in `daily_summaries` |

### Admin vs employee accounts
- **Staff** (web panel) → default `users` table (Filament login, roles from Step 7).
- **Employees** → `employees` table (app login with phone + password, Sanctum token).

---

## 3.2 Relationships

```
employees ─┬─< locations
           ├─< stops >──────────── customers / visits (nullable: named stop)
           ├─< daily_summaries
           ├─< attendances
           ├─< visits >─────────── customers ─< customer_contacts
           │      ├─< visit_items >── products (nullable)   (deal lines)
           │      ├─< visit_photos
           │      └── store_reviews (via review_token, QR web form)
           └─< alerts

product_categories ─< products
```

> Website columns on `products`, the `enquiries` table and `visits.enquiry_id` are not in v1. They come with Step 16 (16 §16.2).

---

## 3.3 Migration

```bash
php artisan make:migration create_tracker_tables
```

Replace the generated file's contents:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        // ---------- People ----------

        Schema::create('employees', function (Blueprint $t) {
            $t->id();
            $t->string('name');
            $t->string('phone', 15)->unique();          // app login
            $t->string('email')->nullable();
            $t->string('password');
            $t->char('color', 7)->default('#2563EB');   // identity colour: avatar + route (never a status colour)
            $t->string('photo_path')->nullable();
            $t->time('duty_start')->default('09:00');   // local time (Asia/Kolkata)
            $t->time('duty_end')->default('19:00');
            $t->string('fcm_token')->nullable();        // push notifications
            $t->boolean('is_active')->default(true);
            // latest position, updated on each batch upload
            $t->decimal('last_lat', 10, 7)->nullable();
            $t->decimal('last_lng', 10, 7)->nullable();
            $t->unsignedSmallInteger('last_bearing')->nullable();
            $t->float('last_speed')->nullable();        // m/s
            $t->unsignedTinyInteger('last_battery')->nullable();
            $t->dateTime('last_seen_at')->nullable();
            $t->string('consent_version', 20)->nullable(); // privacy notice version accepted in the app (Step 4)
            $t->dateTime('consented_at')->nullable();
            $t->timestamps();
        });

        Schema::create('customers', function (Blueprint $t) {   // stores / companies
            $t->id();
            $t->string('name');
            $t->string('phone', 15)->unique();          // duplicate-store check
            $t->string('email')->nullable();
            $t->string('address')->nullable();          // prefilled from GPS on the phone
            $t->string('city', 100)->nullable();
            $t->string('area', 100)->nullable();
            $t->string('pincode', 10)->nullable();
            $t->string('store_type', 20)->nullable();   // retail | wholesale | distributor | other
            $t->string('owner_name')->nullable();
            $t->string('gst_number', 15)->nullable();
            $t->string('photo_path')->nullable();       // storefront
            $t->decimal('lat', 10, 7)->nullable();      // set from first visit
            $t->decimal('lng', 10, 7)->nullable();
            $t->unsignedSmallInteger('radius_m')->default(100); // visit location check
            $t->foreignId('created_by_employee_id')->nullable()->constrained('employees')->nullOnDelete();
            $t->boolean('is_active')->default(true);
            $t->timestamps();
            $t->index(['lat', 'lng']);                  // nearby-store lookup
        });

        Schema::create('customer_contacts', function (Blueprint $t) {
            $t->id();
            $t->foreignId('customer_id')->constrained()->cascadeOnDelete();
            $t->string('name');
            $t->string('phone', 15);
            $t->string('email')->nullable();
            $t->string('designation', 50)->nullable(); // owner | manager | purchase | other
            $t->timestamps();
            $t->unique(['customer_id', 'phone']);
        });

        // ---------- Catalog ----------

        Schema::create('product_categories', function (Blueprint $t) {
            $t->id();
            $t->string('name');
            $t->string('slug')->unique();
            $t->string('image_path')->nullable();
            $t->unsignedInteger('sort_order')->default(0);
            $t->boolean('is_active')->default(true);
            $t->timestamps();
        });

        Schema::create('products', function (Blueprint $t) {
            $t->id();
            $t->foreignId('product_category_id')->constrained();
            $t->string('name');
            $t->string('sku')->nullable()->unique();
            $t->string('short_description', 500)->nullable();
            $t->json('specs')->nullable();              // {"Weight": "2 kg", "Material": "Steel"}
            $t->json('images')->nullable();             // ["products/a.webp", ...] (Filament multi-upload)
            $t->string('brochure_path')->nullable();    // PDF (app opens it, Step 10)
            $t->boolean('is_active')->default(true);
            $t->unsignedInteger('sort_order')->default(0);
            $t->timestamps();
        });

        // ---------- Tracking ----------

        Schema::create('locations', function (Blueprint $t) {
            $t->foreignId('employee_id')->constrained();
            $t->decimal('lat', 10, 7);
            $t->decimal('lng', 10, 7);
            $t->float('accuracy');                      // meters
            $t->float('speed')->nullable();             // m/s
            $t->unsignedSmallInteger('bearing')->nullable(); // 0–359
            $t->string('activity', 12)->nullable();     // still | walking | vehicle | unknown
            $t->unsignedTinyInteger('battery')->nullable();
            $t->boolean('is_mock')->default(false);
            $t->boolean('is_heartbeat')->default(false); // keep-alive fix while still (09 §9.9): shows presence, never adds distance
            $t->dateTime('recorded_at');                // GPS fix time
            $t->dateTime('received_at');                // server time
            $t->primary(['employee_id', 'recorded_at']); // dedupe retries + main query index (no id column)
            $t->index('received_at');                   // summary cron finds new uploads + prune; InnoDB secondary index carries the PK → covering
        });

        Schema::create('stops', function (Blueprint $t) {
            $t->id();
            $t->foreignId('employee_id')->constrained();
            $t->decimal('lat', 10, 7);
            $t->decimal('lng', 10, 7);
            $t->string('address')->nullable();          // filled by geocode cron
            $t->dateTime('start_at');
            $t->dateTime('end_at');
            $t->unsignedInteger('duration_sec');
            $t->foreignId('customer_id')->nullable()->constrained()->nullOnDelete();
            $t->unsignedBigInteger('visit_id')->nullable(); // derived on every recompute (Step 6), no FK
            $t->index(['employee_id', 'start_at']);
            $t->index('start_at');                      // all-employee date-range reports
        });

        Schema::create('daily_summaries', function (Blueprint $t) {
            $t->id();
            $t->foreignId('employee_id')->constrained();
            $t->date('date');                           // local date (Asia/Kolkata)
            $t->unsignedInteger('distance_m')->default(0);
            $t->unsignedInteger('moving_sec')->default(0);
            $t->unsignedInteger('stopped_sec')->default(0);
            $t->unsignedSmallInteger('stop_count')->default(0);
            $t->unsignedInteger('longest_stop_sec')->default(0);
            $t->float('max_speed')->default(0);         // m/s
            $t->unsignedSmallInteger('mock_points')->default(0);
            $t->dateTime('first_at')->nullable();
            $t->dateTime('last_at')->nullable();
            $t->timestamps();
            $t->unique(['employee_id', 'date']);
            $t->index('date');                          // all-employee date-range reports
        });

        // ---------- Field work ----------

        Schema::create('attendances', function (Blueprint $t) {
            $t->id();
            $t->uuid('uuid')->unique();                 // generated on phone
            $t->foreignId('employee_id')->constrained();
            $t->string('type', 3);                      // in | out
            $t->decimal('lat', 10, 7);
            $t->decimal('lng', 10, 7);
            $t->float('accuracy')->nullable();
            $t->string('selfie_path')->nullable();
            $t->dateTime('at');
            $t->timestamps();
            $t->index(['employee_id', 'at']);
            $t->index('at');                            // all-employee date-range reports
        });

        // Visit report (Step 8): store → deal → proof
        Schema::create('visits', function (Blueprint $t) {
            $t->id();
            $t->uuid('uuid')->unique();                 // generated on phone (offline retry safety)
            $t->foreignId('employee_id')->constrained();
            $t->foreignId('customer_id')->constrained();
            $t->foreignId('contact_id')->nullable()->constrained('customer_contacts')->nullOnDelete();
            $t->string('outcome', 20);                  // order | follow_up | not_interested | closed
            $t->string('not_interested_reason', 30)->nullable();
            $t->date('follow_up_on')->nullable();
            $t->text('store_remarks')->nullable();      // employee's remarks about the store (step 1)
            $t->text('notes')->nullable();              // visit notes (step 3)
            $t->unsignedTinyInteger('rating')->nullable(); // 1–5 whole stars, employee's store rating
            $t->string('payment_mode', 10)->nullable(); // cash | online (when anything paid)
            $t->decimal('total_amount', 12, 2)->default(0); // sum of visit_items
            $t->decimal('paid_amount', 12, 2)->default(0);
            // where/when the form was opened (visit start) and submitted
            $t->dateTime('started_at');
            $t->decimal('start_lat', 10, 7)->nullable();
            $t->decimal('start_lng', 10, 7)->nullable();
            $t->float('start_accuracy')->nullable();
            $t->dateTime('submitted_at');
            $t->decimal('lat', 10, 7);
            $t->decimal('lng', 10, 7);
            $t->float('accuracy')->nullable();
            $t->boolean('is_mock')->default(false);
            $t->dateTime('start_location_at')->nullable(); // time of the GPS fix used for start
            $t->dateTime('location_at')->nullable();    // time of the GPS fix used for submit (old fix = flag)
            $t->boolean('clock_suspect')->default(false); // phone clock changed / time in future
            $t->unsignedInteger('distance_from_store_m')->nullable(); // null = new store (no saved location yet)
            $t->string('review_token', 64)->nullable()->unique(); // QR store review link (feature deferred to Step 16; null until then)
            $t->timestamps();
            $t->index(['employee_id', 'started_at']);
            $t->index(['customer_id', 'started_at']);
            $t->index('started_at');                    // all-employee date-range reports
        });

        Schema::create('visit_items', function (Blueprint $t) {   // deal lines
            $t->id();
            $t->foreignId('visit_id')->constrained()->cascadeOnDelete();
            $t->foreignId('product_id')->nullable()->constrained()->nullOnDelete();
            $t->string('product_name');                 // snapshot
            $t->decimal('quantity', 10, 2)->nullable();
            $t->decimal('deal_amount', 12, 2)->nullable(); // null for follow-up interest lines
            $t->decimal('paid_amount', 12, 2)->default(0); // pending = deal − paid (computed)
        });

        Schema::create('visit_photos', function (Blueprint $t) {
            $t->id();
            $t->foreignId('visit_id')->constrained()->cascadeOnDelete();
            $t->string('path');
            $t->string('source', 10);                   // camera | gallery
            $t->dateTime('taken_at')->nullable();
            $t->decimal('lat', 10, 7)->nullable();
            $t->decimal('lng', 10, 7)->nullable();
        });

        Schema::create('store_reviews', function (Blueprint $t) {  // submitted by the store via QR
            $t->id();
            $t->string('review_token', 64)->unique();   // matches visits.review_token (visit may sync later)
            $t->unsignedTinyInteger('rating');          // 1–5 whole stars
            $t->text('comment')->nullable();
            $t->string('reviewer_name')->nullable();
            $t->string('ip', 45)->nullable();
            $t->string('user_agent')->nullable();
            $t->timestamps();
        });

        Schema::create('alerts', function (Blueprint $t) {
            $t->id();
            $t->foreignId('employee_id')->constrained();
            $t->string('type', 30);                     // gps_off | mock_location | low_battery | offline | app_killed | long_stop
            $t->string('message');
            $t->json('data')->nullable();
            $t->dateTime('occurred_at');
            $t->timestamps();
            $t->index(['employee_id', 'occurred_at']); // read state lives in Filament bell notifications (12.2), no read_at
        });
    }

    public function down(): void
    {
        foreach ([
            'alerts', 'store_reviews', 'visit_photos', 'visit_items', 'visits', 'attendances',
            'daily_summaries', 'stops', 'locations', 'products',
            'product_categories', 'customer_contacts', 'customers', 'employees',
        ] as $table) {
            Schema::dropIfExists($table);
        }
    }
};
```

```bash
php artisan migrate
```

> **Deferred tables** (added in their own steps): tasks / beat plans, leave requests. Staff roles and permissions: Step 7.

---

## 3.4 Models

```bash
php artisan make:model Employee
php artisan make:model Customer
php artisan make:model ProductCategory
php artisan make:model Product
php artisan make:model Location
php artisan make:model Stop
php artisan make:model DailySummary
php artisan make:model Attendance
php artisan make:model CustomerContact
php artisan make:model Visit
php artisan make:model VisitItem
php artisan make:model VisitPhoto
php artisan make:model StoreReview
php artisan make:model Alert
```

Disable mass-assignment protection globally (all input goes through validated requests) — `app/Providers/AppServiceProvider.php`:

```php
use Illuminate\Database\Eloquent\Model;

public function boot(): void
{
    Model::unguard();
}
```

**Rule:** never pass `$request->all()` / `$request->input()` to `create`/`update`/`fill` — only `$request->validated()` (or `validate()`'s return) or an explicit array.

### `app/Models/Employee.php`

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Laravel\Sanctum\HasApiTokens;

class Employee extends Authenticatable
{
    use HasApiTokens;

    protected $hidden = ['password', 'fcm_token'];

    protected function casts(): array
    {
        return [
            'password' => 'hashed',
            'is_active' => 'boolean',
            'last_seen_at' => 'datetime',
            'consented_at' => 'datetime',
        ];
    }

    /** Phone normalizer: digits only, last 10 ("+91 98300-12345" → "9830012345"). Same mutator on Customer and CustomerContact; login normalizes input with it too (Step 4). */
    public static function normalizePhone(?string $phone): ?string
    {
        return $phone === null ? null : substr(preg_replace('/\D/', '', $phone), -10);
    }

    protected function phone(): \Illuminate\Database\Eloquent\Casts\Attribute
    {
        return \Illuminate\Database\Eloquent\Casts\Attribute::set(fn ($v) => self::normalizePhone($v));
    }

    public function locations() { return $this->hasMany(Location::class); }
    public function stops() { return $this->hasMany(Stop::class); }
    public function dailySummaries() { return $this->hasMany(DailySummary::class); }
    public function attendances() { return $this->hasMany(Attendance::class); }
    public function visits() { return $this->hasMany(Visit::class); }
    public function alerts() { return $this->hasMany(Alert::class); }
}
```

### `app/Models/Location.php` (auto-prune after `tracker.retention_days`)

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\MassPrunable;
use Illuminate\Database\Eloquent\Model;

class Location extends Model
{
    use MassPrunable;

    public $timestamps = false;
    protected $primaryKey = null;   // composite PK (employee_id, recorded_at): insert/query only, never ->save() a loaded row
    public $incrementing = false;

    protected function casts(): array
    {
        return [
            'recorded_at' => 'datetime',
            'received_at' => 'datetime',
            'is_mock' => 'boolean',
        ];
    }

    public function prunable()
    {
        // received_at has its own index; recorded_at alone doesn't (PK starts with employee_id).
        // Close enough: uploads arrive within max_backlog_days of recording.
        return static::where('received_at', '<', now()->subDays(config('tracker.retention_days', 90))); // config/tracker.php arrives in Step 4
    }

    public function employee() { return $this->belongsTo(Employee::class); }
}
```

Schedule pruning — `routes/console.php`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('model:prune')->daily()->withoutOverlapping(10);
```

### Other models — casts and relations

| Model | Casts | Relations |
|---|---|---|
| `Customer` | `is_active: boolean`, `lat/lng: float` (JSON numbers for the app's store sync, not decimal strings); `phone` mutator = `Employee::normalizePhone()` (copy the `phone()` method) | `contacts()` hasMany `CustomerContact`, `visits()` hasMany, `stops()` hasMany |
| `CustomerContact` | `protected $touches = ['customer'];` (contact change bumps the store's `updated_at` → offline sync picks it up); `phone` mutator = `Employee::normalizePhone()` | `customer()` belongsTo |
| `ProductCategory` | `is_active: boolean` | `products()` hasMany |
| `Product` | `specs: array`, `images: array`, `is_active: boolean` | `category()` belongsTo `ProductCategory` (`product_category_id`) |
| `Stop` | `start_at/end_at: datetime` | `employee()`, `customer()` belongsTo; `$timestamps = false` |
| `DailySummary` | `first_at/last_at: datetime` (keep `date` uncast: plain `Y-m-d` string so `updateOrCreate` matches) | `employee()` belongsTo |
| `Attendance` | `at: datetime` | `employee()` belongsTo |
| `Visit` | `started_at/submitted_at: datetime`, `follow_up_on: date`, `is_mock: boolean`, `total_amount/paid_amount: decimal:2` | `employee()`, `customer()`, `contact()` (`CustomerContact`) belongsTo; `items()` hasMany `VisitItem`; `photos()` hasMany `VisitPhoto`; `review()` hasOne `StoreReview` (`review_token`, `review_token`) |
| `VisitItem` | `quantity/deal_amount/paid_amount: decimal:2` | `visit()`, `product()` belongsTo; `$timestamps = false` |
| `VisitPhoto` | `taken_at: datetime` | `visit()` belongsTo; `$timestamps = false` |
| `StoreReview` | — | `visit()` belongsTo `Visit` (`review_token`, `review_token`) |
| `Alert` | `data: array`, `occurred_at: datetime` | `employee()` belongsTo |

---

## 3.5 Seed data (local only)

`database/seeders/DatabaseSeeder.php`:

```php
<?php

namespace Database\Seeders;

use App\Models\Customer;
use App\Models\Employee;
use App\Models\Product;
use App\Models\ProductCategory;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        // Admin account: php artisan tracker:create-admin (Step 7). Roles: RoleSeeder (Step 7).

        $colors = ['#2563EB', '#DB2777', '#0E7490', '#4338CA', '#A21CAF']; // identity palette (design/02-foundations §4.2), never status colours
        foreach ($colors as $i => $color) {
            Employee::create([
                'name' => 'Employee '.($i + 1),
                'phone' => '900000000'.$i,
                'password' => 'password',
                'color' => $color,
            ]);
        }

        Customer::create(['name' => 'Demo Store', 'phone' => '9800000000', 'lat' => 22.5726, 'lng' => 88.3639, 'address' => 'Kolkata']);

        $cat = ProductCategory::create(['name' => 'General', 'slug' => 'general']);
        Product::create([
            'product_category_id' => $cat->id,
            'name' => 'Sample Product',
            'specs' => ['Weight' => '2 kg'],
        ]);
    }
}
```

```bash
php artisan migrate:fresh --seed
```

---

## 3.6 Storage estimate

Worst case: moving all day at `interval_moving_sec` = 10 → 3,600 points per employee per 10 h day. ~100 bytes per row (data + PK + `received_at` index).

| Employees | Points/day (1 per 10 s, 10 h) | Rows / 90 days | Approx. size |
|---|---|---|---|
| 20 | 72,000 | ~6.5M | ~0.65 GB |
| 50 | 180,000 | ~16M | ~1.6 GB |
| 100 | 360,000 | ~32M | ~3.2 GB |

Fewer points in practice (still periods send 1/min, days off). If disk is tight, lower `tracker.retention_days`. **Check the host's MySQL database size quota at go-live** (shared hosting often caps a single DB at 1–5 GB).

---

## 3.7 Verify

```bash
php artisan migrate:fresh --seed
php artisan tinker --execute="dump(App\Models\Employee::count(), App\Models\Product::first()->specs);"
php artisan model:prune --pretend
```

Duplicate-upload check (second insert must be ignored, count stays 1):

```bash
php artisan tinker --execute="
\$row = ['employee_id'=>1,'lat'=>22.57,'lng'=>88.36,'accuracy'=>5,'recorded_at'=>'2026-01-01 10:00:00','received_at'=>now()];
App\Models\Location::insertOrIgnore([\$row]);
App\Models\Location::insertOrIgnore([\$row]);
dump(App\Models\Location::count());"
```

---

## 3.8 Done when

- [ ] Migration runs on MariaDB locally (and on hosting MySQL later)
- [ ] All 14 models created with casts/relations
- [ ] Seeder creates 5 employees, customer, product
- [ ] Duplicate location insert is ignored (`locations` PK `(employee_id, recorded_at)`, no `id`)
- [ ] `model:prune` scheduled
