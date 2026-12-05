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
- **JSON columns edited with Filament Repeater / Builder** (website only): hero stats, selling points, colours, highlights, gallery (with kind: gallery / lifestyle / detail), riding modes, grouped specs, battery options, story sections (Builder blocks: feature cards, BMS categories, care pillars, story cards), calculator defaults, CTAs, related product ids.

### Impact on earlier steps (update when this step is planned)

| Step | Change |
|---|---|
| 3 — `products` table | New columns + JSON fields above. `specs` changes from flat `{label: value}` to grouped |
| 8 — `GET /products` | Keep the app contract the same: send `specs` flattened (`"Battery · Voltage": "60 V"`) and `images` from colours + gallery. Still no price |
| 10 — app product picker | No change if the API contract stays the same |
| 15 — reports | None (sales use the `product_name` snapshot) |

---

## 16.3 Still to decide

- Website pages and design (HTML design to be provided)
- Enquiry form fields, spam protection, assignment flow to field employees
- Whether battery-option prices are shown on the website (the app never shows prices)
- Product import (CSV) — likely not needed with this many rich fields; products entered in the admin form
