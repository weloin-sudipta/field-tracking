# Step 8 — Visit Reports (Store → Deal → Proof)

A field employee visits a store and files a 3-step report. The report names the employee's stop in their activity timeline. (QR store review, §8.6: deferred to Step 16.)

**Prerequisite:** Steps 3–7. Schema for `customers`, `customer_contacts`, `visits`, `visit_items`, `visit_photos`, `store_reviews` is in the Step 3 migration.

---

## 8.1 Flow

```
Employee opens "New visit"                                   (GPS + time saved = visit start)
 │
 ├─ [1] STORE   nearby stores (GPS, 300 m) / search / + new store   ← from the phone's local store copy
 │              name*, phone*, email, address (GPS prefill), city, area, pincode,
 │              store type, owner, GST, storefront photo, remarks about store
 │
 ├─ [2] DEAL    outcome*: Order · Follow-up · Not interested · Shop closed
 │              Order:     products* (dropdown → image, specs, brochure; NO price)
 │                         per product: quantity, deal amount*, paid amount*
 │                         payment mode* (cash / online) if anything paid
 │              Follow-up: products of interest, follow-up date*
 │              Not int.:  reason*
 │              contact person: name*, phone*, email, designation  (Order / Follow-up)
 │
 ├─ [3] PROOF   photos* (≥ 1 from camera; gallery extra), notes, rating ★★★★☆*
 │
 └─ SUBMIT  ──► saved on phone (works offline) ──► uploaded when online
                 │                                   (GPS + time saved = visit end)
                 └─► (Step 16, deferred) QR modal: store scans → web form → star review
```

`*` = required. Full rules in 8.3.

---

## 8.2 Decisions

| Topic | Decision |
|---|---|
| Repeat visits | Step 1 starts with **nearby + search**; new store only if not found. Phone is unique → duplicate check |
| Several products | Yes — any number of deal lines per visit |
| Price | Never sent to the app. Employee enters the deal amount |
| Pending amount | Computed (deal − paid), never typed |
| Payment | Only **mode** (cash / online) recorded. No payment collection / follow-up payment feature |
| Visit outcome | Required: `order`, `follow_up`, `not_interested`, `closed` |
| Contact person | Saved on the **store** (reused next visit), linked to the visit |
| Remarks | Step 1 "Remarks about store" = employee's remarks (per visit, history kept) |
| Rating (step 3) | Employee's rating of the store, **1–5 whole stars** |
| Store review | **Deferred to Step 16** (§8.6). Not built in Step 8 |
| Proof photos | ≥ 1 camera photo required; gallery photos allowed, labelled; max 10 |
| Offline | Whole report works offline (8.9a): local copy of all stores + products, report queued on phone, uploaded later; same `uuid` = no duplicates |
| Location check | Submit GPS vs store's saved location; > 100 m (or store radius) → flagged + alert |
| Activity | Stop containing the visit time is named after the store (Step 6) |
| Editing after submit | Uploaded reports are locked for the employee; admin can view (edit later if needed). **Needs fix** (server answered `422`, report not saved): employee can edit every form field — store pick / new-store fields, contact, outcome, deal lines, photos, notes, rating — and resend with the same `uuid`. Visit start/submit time and GPS stay as first captured |

---

## 8.3 Field rules

### Step 1 — Store

| Field | Required | Rule |
|---|---|---|
| Existing store (pick) | — | Nearby list sorted by distance, or search by name/phone |
| Store / company name | ✅ (new store) | max 255 |
| Store phone | ✅ (new store) | 10–15 digits, unique; if it already exists → app offers that store |
| Email | — | valid email |
| Address | — | Prefilled from GPS (reverse geocode on phone), editable |
| City / area / pincode | — | Prefilled when available |
| Store type | — | retail / wholesale / distributor / other |
| Owner name | — | |
| GST number | — | 15 chars |
| Storefront photo | — | camera, once per store |
| Remarks about store | — | max 2,000 |

### Step 2 — Deal (by outcome)

| Field | Order | Follow-up | Not interested | Shop closed |
|---|---|---|---|---|
| Products | ✅ ≥ 1 | optional (interest) | — | — |
| Quantity per product | optional | optional | — | — |
| Deal amount per product | ✅ > 0 | — | — | — |
| Paid amount per product | ✅ (0 allowed), ≤ deal | — | — | — |
| Payment mode (cash/online) | ✅ if total paid > 0 | — | — | — |
| Follow-up date | — | ✅ | — | — |
| Not-interested reason | — | — | ✅ | — |
| Contact person (name, phone) | ✅ | ✅ | optional | — |
| Contact email, designation | optional | optional | optional | — |

Product picker shows: image(s), name, category, short description, specs, brochure (opens PDF). **No price.**

### Step 3 — Proof

| Field | Order | Follow-up | Not interested | Shop closed |
|---|---|---|---|---|
| Photos (≥ 1 camera, max 10) | ✅ | ✅ | ✅ | ✅ (photo of closed shop) |
| Notes | optional | optional | optional | optional |
| Rating 1–5 stars | ✅ | ✅ | ✅ | — |

### Automatic (no input)

Visit start time + GPS (form opened), submit time + GPS + accuracy, fake-GPS flag, distance from store, photo source/time/GPS.

---

## 8.4 Option lists

`config/visits.php`:

```php
<?php

// Sent to the app in /login and /me (visit_options). Labels shown in the app and admin.
return [
    'outcomes' => [
        'order' => 'Order / deal',
        'follow_up' => 'Interested – follow up',
        'not_interested' => 'Not interested',
        'closed' => 'Shop closed / owner not available',
    ],
    'not_interested_reasons' => [
        'price' => 'Price too high',
        'has_supplier' => 'Already has a supplier',
        'no_demand' => 'No demand',
        'not_decision_maker' => 'Not the decision maker',
        'other' => 'Other',
    ],
    'store_types' => [
        'retail' => 'Retail',
        'wholesale' => 'Wholesale',
        'distributor' => 'Distributor',
        'other' => 'Other',
    ],
    'designations' => [
        'owner' => 'Owner',
        'manager' => 'Manager',
        'purchase' => 'Purchase',
        'other' => 'Other',
    ],
    'payment_modes' => ['cash' => 'Cash', 'online' => 'Online'],
    'max_photos' => 10,
    'max_photo_kb' => 1024,      // per photo; see 17 §17.3 limits table
    'far_from_store_m' => 100,   // flag when submitted farther than this (or store radius, whichever is larger)
    'review_valid_days' => 7,
];
```

Add to `AuthController::profile()` (Step 4):

```php
'visit_options' => config('visits'),
```

