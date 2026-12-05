# Step 16 — Public Website + Enquiries (ON HOLD)

> **Status: on hold — to be planned later.** Only the product data decided so far is recorded here. Website pages, enquiry form, enquiry assignment and the public design are not planned yet.

Reference for the product page style (structure only, use our own content and images): a long, story-driven product page (cinematic hero, colour switcher, numbered highlights, riding modes, grouped specs, battery options, savings calculator, related products), e.g. goeen.in "Chalo 1000 V2".

---

## 16.1 Product details to store (decided 2026-12-05)

| Group | Fields |
|---|---|
| **A. Basic** | Name, tagline / subtitle, long description, "New" badge (yes/no + text), vehicle type (e.g. "High-speed electric scooter"), SKU / model code |
| **B. Hero stats** | Rated power, peak power, claimed range, top speed, 3–6 key selling points |
| **C. Colours** (repeater) | Colour name, hex swatch, main image, optional extra angles |
| **D. Feature highlights** (repeater, usually 6) | Number (01, 02…), title, short description, optional icon / image |
| **E. Media** | Hero image / hero video, feature video (optional), gallery images (caption + alt), lifestyle images, detail / close-up images |
| **F. Riding modes** (repeater) | Mode name (ECO / SPORT / HYPER), max speed, description |
| **G. Specs** (grouped) | Groups: Performance, Battery & Charging, Chassis & Brakes, Dimensions, Lighting & Technology. Each: label → value |
| **H. Battery options** (repeater) | Chemistry (Graphene / Lithium), capacity range, warranty, starting price, number of packs, short description |
| **I. Interactive** | Savings calculator defaults (daily km, petrol price, mileage, electricity tariff, energy use), test-ride CTA text + link, contact form settings |
| **J. Story sections** | Section headlines, feature cards (title + description + image), BMS protection categories (title + list), care / after-sales pillars, lifestyle story cards |
| **K. SEO** | Meta title, meta description, Open Graph image. Schema.org Product data is generated from the fields above (price, brand, availability), not typed in |
| **L. Theme** | Accent colour per product. Background style and animation level: decide in the website design, not per product (open) |
| **Related products** | Pick other products to show at the bottom |

---

## 16.2 Storage idea (to confirm when this step is planned)

Not final. Recorded so the schema change isn't forgotten.

- **Columns** (filtered, searched, or used by the app): name, slug, sku, category, vehicle type, tagline, short description, description, new badge, starting price + show price, featured, active, sort order, brochure, hero image / video, accent colour, meta title / description, OG image.
- **Removed from the v1 schema (2026-12-05) — add in the Step 16 migration** (v1 `products` keeps only: category, name, sku, short_description, specs, images, brochure_path, is_active, sort_order, timestamps):
  - Also restore the `enquiry` permissions in 07 §7.8 RoleSeeder (Super Admin all; Manager view+update; Sales Coordinator all; HR view) and the "Enquiries" row of the 07 permission matrix — removed from v1 on 2026-12-05.
  ```php
  Schema::table('products', function (Blueprint $t) {
      $t->string('slug')->unique()->after('name');      // backfill from name before adding unique
      $t->longText('description')->nullable();
      $t->decimal('price', 12, 2)->nullable();
      $t->boolean('show_price')->default(false);        // false = "Price on request"
      $t->boolean('is_featured')->default(false);
      $t->string('meta_title')->nullable();
      $t->string('meta_description', 300)->nullable();
  });

  Schema::create('enquiries', function (Blueprint $t) {
      $t->id();
      $t->string('name');
      $t->string('phone', 15);
      $t->string('email')->nullable();
      $t->string('company')->nullable();
      $t->string('city')->nullable();
      $t->text('message')->nullable();
      $t->foreignId('product_id')->nullable()->constrained()->nullOnDelete();
      $t->string('source', 20)->default('website');  // website | whatsapp | phone | manual
      $t->string('status', 20)->default('new');      // new | contacted | assigned | visited | converted | lost
      $t->foreignId('assigned_employee_id')->nullable()->constrained('employees')->nullOnDelete();
      $t->dateTime('assigned_at')->nullable();
      $t->string('ip', 45)->nullable();
      $t->timestamps();
      $t->index('status');
  });

  Schema::table('visits', function (Blueprint $t) {
      $t->foreignId('enquiry_id')->nullable()->after('contact_id')->constrained()->nullOnDelete();
  });
  ```
  Models: `Enquiry` (`assigned_at: datetime`; `product()`, `employee()` (`assigned_employee_id`), `visits()`), `Product::enquiries()`, `Employee::enquiries()` (`assigned_employee_id`), `Visit::enquiry()`. Casts: `price: decimal:2`, `show_price/is_featured: boolean`. API: `POST /visits` accepts `enquiry_id` (`nullable|integer|exists:enquiries,id`).
- **JSON columns edited with Filament Repeater / Builder** (website only): hero stats, selling points, colours, highlights, gallery (with kind: gallery / lifestyle / detail), riding modes, grouped specs, battery options, story sections (Builder blocks: feature cards, BMS categories, care pillars, story cards), calculator defaults, CTAs, related product ids.

### Impact on earlier steps (update when this step is planned)

| Step | Change |
|---|---|
| 3 — `products` table | Removed v1 columns above + `enquiries` + `visits.enquiry_id`, then new columns + JSON fields above. `specs` changes from flat `{label: value}` to grouped |
| 8 — `GET /products` | Keep the app contract the same: send `specs` flattened (`"Battery · Voltage": "60 V"`) and `images` from colours + gallery. Still no price |
| 10 — app product picker | No change if the API contract stays the same |
| 15 — reports | None (sales use the `product_name` snapshot) |

---

## 16.3 Still to decide

- Website pages and design (HTML design to be provided)
- Enquiry form fields, spam protection, assignment flow to field employees
- Whether battery-option prices are shown on the website (the app never shows prices)
- Product import (CSV) — likely not needed with this many rich fields; products entered in the admin form
