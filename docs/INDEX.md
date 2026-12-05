# Docs index

Find the step here first, then `grep -n '^## ' <file>` and read only that section.
No line numbers on purpose (they go stale). Keep this file updated when a doc gains a new topic.

## Steps (`docs/implementation/`)

| Step | File | Size | Covers | Key code |
|---|---|---|---|---|
| 01 | 01-requirements.md | 4K | Dev software, test devices, accounts/keys (no Android Maps key, no FCM, no Turnstile in v1), hosting checklist | — |
| 02 | 02-laravel-setup.md | 7K | Laravel project, MySQL, subdomain routing, Sanctum, Filament install, local domains | `routes/*`, `bootstrap/app.php` |
| 03 | 03-database.md | 25K | ALL core tables + models + seed | tables: employees, locations, stops, daily_summaries, attendances, customers, customer_contacts, products, product_categories, visits, visit_items, visit_photos, store_reviews, alerts (enquiries + website product columns → Step 16) |
| 04 | 04-api-auth.md | 18K | App login, tokens, server tracking settings, JSON errors, rate limit, token revoke, app-version (426) / password / consent middleware, privacy notice | `POST /login`, `GET /me`, `POST /consent`, `/privacy`, AuthController |
| 05 | 05-location-upload.md | 15K | Batch GPS upload contract + server rules, alert helper | `POST /locations/batch`, LocationController |
| 06 | 06-distance-stops-summary.md | 29K | Distance/stop algorithm, daily summary cron, geocoding, tuning | DayAnalyzer, SummarizeTracking, GeocodeStops |
| 07 | 07-roles-and-staff.md | 31K | Staff vs employees, spatie roles + Shield, first admin, forced password change, staff/employee admin pages | `PUT /password`, CreateAdmin, RoleSeeder, ForcePasswordChange; alters users, employees |
| 08 | 08-visit-reports.md | 54K | Visit report rules, option lists, visit/customer/product API, offline rules. QR store review deferred to 16 | `POST /visits`, `GET /customers/sync`, `GET /customers/{id}`, `GET /products` |
| 09 | 09-android-setup-tracking.md | 78K | Android project, manifest, DI container, Retrofit, DataStore session, trusted time, Room queue, point filter, activity recognition, foreground service, upload worker, boot, permissions, screens | TrackingService, PointFilter, UploadWorker, TimeKeeper, BootReceiver |
| 10 | 10-android-visit-reports.md | 69K | App visit flow: catalog cache, draft, location/time capture, photos, screens, upload | VisitDraft, Catalog, StoreDao, ProductDao |
| 11 | 11-attendance.md | 110K | Check-in/out (server + app), selfie, day summary, holidays (leave = per-employee holiday), midnight auto check-out, admin pages, duty window | `POST /attendance`, AttendanceController, HolidayResource (list, no month grid), WorkCalendar; table holidays; alters attendances |
| 12 | 12-alerts.md | 48K | Alert catalogue, raise/resolve/notify, heartbeat + last contact, time-based checks, admin, app side | `POST /heartbeat`, AlertNotifier, CheckAlerts; alters alerts, employees |
| 13 | 13-admin-pwa.md | 11K | Admin PWA: icons, manifest, service worker, offline page | — |
| 14 | 14-admin-live-map.md | 68K | Live map page (server + browser JS), live status, Google Maps key optional, daily summary admin page | LiveMap, LiveStatus, DailySummaryResource |
| 15 | 15-reports-export.md | 42K | Excel exports + PDF via print CSS (no Dompdf): distance & time, attendance sheet, sales by employee/product | Export, AttendanceSheet, ProductSales |
| 16 | 16-website-enquiries.md | 4K | ON HOLD. Product page fields, storage idea, open questions; QR store review (from 08) + Turnstile | — |
| 17 | 17-deployment.md | 58K | Skeleton deploy after 04, credentials, server reqs + upload limits table (§17.3), go-live gates, first deploy, sideloaded APK release + forced update, GitHub Actions deploy/rollback, rclone backups, monitoring, security | — |

## Build order notes

- Order: 01 → 02 → 03 → 04 → (17.2–17.6 skeleton deploy) → 05 → 06 → 07 → 08 → 09 → 11 → 12 → 10 → 13 → 14 → 15 → 17 rest. 16 on hold.
- Why 11 and 12 before 10: attendance (duty window, breaks) controls tracking, and 11 §11.12 / 12 §12.10 change the step 9 app code. Building them before visits (10) avoids rework.
- After the skeleton deploy, deploy after every finished step.
- Upload/PHP limits live only in 17 §17.3 limits table.

## Steps that change earlier steps' code

When building these, the earlier code must be edited too:
- 07 → alters `users`, `employees` (from 03)
- 10 §10.2 → server tweaks already folded into 03 and 08 docs
- 11 §11.12 → edits Step 9/10 Android code; alters `attendances`
- 12 §12.8 → small additions to earlier controllers; alters `alerts`, `employees`
- 14 §14.3 → reusable jump filter extracted from Step 6

## Topic → file (non-step docs)

| Need | File |
|---|---|
| Overall spec, stack, GPS filtering rules, costs, architecture, decisions 2026-12-05, data & privacy (DPDP) | `docs/PLAN.md` |
| Design intent | `docs/design/01-philosophy.md` |
| Colours, status colours, typography, spacing, layout (glass: not in v1) | `docs/design/02-foundations.md` |
| Map markers, routes, freshness, map states (admin PWA map; v1 scope at top) | `docs/design/03-map.md` |
| Buttons, cards, badges, sheets, chips, empty/error states | `docs/design/04-components.md` |
| Employee app screens (v1); manager screens archived | `docs/design/05-screens.md` |
| Compose theme wiring, insets, a11y (motion = Material defaults) | `docs/design/06-android-motion-a11y.md` |
| Do/don't rules + design tokens + Filament mapping (v1) | `docs/design/07-rules-tokens.md` |