(`review_base_url` comes with the QR review in Step 16.)

---

## 8.5 API

| Method | Path | Purpose |
|---|---|---|
| GET | `/customers/sync?since=` | Stores (+ contacts) changed since last sync → phone keeps a local copy; nearby + search run **on the phone**, so they work offline |
| GET | `/customers/{id}` | Store details + contacts + last 3 visits |
| GET | `/products` | Active products with images, specs, brochure — **no price** (app caches) |
| POST | `/visits` | Submit report (multipart: `data` JSON + `photo_files[]`) |

### `GET /customers/sync` and `GET /customers/{id}`

`app/Http/Controllers/Api/CustomerController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Customer;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;

class CustomerController extends Controller
{
    /**
     * Offline store copy for the phone.
     * First call (no `since`): all active stores. Next calls: everything changed since `since`
     * (inactive ones included so the phone can remove them). Phone stores `server_time` as next `since`.
     */
    public function sync(Request $request)
    {
        $data = $request->validate(['since' => ['nullable', 'integer', 'min:0']]);
        $now = now();

        $query = Customer::with('contacts:id,customer_id,name,phone,email,designation')
            ->select(['id', 'name', 'phone', 'email', 'address', 'city', 'area', 'pincode',
                'store_type', 'lat', 'lng', 'is_active', 'updated_at']);

        empty($data['since'])
            ? $query->where('is_active', true)
            : $query->where('updated_at', '>=', Carbon::createFromTimestampMs($data['since'])->subMinute()); // 1 min overlap

        return [
            'server_time' => $now->getTimestampMs(),
            'customers' => $query->get(),
        ];
    }

    public function show(Customer $customer)
    {
        return ['customer' => $customer->load([
            'contacts:id,customer_id,name,phone,email,designation',
            'visits' => fn ($q) => $q->latest('started_at')->limit(3)
                ->select(['id', 'customer_id', 'employee_id', 'outcome', 'started_at', 'total_amount', 'paid_amount'])
                ->with('employee:id,name'),
        ])];
    }
}
```

`app/Models/CustomerContact.php` — contact edits must reach the phones too:

```php
protected $touches = ['customer']; // bumps customers.updated_at → included in next sync
```

Size: ~300 bytes per store → 1,000 stores ≈ 300 KB on first sync, then only changes.

> `ponytail:` first sync returns all stores in one response. Fine up to ~10k stores; add cursor pagination beyond that.
>
> Every logged-in employee's phone holds all store names, phones and contacts. Phone data is cleared on logout (only after everything is uploaded, 8.9a) and the API stops answering for deactivated employees.
```

### `GET /products`

`app/Http/Controllers/Api/ProductController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Product;
use Illuminate\Support\Facades\Storage;

class ProductController extends Controller
{
    public function index()
    {
        $url = fn (?string $path) => $path ? Storage::disk('public')->url($path) : null;

        return ['products' => Product::where('is_active', true)
            ->with('category:id,name')
            ->orderBy('sort_order')->orderBy('name')
            ->get()
            ->map(fn (Product $p) => [   // price intentionally NOT included
                'id' => $p->id,
                'name' => $p->name,
                'sku' => $p->sku,
                'category' => $p->category?->name,
                'short_description' => $p->short_description,
                'specs' => $p->specs,
                'images' => collect($p->images)->map($url)->values(),
                'brochure_url' => $url($p->brochure_path),
            ])];
    }
}
```

### `POST /visits`

Multipart request:
- `data` — JSON string (below)
- `photo_files[]` — image files, same order as `data.photos`

```json
{
  "uuid": "6f1c2a9e-1d2b-4c7a-9a51-0b1e2f3a4b5c",
  "customer_id": null,
  "customer": { "name": "Sharma Traders", "phone": "9811111111", "address": "12 Park Street", "city": "Kolkata", "store_type": "retail" },
  "store_remarks": "Busy corner shop, good footfall",
  "outcome": "order",
  "contact_id": null,
  "contact": { "name": "Ravi Sharma", "phone": "9822222222", "designation": "owner" },
  "items": [
    { "product_id": 4, "quantity": 10, "deal_amount": 10000, "paid_amount": 4000 },
    { "product_id": 7, "quantity": 2, "deal_amount": 2400, "paid_amount": 400 }
  ],
  "payment_mode": "online",
  "follow_up_on": null,
  "not_interested_reason": null,
  "notes": "Wants delivery on Monday",
  "rating": 4,
  "started_at": 1764835200000,
  "start": { "lat": 22.5726, "lng": 88.3639, "accuracy": 12, "location_at": 1764835190000 },
  "submitted_at": 1764837120000,
  "lat": 22.5727, "lng": 88.3640, "accuracy": 8, "is_mock": false,
  "location_at": 1764837100000,
  "clock_suspect": false,
  "store_photo": 0,
  "photos": [
    { "source": "camera", "taken_at": 1764836900000, "lat": 22.5727, "lng": 88.3640 },
    { "source": "gallery", "taken_at": null, "lat": null, "lng": null }
  ]
}
```

- `customer_id` **or** `customer` (new store). If a new store's phone already exists, the server uses the existing store (two employees adding the same store offline; `createOrFirst` on the unique phone also covers two uploads at the same moment).
- Inactive stores / products are **accepted** on upload: `is_active` only hides them from sync and pickers. A report made offline from a cached list must never get stuck in Needs fix.
- A store created on the phone has no server id until its first visit uploads. **Until then every visit to it sends the full `customer` object** (matched by phone), never a local id.
- `location_at` / `start.location_at` = time of the GPS fix actually used (indoors the app may only have an older fix). Admin flags fixes older than 10 min.
- `clock_suspect` = the app detected a phone clock change since its last server sync (8.9a). The server also sets it when `submitted_at` is in the future.
- `contact_id` **or** `contact`. `contact_id` must belong to `customer_id`; with a new store (`customer`) `contact_id` is rejected and `contact` is required. `contact` is upserted on the store by phone.
- Phones are normalized (digits only, last 10, Step 3 mutator) before matching stores and contacts.
- Upper bounds: `deal_amount` / `paid_amount` ≤ 9,999,999,999, `quantity` ≤ 99,999,999 (column sizes). `follow_up_on` = `Y-m-d`.
- Times are epoch ms (GPS time), like location upload.
- `store_photo` = index in `photos` of the storefront photo (Step 1, new stores only). Saved as the store's photo if it has none.
- `review_token` (optional, Step 16): 32 lowercase hex chars generated on the phone. Stored if sent; not required in Step 8.

Responses: `201 {id}` (new), `200 {id}` (same `uuid` already saved — retry, also when a twin request wins the race), `413` photo over `max_photo_kb` or body over `post_max_size` (app re-compresses and retries, never Needs fix), `422` validation errors. Limits: 17 §17.3 limits table.

`app/Http/Controllers/Api/VisitController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Customer;
use App\Models\Employee;
use App\Models\Product;
use App\Models\Visit;
use App\Tracking\DayAnalyzer;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Http\Request;
use Illuminate\Support\Arr;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

class VisitController extends Controller
{
    public function store(Request $request)
    {
        $payload = json_decode((string) $request->input('data'), true);
        abort_unless(is_array($payload), 422, 'Field "data" must be a JSON object.');

        $employee = $request->user();

        // Retry of an already saved report → same answer, nothing duplicated
        if ($existing = Visit::where('uuid', $payload['uuid'] ?? '')->where('employee_id', $employee->id)->first()) {
            return response()->json($this->result($existing));
        }

        $opt = config('visits');
        $files = $request->file('photo_files', []);

        // Too large → 413, not 422: the app re-compresses and retries (employee can't fix it).
        // Body over post_max_size never gets here: Laravel's ValidatePostSize middleware already answers 413.
        foreach ($files as $file) {
            if (in_array($file->getError(), [UPLOAD_ERR_INI_SIZE, UPLOAD_ERR_FORM_SIZE], true)
                || $file->getSize() > $opt['max_photo_kb'] * 1024) {
                return response()->json(['message' => 'Photo too large', 'max_photo_kb' => $opt['max_photo_kb']], 413);
            }
        }

        $validator = Validator::make($payload + ['photo_files' => $files], [
            'uuid' => ['required', 'uuid', 'unique:visits,uuid'],
            'review_token' => ['nullable', 'regex:/^[a-f0-9]{32}$/', 'unique:visits,review_token'], // Step 16

            'customer_id' => ['nullable', 'integer', 'required_without:customer', 'exists:customers,id'], // inactive allowed
            'customer' => ['nullable', 'array', 'required_without:customer_id'],
            'customer.name' => ['required_with:customer', 'string', 'max:255'],
            'customer.phone' => ['required_with:customer', 'digits_between:10,15'],
            'customer.email' => ['nullable', 'email', 'max:255'],
            'customer.address' => ['nullable', 'string', 'max:255'],
            'customer.city' => ['nullable', 'string', 'max:100'],
            'customer.area' => ['nullable', 'string', 'max:100'],
            'customer.pincode' => ['nullable', 'string', 'max:10'],
            'customer.store_type' => ['nullable', Rule::in(array_keys($opt['store_types']))],
            'customer.owner_name' => ['nullable', 'string', 'max:255'],
            'customer.gst_number' => ['nullable', 'string', 'size:15'],
            'store_remarks' => ['nullable', 'string', 'max:2000'],

            'outcome' => ['required', Rule::in(array_keys($opt['outcomes']))],
            'not_interested_reason' => ['required_if:outcome,not_interested', 'nullable', Rule::in(array_keys($opt['not_interested_reasons']))],
            'follow_up_on' => ['required_if:outcome,follow_up', 'nullable', 'date_format:Y-m-d'],

            'contact_id' => ['nullable', 'integer',
                Rule::prohibitedIf(empty($payload['customer_id'])),           // new store → send `contact`
                Rule::exists('customer_contacts', 'id')->where('customer_id', $payload['customer_id'] ?? 0)],
            'contact' => ['nullable', 'array'],
            'contact.name' => ['required_with:contact', 'string', 'max:255'],
            'contact.phone' => ['required_with:contact', 'digits_between:10,15'],
            'contact.email' => ['nullable', 'email', 'max:255'],
            'contact.designation' => ['nullable', Rule::in(array_keys($opt['designations']))],

            'items' => ['nullable', 'array', 'max:50'],
            'items.*.product_id' => ['required', 'integer', 'exists:products,id'], // inactive allowed
            'items.*.quantity' => ['nullable', 'numeric', 'min:0', 'max:99999999'],
            'items.*.deal_amount' => ['nullable', 'numeric', 'min:0', 'max:9999999999'],
            'items.*.paid_amount' => ['nullable', 'numeric', 'min:0', 'max:9999999999'],
            'payment_mode' => ['nullable', Rule::in(array_keys($opt['payment_modes']))],

            'notes' => ['nullable', 'string', 'max:2000'],
            'rating' => ['required_unless:outcome,closed', 'nullable', 'integer', 'between:1,5'],

            'started_at' => ['required', 'integer'],
            'start.lat' => ['nullable', 'numeric', 'between:-90,90'],
            'start.lng' => ['nullable', 'numeric', 'between:-180,180'],
            'start.accuracy' => ['nullable', 'numeric', 'min:0'],
            'submitted_at' => ['required', 'integer', 'gte:started_at'],
            'lat' => ['required', 'numeric', 'between:-90,90'],
            'lng' => ['required', 'numeric', 'between:-180,180'],
            'accuracy' => ['nullable', 'numeric', 'min:0'],
            'is_mock' => ['nullable', 'boolean'],
            'location_at' => ['nullable', 'integer'],
            'start.location_at' => ['nullable', 'integer'],
            'clock_suspect' => ['nullable', 'boolean'],

            'photos' => ['required', 'array', 'min:1', 'max:'.$opt['max_photos']],
            'photos.*.source' => ['required', 'in:camera,gallery'],
            'photos.*.taken_at' => ['nullable', 'integer'],
            'photos.*.lat' => ['nullable', 'numeric'],
            'photos.*.lng' => ['nullable', 'numeric'],
            'store_photo' => ['nullable', 'integer', 'min:0'],   // index in photos = storefront (new store)
            'photo_files' => ['required', 'array', 'max:'.$opt['max_photos']],
            'photo_files.*' => ['image', 'mimes:jpeg,png,webp', 'max:'.$opt['max_photo_kb']],
        ]);

        $validator->after(function ($v) use ($payload, $files) {
            $outcome = $payload['outcome'] ?? null;
            $items = $payload['items'] ?? [];

            if ($outcome === 'order') {
                if (! $items) {
                    $v->errors()->add('items', 'Add at least one product.');
                }
                foreach ($items as $i => $item) {
                    if (($item['deal_amount'] ?? 0) <= 0) {
                        $v->errors()->add("items.$i.deal_amount", 'Deal amount is required.');
                    }
                    if (($item['paid_amount'] ?? 0) > ($item['deal_amount'] ?? 0)) {
                        $v->errors()->add("items.$i.paid_amount", 'Paid amount cannot be more than the deal amount.');
                    }
                }
                if (collect($items)->sum('paid_amount') > 0 && empty($payload['payment_mode'])) {
                    $v->errors()->add('payment_mode', 'Select cash or online.');
                }
            }

            $hasContact = ! empty($payload['contact']) || (! empty($payload['contact_id']) && ! empty($payload['customer_id']));
            if (in_array($outcome, ['order', 'follow_up'], true) && ! $hasContact) {
                $v->errors()->add('contact', 'Contact person is required.');
            }

            if (! collect($payload['photos'] ?? [])->contains('source', 'camera')) {
                $v->errors()->add('photos', 'Take at least one photo with the camera.');
            }

            if (count($files) !== count($payload['photos'] ?? [])) {
                $v->errors()->add('photo_files', 'Photo files and photo details do not match.');
            }
        });

        $data = $validator->validate();

        try {
            $visit = DB::transaction(fn () => $this->create($data, $employee));
        } catch (UniqueConstraintViolationException $e) {
            // Twin request with the same uuid committed between our check and insert
            $existing = Visit::where('uuid', $data['uuid'])->where('employee_id', $employee->id)->first();
            throw_unless($existing, $e);

            return response()->json($this->result($existing));
        }

        // Event time = submit time; dedupe per visit (a late upload never merges with another visit's alert)
        $key = 'visit:'.$visit->id;
        if ($visit->is_mock) {
            $employee->raiseAlert('mock_location', 'Fake GPS during visit to '.$visit->customer->name,
                at: $visit->submitted_at, key: $key);
        }

        $limit = max($visit->customer->radius_m, $opt['far_from_store_m']);
        if ($visit->distance_from_store_m !== null && $visit->distance_from_store_m > $limit) {
            $employee->raiseAlert('visit_far_from_store',
                "Visit report for {$visit->customer->name} submitted {$visit->distance_from_store_m} m from the store",
                ['visit_id' => $visit->id], $visit->submitted_at, $key);
        }

        return response()->json($this->result($visit), 201);
    }

    private function create(array $data, $employee): Visit
    {
        $ms = fn (int $v) => Carbon::createFromTimestampMs($v)->utc();
        $outcome = $data['outcome'];
        $isMock = (bool) ($data['is_mock'] ?? false);

        // Store: existing, or new (reuse if the phone already exists)
        $customer = isset($data['customer_id'])
            ? Customer::findOrFail($data['customer_id'])
            : Customer::createOrFirst( // unique phone: concurrent uploads of the same new store → one row
                ['phone' => Employee::normalizePhone($data['customer']['phone'])],
                Arr::except($data['customer'], 'phone') + ['created_by_employee_id' => $employee->id],
            );

        // Location check against the store's saved location; first good fix becomes the store location
        $distance = null;
        if ($customer->lat !== null) {
            $distance = (int) round(DayAnalyzer::distance(
                ['lat' => (float) $customer->lat, 'lng' => (float) $customer->lng],
                ['lat' => (float) $data['lat'], 'lng' => (float) $data['lng']],
            ));
        } elseif (! $isMock && ($data['accuracy'] ?? PHP_INT_MAX) <= 50) {
            $customer->update(['lat' => $data['lat'], 'lng' => $data['lng']]);
        }

        // Contact: existing, or upsert by phone on this store
        $contactId = $data['contact_id'] ?? null;
        if (! empty($data['contact'])) {
            $contactId = $customer->contacts()->updateOrCreate(
                ['phone' => Employee::normalizePhone($data['contact']['phone'])],
                Arr::except($data['contact'], 'phone'),
            )->id;
        }

        // Deal lines (order: amounts; follow-up: products of interest only)
        $isOrder = $outcome === 'order';
        $rawItems = in_array($outcome, ['order', 'follow_up'], true) ? ($data['items'] ?? []) : [];
        $names = Product::whereIn('id', array_column($rawItems, 'product_id'))->pluck('name', 'id');
        $items = collect($rawItems)->map(fn ($i) => [
            'product_id' => $i['product_id'],
            'product_name' => $names[$i['product_id']],
            'quantity' => $i['quantity'] ?? null,
            'deal_amount' => $isOrder ? $i['deal_amount'] : null,
            'paid_amount' => $isOrder ? ($i['paid_amount'] ?? 0) : 0,
        ]);
        $paid = $items->sum('paid_amount');

        $visit = Visit::create([
            'uuid' => $data['uuid'],
            'review_token' => $data['review_token'] ?? null,
            'employee_id' => $employee->id,
            'customer_id' => $customer->id,
            'contact_id' => $contactId,
            'outcome' => $outcome,
            'not_interested_reason' => $outcome === 'not_interested' ? $data['not_interested_reason'] : null,
            'follow_up_on' => $outcome === 'follow_up' ? $data['follow_up_on'] : null,
            'store_remarks' => $data['store_remarks'] ?? null,
            'notes' => $data['notes'] ?? null,
            'rating' => $outcome === 'closed' ? null : $data['rating'],
            'payment_mode' => $paid > 0 ? $data['payment_mode'] : null,
            'total_amount' => $items->sum('deal_amount'),
            'paid_amount' => $paid,
            'started_at' => $ms($data['started_at']),
            'start_lat' => $data['start']['lat'] ?? null,
            'start_lng' => $data['start']['lng'] ?? null,
            'start_accuracy' => $data['start']['accuracy'] ?? null,
            'submitted_at' => $ms($data['submitted_at']),
            'lat' => $data['lat'],
            'lng' => $data['lng'],
            'accuracy' => $data['accuracy'] ?? null,
            'is_mock' => $isMock,
            'start_location_at' => isset($data['start']['location_at']) ? $ms($data['start']['location_at']) : null,
            'location_at' => isset($data['location_at']) ? $ms($data['location_at']) : null,
            'clock_suspect' => (bool) ($data['clock_suspect'] ?? false)
                || $data['submitted_at'] > now()->addMinutes(5)->getTimestampMs(),
            'distance_from_store_m' => $distance,
        ]);

        $visit->items()->createMany($items->all());

        foreach ($data['photos'] as $i => $meta) {
            $path = $data['photo_files'][$i]->store('visits/'.now()->format('Y/m'), 'public');

            if ($i === ($data['store_photo'] ?? null) && ! $customer->photo_path) {
                $customer->update(['photo_path' => $path]); // storefront photo, first one wins
            }

            $visit->photos()->create([
                'path' => $path,
                'source' => $meta['source'],
                'taken_at' => isset($meta['taken_at']) ? $ms($meta['taken_at']) : null,
                'lat' => $meta['lat'] ?? null,
                'lng' => $meta['lng'] ?? null,
            ]);
        }

        return $visit;
    }

    private function result(Visit $visit): array
    {
        return ['id' => $visit->id];
    }
}
```

> `ponytail:` photos are stored on the `public` disk under random 40-character file names (unguessable URLs). Move them to a private disk + signed admin route if proof photos must never be reachable by URL.
>
> `ponytail:` if the DB transaction fails after files are stored, those files are orphaned. Rare; add a cleanup command only if storage grows unexpectedly.

### Routes

`routes/api.php` — inside the `api.password-changed` group (Step 4):

```php
use App\Http\Controllers\Api\CustomerController;
use App\Http\Controllers\Api\ProductController;
use App\Http\Controllers\Api\VisitController;

Route::get('/customers/sync', [CustomerController::class, 'sync']);
Route::get('/customers/{customer}', [CustomerController::class, 'show'])->whereNumber('customer');
Route::get('/products', [ProductController::class, 'index']);
Route::post('/visits', [VisitController::class, 'store'])->middleware('throttle:30,1');
```

---

## 8.6 QR store review (public web form) — Deferred to Step 16 (decided 2026-12-05)

> **Not built in Step 8.** Design kept for Step 16. No Turnstile keys, routes, controller, view or `StoreReviewTest` in this step. `visits.review_token` (nullable) and `store_reviews` stay in the Step 3 schema.

### How it works

```
Submit (phone) ──► QR modal shows  https://example.com/r/3f9a1c7e…
                      │  (token generated on phone → works offline)
Store scans ─────────►│  GET /r/{token}   web form: ★★★★★ + comment + name (optional)
                      │  POST /r/{token}  Turnstile check → saved once per token
                      ▼
              store_reviews.review_token  ═══  visits.review_token  (linked whenever the visit syncs)
```

| Rule | Value |
|---|---|
| One review per visit | `store_reviews.review_token` unique |
| Validity | 7 days after `submitted_at`; after that → "This link has expired" (410) |
| Visit not synced yet | Form still works (generic company heading); review links up when the visit arrives |
| Spam protection | Cloudflare Turnstile + 10 requests/min per IP; orphan reviews (no visit after 14 days) pruned |
| Trust | Indicative only — the employee could scan their own QR. Admin sees IP / time / device of each review |

### Config

`.env`:

```dotenv
TURNSTILE_SITE_KEY=
TURNSTILE_SECRET_KEY=
```

`config/services.php`:

```php
'turnstile' => [
    'site_key' => env('TURNSTILE_SITE_KEY'),
    'secret' => env('TURNSTILE_SECRET_KEY'),
],
```

For local testing use Cloudflare's documented test keys (always-pass).

### Routes

`routes/web.php` — inside the web-domain group:

```php
use App\Http\Controllers\StoreReviewController;

Route::get('/r/{token}', [StoreReviewController::class, 'show'])
    ->where('token', '[a-f0-9]{32}')->name('review.show');
Route::post('/r/{token}', [StoreReviewController::class, 'store'])
    ->where('token', '[a-f0-9]{32}')->middleware('throttle:10,1')->name('review.store');
```

### Controller

`app/Http/Controllers/StoreReviewController.php`:

```php
<?php

namespace App\Http\Controllers;

use App\Models\StoreReview;
use App\Models\Visit;
use Illuminate\Http\Request;
use Illuminate\Support\Arr;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Str;

class StoreReviewController extends Controller
{
    public function show(string $token)
    {
        $visit = $this->visit($token);

        return view('review', [
            'token' => $token,
            'visit' => $visit,
            'done' => StoreReview::where('review_token', $token)->exists(),
        ]);
    }

    public function store(Request $request, string $token)
    {
        $this->visit($token);

        $data = $request->validate([
            'rating' => ['required', 'integer', 'between:1,5'],
            'comment' => ['nullable', 'string', 'max:1000'],
            'reviewer_name' => ['nullable', 'string', 'max:100'],
            'cf-turnstile-response' => ['required', 'string'],
        ], ['cf-turnstile-response.required' => 'Please complete the verification.']);

        $verified = Http::asForm()->timeout(10)
            ->post('https://challenges.cloudflare.com/turnstile/v0/siteverify', [
                'secret' => config('services.turnstile.secret'),
                'response' => $data['cf-turnstile-response'],
                'remoteip' => $request->ip(),
            ])->json('success');

        if (! $verified) {
            return back()->withErrors(['rating' => 'Verification failed. Please try again.'])->withInput();
        }

        StoreReview::firstOrCreate(
            ['review_token' => $token],
            Arr::except($data, 'cf-turnstile-response') + [
                'ip' => $request->ip(),
                'user_agent' => Str::limit((string) $request->userAgent(), 250, ''),
            ],
        );

        return redirect()->route('review.show', $token);
    }

    /** Visit for the token (null if not synced yet); 410 when expired. */
    private function visit(string $token): ?Visit
    {
        $visit = Visit::with(['customer:id,name', 'employee:id,name'])->firstWhere('review_token', $token);

        abort_if($visit && $visit->submitted_at->lt(now()->subDays(config('visits.review_valid_days'))), 410,
            'This review link has expired.');

        return $visit;
    }
}
```

### Orphan cleanup

`app/Models/StoreReview.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\MassPrunable;
use Illuminate\Database\Eloquent\Model;

class StoreReview extends Model
{
    use MassPrunable;

    public function visit()
    {
        return $this->belongsTo(Visit::class, 'review_token', 'review_token');
    }

    /** Reviews whose visit never arrived (random tokens, spam) */
    public function prunable()
    {
        return static::where('created_at', '<', now()->subDays(14))
            ->whereNotIn('review_token', Visit::select('review_token'));
    }
}
```

Already covered by the daily `model:prune` schedule (Step 3).

### View

`resources/views/review.blade.php` (standalone, mobile-first, no build step):

```blade
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="robots" content="noindex">
    <title>Rate your visit · {{ config('app.name') }}</title>
    <script src="https://challenges.cloudflare.com/turnstile/v0/api.js" async defer></script>
    <style>
        :root { --primary:#7C3AED; --text:#111827; --muted:#4B5563; --line:#E5E7EB; --star:#D99A32; --bg:#F7F8FA; }
        * { box-sizing: border-box; }
        body { margin:0; font:16px/1.5 system-ui, sans-serif; color:var(--text); background:var(--bg); }
        main { max-width:420px; margin:0 auto; padding:32px 16px; }
        .card { background:#fff; border:1px solid var(--line); border-radius:16px; padding:24px 16px; }
        h1 { font-size:22px; margin:0 0 4px; } p { color:var(--muted); margin:0 0 20px; }
        .stars { display:flex; flex-direction:row-reverse; justify-content:center; gap:4px; border:0; padding:0; margin:0 0 20px; }
        .stars input { position:absolute; opacity:0; }
        .stars label { font-size:44px; line-height:1; color:#D1D5DB; cursor:pointer; padding:2px; }
        .stars input:checked ~ label, .stars label:hover, .stars label:hover ~ label { color:var(--star); }
        .stars input:focus-visible + label { outline:2px solid var(--primary); border-radius:8px; }
        label.field { display:block; font-size:14px; font-weight:600; margin:0 0 6px; }
        textarea, input[type=text] { width:100%; font:inherit; padding:12px; border:1px solid #8A94A3; border-radius:12px; margin-bottom:16px; }
        button { width:100%; height:48px; border:0; border-radius:999px; background:var(--primary); color:#fff; font:600 16px system-ui; }
        .error { color:#DC2626; font-size:14px; margin:-8px 0 16px; }
        .sr { position:absolute; width:1px; height:1px; overflow:hidden; clip:rect(0 0 0 0); }
    </style>
</head>
<body>
<main>
    <div class="card">
    @if ($done)
        <h1>Thank you!</h1>
        <p>Your feedback has been recorded.</p>
    @else
        <h1>How was your visit?</h1>
        <p>
            @if ($visit)
                {{ $visit->employee->name }} from {{ config('app.name') }} visited {{ $visit->customer->name }}
                on {{ $visit->started_at->tz(config('app.display_timezone'))->format('j M Y') }}.
            @else
                Rate your visit from {{ config('app.name') }}.
            @endif
        </p>

        <form method="post" action="{{ route('review.store', $token) }}">
            @csrf
            <fieldset class="stars">
                <legend class="sr">Rating</legend>
                @for ($i = 5; $i >= 1; $i--)
                    <input type="radio" id="star{{ $i }}" name="rating" value="{{ $i }}" @checked(old('rating') == $i) required>
                    <label for="star{{ $i }}" aria-label="{{ $i }} {{ Str::plural('star', $i) }}">★</label>
                @endfor
            </fieldset>
            @error('rating') <div class="error">{{ $message }}</div> @enderror

            <label class="field" for="comment">Comment (optional)</label>
            <textarea id="comment" name="comment" rows="4" maxlength="1000">{{ old('comment') }}</textarea>

            <label class="field" for="reviewer_name">Your name (optional)</label>
            <input type="text" id="reviewer_name" name="reviewer_name" maxlength="100" value="{{ old('reviewer_name') }}">

            <div class="cf-turnstile" data-sitekey="{{ config('services.turnstile.site_key') }}"></div>
            @error('cf-turnstile-response') <div class="error">{{ $message }}</div> @enderror

            <button type="submit">Submit review</button>
        </form>
    @endif
    </div>
</main>
</body>
</html>
```

Colours and radii follow the design tokens (design/07-rules-tokens).

---

## 8.7 Admin (Filament)

| Page | Content |
|---|---|
| **Customers** (resource) | Table: name, phone, city, type, last visit, visits count. View: details, map pin, **Contacts** relation manager, **Visits** relation manager. Admin can fix location (set lat/lng) and merge-by-hand later if duplicates appear |
| **Visits** (resource, view-only) | Table: date, employee, store, outcome badge, total / paid / pending, rating ★, store review ★, flags (fake GPS, far from store, GPS fix > 10 min old, clock changed, **uploaded late** = `created_at − submitted_at` > 1 h). Filters: date range, employee, outcome, flagged — name them `dates`, `employee`, `outcome`, `flagged` (15 §15.7 export reads the first three). View: steps 1–3 data, deal lines, photo gallery (camera/gallery label, time, GPS), mini map with store pin + start/submit points, store review |

Permissions: existing `customer` / `visit` resources in the Step 7 role matrix.

---

## 8.8 Hosting limits

Multipart uploads: max 10 photos, max 1024 KB each (phone compresses to ~300 KB). PHP `upload_max_filesize`, `post_max_size`, `max_file_uploads`, `memory_limit`: values in **17 §17.3 limits table** (single source). Over the limit → `413` (app re-compresses and retries).

`php artisan storage:link` (once per server) so `public` disk URLs work.

---

## 8.9 Android contract (implemented in the Android steps)

| Concern | Rule |
|---|---|
| Wizard | 3 steps + review screen; back keeps entered data |
| Draft | Auto-saved to Room after every field change; "Resume visit to Sharma Traders?" on reopen |
| Visit start | Time + GPS recorded when the form opens |
| Nearby stores / search | From the **local store copy** (Room), filtered by distance / name / phone on the phone — same result online and offline |
| Products | `GET /products` cached with thumbnails; refreshed on app start and pull-to-refresh |
| Photos | System camera (`TakePicture`, Step 10); app stamps **date, time, GPS, store name** onto camera photos; compress to max 1600 px, JPEG 80 %, ≤ 1024 KB each; gallery picks labelled `gallery` |
| Submit | Generates `uuid`; saves report to Room; WorkManager uploads when online |
| Upload results | `201/200` → mark synced · `422` → **keep**, mark "Needs fix", notify employee (a report is never silently dropped) · `413` → re-compress photos smaller, retry · `426` → update screen · `403 password_change_required` → change-password screen · `401` → logout flow · other → retry with backoff |
| QR modal | Deferred to Step 16 (§8.6) |
| Timeline | Visit shows as "Visit · Sharma Traders" once synced and summarized (late uploads included, Step 6) |

---

## 8.9a Offline behaviour (rules for the Android implementation)

| # | Situation | Rule |
|---|---|---|
| 1 | Find / pick a store | Local store copy (`/customers/sync`): full sync at login, delta every app open + every 30 min online + pull-to-refresh |
| 2 | New store offline | Saved locally; duplicate check against the local copy by phone; sent as full `customer` object until the server returns its id (first visit upload response → app re-syncs) |
| 3 | Same new store visited again before sync | Second visit also sends the full `customer` object → server matches by phone → one store |
| 4 | Address prefill offline | Android `Geocoder` needs internet → field left empty/typed; server fills empty addresses from the store GPS (`tracker:geocode`, Step 6) |
| 5 | Product images / brochures | Product list + thumbnails cached on refresh; brochure PDFs downloaded on Wi-Fi or on first open, then cached; offline without cache → "Brochure not available offline" |
| 6 | Weak GPS indoors | Use best fix within 20 s; else last known fix, sending its real time in `location_at` / `start.location_at` (never pretend an old fix is new) |
| 7 | Phone clock | App keeps `serverOffset = server_time − deviceTime` and `elapsedRealtime` from the last successful API call. Report times = last server time + elapsed time since then. If device clock jumps vs elapsed time (> 2 min drift) or the phone rebooted without a sync since → use GPS fix time and set `clock_suspect = true` |
| 8 | Queue | Report + photos saved in app-private storage and Room (`pending`), uploaded by WorkManager with a network constraint; oldest first |
| 9 | Retry | Same `uuid` → server answers with the existing visit (`200`), never a duplicate |
| 10 | `422` | Keep report, mark **Needs fix**, notify employee — never delete. Editable fields: 8.2 "Editing after submit" |
| 11 | `401` (token revoked) | Keep pending data; upload after the **same employee** logs in again |
| 12 | Other employee logs in on the phone | Pending items carry `employee_id`; only uploaded while that employee is logged in; shown as "waiting for previous user" |
| 13 | Logout with pending data | **Blocked**: "2 visits and 340 location points not uploaded yet. Connect to the internet first." |
| 14 | Visibility for employee | Persistent banner when anything is pending: "2 visits, 340 points waiting · last sync 14:20"; each report shows Waiting / Uploaded / Needs fix |
| 15 | QR review offline | Deferred to Step 16 (§8.6) |
| 16 | Long offline | Location points older than `max_backlog_days` (7) are dropped by the server; visits have no age limit |
| 17 | Admin side | Visit shows "Uploaded late" badge; stops renamed on the next summary run after upload (Step 6). Alert "No sync for 24 h on a duty day" → Alerts step |

---

## 8.10 Tests

### `tests/Feature/VisitApiTest.php`

```php
<?php

namespace Tests\Feature;

use App\Models\Alert;
use App\Models\Customer;
use App\Models\Employee;
use App\Models\Product;
use App\Models\ProductCategory;
use App\Models\Visit;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;
use Laravel\Sanctum\Sanctum;
use Tests\TestCase;

class VisitApiTest extends TestCase
{
    use RefreshDatabase;

    private Product $product;

    protected function setUp(): void
    {
        parent::setUp();
        Storage::fake('public');
        Sanctum::actingAs(Employee::create(['name' => 'A', 'phone' => '9000000001', 'password' => 'x']));
        $category = ProductCategory::create(['name' => 'General', 'slug' => 'general']);
        $this->product = Product::create(['product_category_id' => $category->id, 'name' => 'Widget']);
    }

    private function payload(array $override = []): array
    {
        return array_replace_recursive([
            'uuid' => (string) Str::uuid(),
            'customer' => ['name' => 'Sharma Traders', 'phone' => '9811111111', 'address' => 'Park Street'],
            'store_remarks' => 'Busy corner shop',
            'outcome' => 'order',
            'contact' => ['name' => 'Ravi Sharma', 'phone' => '9822222222', 'designation' => 'owner'],
            'items' => [
                ['product_id' => $this->product->id, 'quantity' => 10, 'deal_amount' => 10000, 'paid_amount' => 4000],
                ['product_id' => $this->product->id, 'quantity' => 2, 'deal_amount' => 2400, 'paid_amount' => 400],
            ],
            'payment_mode' => 'online',
            'rating' => 4,
            'started_at' => now()->subMinutes(30)->getTimestampMs(),
            'start' => ['lat' => 22.5726, 'lng' => 88.3639, 'accuracy' => 10],
            'submitted_at' => now()->getTimestampMs(),
            'lat' => 22.5726, 'lng' => 88.3639, 'accuracy' => 8, 'is_mock' => false,
            'location_at' => now()->subMinute()->getTimestampMs(),
            'photos' => [['source' => 'camera', 'taken_at' => now()->getTimestampMs(), 'lat' => 22.5726, 'lng' => 88.3639]],
        ], $override);
    }

    private function send(array $payload, int $files = 1, int $kb = 0)
    {
        return $this->post('http://'.config('app.api_domain').'/visits', [
            'data' => json_encode($payload),
            'photo_files' => array_map(fn ($i) => UploadedFile::fake()->image("p$i.jpg")->size($kb ?: 100), range(1, $files)),
        ], ['Accept' => 'application/json']);
    }

    private function existingStore(array $override = []): array
    {
        $store = Customer::create(['name' => 'City Mart', 'phone' => '9833333333']);
        $payload = $this->payload(['customer_id' => $store->id] + $override);
        unset($payload['customer']);

        return [$store, $payload];
    }

    public function test_order_visit_creates_store_contact_deal_and_photo(): void
    {
        $payload = $this->payload();

        $this->send($payload)->assertCreated()->assertJsonStructure(['id']);

        $visit = Visit::sole();
        $this->assertSame('Sharma Traders', $visit->customer->name);
        $this->assertSame(1, $visit->customer->contacts()->count());
        $this->assertEquals(12400, (float) $visit->total_amount);
        $this->assertEquals(4400, (float) $visit->paid_amount);
        $this->assertCount(2, $visit->items);
        Storage::disk('public')->assertExists($visit->photos()->sole()->path);
        $this->assertNotNull($visit->customer->lat); // first visit sets the store location
    }

    public function test_retry_with_same_uuid_does_not_duplicate(): void
    {
        $payload = $this->payload();

        $id = $this->send($payload)->assertCreated()->json('id');
        $this->send($payload)->assertOk()->assertJsonPath('id', $id);

        $this->assertSame(1, Visit::count());
    }

    public function test_requires_a_camera_photo(): void
    {
        $this->send($this->payload(['photos' => [['source' => 'gallery']]]))
            ->assertUnprocessable()->assertJsonValidationErrors('photos');
    }

    public function test_paid_cannot_exceed_deal(): void
    {
        $this->send($this->payload(['items' => [['paid_amount' => 20000]]]))
            ->assertUnprocessable()->assertJsonValidationErrors('items.0.paid_amount');
    }

    public function test_visit_far_from_saved_store_is_flagged(): void
    {
        $store = Customer::create(['name' => 'City Mart', 'phone' => '9833333333', 'lat' => 22.60, 'lng' => 88.3639]);
        $payload = $this->payload(['customer_id' => $store->id]);
        unset($payload['customer']);

        $this->send($payload)->assertCreated();

        $this->assertGreaterThan(2500, Visit::sole()->distance_from_store_m);
        $this->assertTrue(Alert::where('type', 'visit_far_from_store')->exists());
    }

    public function test_outcome_rules(): void
    {
        $this->send($this->payload(['outcome' => 'not_interested']))
            ->assertUnprocessable()->assertJsonValidationErrors('not_interested_reason');

        $closed = $this->payload(['outcome' => 'closed']);
        unset($closed['contact'], $closed['items'], $closed['rating'], $closed['payment_mode']);
        $this->send($closed)->assertCreated();
    }

    public function test_future_time_marks_clock_suspect(): void
    {
        $this->send($this->payload([
            'started_at' => now()->addHour()->getTimestampMs(),
            'submitted_at' => now()->addHours(2)->getTimestampMs(),
        ]))->assertCreated();

        $this->assertTrue(Visit::sole()->clock_suspect);
    }

    public function test_inactive_store_and_product_still_accepted(): void
    {
        [$store, $payload] = $this->existingStore();
        $store->update(['is_active' => false]);
        $this->product->update(['is_active' => false]);

        $this->send($payload)->assertCreated();
    }

    public function test_contact_id_must_belong_to_the_store(): void
    {
        $other = Customer::create(['name' => 'Other', 'phone' => '9866666666']);
        $foreign = $other->contacts()->create(['name' => 'X', 'phone' => '9877777777']);

        [, $payload] = $this->existingStore(['contact_id' => $foreign->id]);
        unset($payload['contact']);
        $this->send($payload)->assertUnprocessable()->assertJsonValidationErrors('contact_id');

        // New store: contact_id rejected, contact required
        $new = $this->payload(['contact_id' => $foreign->id]);
        unset($new['contact']);
        $this->send($new)->assertUnprocessable()->assertJsonValidationErrors(['contact_id', 'contact']);
    }

    public function test_amount_bounds_and_follow_up_date_format(): void
    {
        $this->send($this->payload(['items' => [['deal_amount' => 1e11, 'paid_amount' => 0]]]))
            ->assertUnprocessable()->assertJsonValidationErrors('items.0.deal_amount');
        $this->send($this->payload(['items' => [['quantity' => 1e9]]]))
            ->assertUnprocessable()->assertJsonValidationErrors('items.0.quantity');
        $this->send($this->payload(['outcome' => 'follow_up', 'follow_up_on' => '05/12/2026']))
            ->assertUnprocessable()->assertJsonValidationErrors('follow_up_on');
    }

    public function test_oversized_photo_returns_413_not_422(): void
    {
        $this->send($this->payload(), kb: 1025)->assertStatus(413);
        $this->assertSame(0, Visit::count());
    }

    public function test_new_store_phone_matches_existing_store_after_normalizing(): void
    {
        Customer::create(['name' => 'Sharma Traders', 'phone' => '9811111111']);

        $this->send($this->payload(['customer' => ['phone' => '919811111111']]))->assertCreated(); // +91 prefix

        $this->assertSame(1, Customer::count());
    }

    public function test_visit_alerts_dedupe_per_visit_not_per_hour(): void
    {
        [, $payload] = $this->existingStore(['is_mock' => true]);
        $this->send($payload)->assertCreated();
        $this->send($payload)->assertOk();                                       // retry: no new alert
        $this->send(['uuid' => (string) Str::uuid()] + $payload)->assertCreated(); // 2nd visit, same hour

        $this->assertEquals(
            Visit::orderBy('id')->pluck('id')->map(fn ($id) => "visit:$id")->all(),
            Alert::where('type', 'mock_location')->orderBy('id')->get()->pluck('data.key')->all(),
        );
    }

    // uuid race (UniqueConstraintViolationException → 200 existing) needs two DB connections; checked manually, not in SQLite tests.

    public function test_store_sync_returns_changes_since_last_sync(): void
    {
        $api = 'http://'.config('app.api_domain');
        $store = Customer::create(['name' => 'City Mart', 'phone' => '9833333333']);

        $first = $this->getJson("$api/customers/sync")->assertOk();
        $this->assertCount(1, $first->json('customers'));

        $this->travel(5)->minutes();
        $store->contacts()->create(['name' => 'Asha', 'phone' => '9844444444']); // touches the store
        Customer::create(['name' => 'Old Shop', 'phone' => '9855555555', 'is_active' => false])
            ->forceFill(['updated_at' => now()->subDay()])->saveQuietly();

        $this->travel(5)->minutes();
        $changes = $this->getJson("$api/customers/sync?since=".now()->subMinutes(7)->getTimestampMs())->assertOk();

        $this->assertSame(['City Mart'], collect($changes->json('customers'))->pluck('name')->all());
        $this->assertSame('Asha', $changes->json('customers.0.contacts.0.name'));
    }
}
```

### `tests/Feature/StoreReviewTest.php` — Deferred to Step 16 (not part of Step 8)

```php
<?php

namespace Tests\Feature;

use App\Models\StoreReview;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

class StoreReviewTest extends TestCase
{
    use RefreshDatabase;

    private function url(string $token): string
    {
        return 'http://'.config('app.web_domain').'/r/'.$token;
    }

    public function test_review_saved_once_even_before_visit_syncs(): void
    {
        Http::fake(['challenges.cloudflare.com/*' => Http::response(['success' => true])]);
        $token = bin2hex(random_bytes(16));

        $this->get($this->url($token))->assertOk()->assertSee('How was your visit?');

        $form = ['rating' => 5, 'comment' => 'Very helpful', 'cf-turnstile-response' => 'ok'];
        $this->post($this->url($token), $form)->assertRedirect();
        $this->post($this->url($token), ['rating' => 1] + $form)->assertRedirect();

        $this->assertEquals(5, StoreReview::sole()->rating);
        $this->get($this->url($token))->assertSee('Thank you!');
    }

    public function test_failed_verification_is_rejected(): void
    {
        Http::fake(['challenges.cloudflare.com/*' => Http::response(['success' => false])]);

        $this->post($this->url(bin2hex(random_bytes(16))), ['rating' => 4, 'cf-turnstile-response' => 'bad'])
            ->assertSessionHasErrors('rating');

        $this->assertSame(0, StoreReview::count());
    }
}
```

```bash
php artisan test --filter=VisitApiTest
```

---

## 8.11 Done when

- [ ] `config/visits.php`; `visit_options` in login / `/me`
- [ ] Customer sync, customer show, products, visits endpoints + routes
- [ ] Offline rules (8.9a) agreed with the Android implementation
- [ ] Oversized photo → `413`; inactive store/product accepted; `contact_id` scoped to the store
- [ ] Step 6 recompute names stops from visits ("Visit · Sharma Traders")
- [ ] Customers + Visits admin pages
- [ ] PHP upload limits per 17 §17.3 limits table, `storage:link` done
- [ ] Tests pass
