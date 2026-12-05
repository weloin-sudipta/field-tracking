# Tracker — Field Employee Tracking System

Project plan and technical specification.

Tracker is an Android app plus a PHP/MySQL backend and admin panel. It tracks how far field employees travel, shows their route on a map, records stops and activity, and collects visit reports. The backend runs on shared hosting.

---

## 1. Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Android app | **Kotlin (native)** | Most accurate and reliable background GPS. Flutter and React Native background-location plugins are often killed by the OS or drift. |
| Location | Google **Fused Location Provider** (`PRIORITY_HIGH_ACCURACY`) | Free. Uses the same GNSS chip as native GPS outdoors, plus faster first fix, WiFi/cell fallback indoors, and lower battery use. Fallback: native `LocationManager` GPS on phones without Google Play Services (e.g. Huawei). |
| Background tracking | **Foreground Service** (`foregroundServiceType="location"`), started by a tap | Only reliable way to track for a full working day. Shows a permanent notification. No `ACCESS_BACKGROUND_LOCATION`: after reboot / kill / app update a "Tap to resume" notification restarts it. |
| Activity detection | Google **Activity Recognition API** | Detects STILL, WALKING or IN_VEHICLE. Used for stop detection and to save battery. |
| Offline storage | **Room** (SQLite) | Points are stored on the phone first, so nothing is lost without network. |
| Sync | **WorkManager** + Retrofit/OkHttp | Uploads points in batches and retries automatically. |
| In-app map | None in v1 | No Android Maps key needed. |
| Push notifications | None in v1 (no FCM) | Alerts reach staff via the admin panel + email. Firebase only if Crashlytics is adopted (optional). |
| Backend | **Laravel + MySQL/MariaDB** (shared hosting) | `vendor/` and assets built by GitHub Actions, deployed over SSH (Step 17). |
| API auth | Laravel Sanctum token (stored hashed in DB) | Simple. JWT not needed. |
| Admin panel | Filament + **Google Maps JavaScript API (vector map, Map ID)** | Uber/Ola-style map: rotate, tilt, 3D, custom style, best India road data. Free up to a monthly map-load cap (~10,000/month at time of writing). Fallback: **MapLibre GL JS + OpenFreeMap** (free, unlimited, no key). |
| Charts | Chart.js | |
| Reports | PhpSpreadsheet (Excel); PDF = browser print CSS (no Dompdf) | |
| Background jobs | cPanel **cron** | Shared hosting cannot run long processes, so cron computes summaries. |
| Distribution | Sideloaded signed APK (not Play) | Forced update: API returns 426 below `MIN_APP_VERSION`, app opens `APK_URL` (Step 17 §17.8). |

### Shared hosting limits

- No WebSockets. The live map refreshes by polling every 30–60 seconds.
- Cron runs at most every 1–5 minutes.
- Comfortable for about 50–100 employees. Beyond that, move to a VPS.

---

## 2. Location Accuracy

### Location provider decision

**Fused Location Provider with `PRIORITY_HIGH_ACCURACY`.** Outdoors it uses GNSS (same accuracy as native GPS, 3–10m; 1–3m on dual-frequency L1+L5 phones). Indoors it falls back to WiFi/cell estimates (20–500m), which the accuracy filter below removes. Accelerometer/gyroscope are used for motion detection and battery saving, not for the position itself.

```kotlin
val request = LocationRequest.Builder(Priority.PRIORITY_HIGH_ACCURACY, 10_000L) // 10s
    .setMinUpdateDistanceMeters(10f)       // skip tiny moves
    .setWaitForAccurateLocation(true)      // wait for a good first fix
    .setMaxUpdateDelayMillis(60_000L)      // batch delivery, saves battery
    .build()

// in callback, for each location:
if (loc.accuracy > 30f) return            // drop WiFi/cell guesses
if (loc.isMock) flagFakeGps()             // API 31+
```

### Filtering

Raw GPS jumps around, which adds fake distance. The app filters every point **before** saving it:

1. **Accuracy filter:** drop points with `accuracy > 30m`.
2. **Speed check:** drop a point if the speed implied from the previous point is over 150 km/h (GPS jump).
3. **Minimum movement:** ignore moves under 10–15m while activity is STILL, so standing in one place adds no distance.
4. **Distance:** Haversine sum of the filtered points only. Calculated on the phone and recalculated on the server as a check.
5. **Interval:** every 10–15s while moving, every 60s or more while still (based on Activity Recognition).
6. **Fake GPS detection:** `location.isMock` (API 31+) or `isFromMockProvider` on older versions. Flag the point and alert the admin.
7. **Time tampering:** use the GPS time from the location fix, not the phone clock. Also store the server receive time.
8. **Optional:** Google Roads API "snap to roads" for a cleaner path. Paid, so only add it if paths look messy after filtering.

### Stop detection (stay-point algorithm)

If the employee stays within a **75m radius for at least 5 minutes**, that counts as one stop. Each stop stores start time, end time, duration, center point and address.

---

## 3. Features

The build steps are the feature list: see `docs/INDEX.md` (step → topics, tables, endpoints). Earlier drafts of this section are superseded.

### Not in v1
- Tasks pushed from admin, beat / route plans, targets vs. achievement
- Leave requests (leave = per-employee holiday, Step 11)
- Separate sales reports / daily sales report (the visit report covers deals, Step 8); signatures
- Push notifications (FCM), in-app map
- QR store review and website / enquiries (Step 16, on hold)
- Play Store release (sideloaded APK in v1), `ACCESS_BACKGROUND_LOCATION`
- Roads API snap-to-road, WebSockets live map, Kalman filter (only off shared hosting)

---

## 4. Database Schema

All tables: Step 3 (`docs/implementation/03-database.md`) plus the later steps listed in `docs/INDEX.md`.

**Data volume:** one point every 15 seconds is about 2,000–3,000 rows per employee per day. Raw `locations` rows are deleted after **90 days** (`tracker.retention_days`), ≈ 0.65 / 1.6 / 3.2 GB for 20 / 50 / 100 employees at one point per 10 s; `daily_summaries` keeps the totals. Ex-employees purged after `tracker.purge_after_months` (12).

---

## 5. API Endpoints

Per step in `docs/INDEX.md` (*Key code* column). Background work: one cron line every minute runs `php artisan schedule:run` (Step 2 §2.9); summaries, geocoding (Nominatim, stops only, 1 request/second), alerts and pruning are scheduled commands.

---

## 6. Android Risks and Requirements

- **Manufacturers kill background apps** (Xiaomi, Oppo, Vivo, Realme, Samsung). The app must guide users to disable battery optimization and allow autostart. Reference: https://dontkillmyapp.com
- **Permissions:** fine location ("While using the app"), notifications, physical activity. No background location: tracking starts from a tap; after reboot / kill / update the app shows "Tap to resume".
- **Distribution:** sideloaded APK in v1. Check Google's Android developer verification for sideloaded apps (rollout 2026–27) before each release (Step 17 §17.8). Play later needs a card and the Foreground Service (location) declaration.
- **Overnight shifts:** tracking stops at midnight IST (auto check-out, Step 11). Accepted.
- **Privacy / legal:** see §12.

---

## 7. Roadmap

Build order = step numbers in `docs/INDEX.md` (with its *Build order notes*). Deferred items: §3 *Not in v1*.

---

## 8. Map Design (Uber/Ola style)

Google Maps JS map on the admin panel (the app has no map in v1). Spec: `docs/design/03-map.md`.

### v1: showing each employee differently
1. **Unique color per employee** (auto-assigned from a palette), used for avatar and route line.
2. **Avatar badge:** photo or initials on the marker, name + age label ("Rahul · 2 min").
3. **Status ring:** green = moving, amber = stopped, grey = offline, red = alert (fake GPS / GPS off).
4. **Static markers:** marker jumps to the new position on each poll.
5. **Selection panel:** click employee/marker → camera pans to them, panel shows status, age, today's numbers; their route drawn as a polyline.
6. **Route playback:** replay the day's path with a time slider (1×/2×/4×); stops as numbered pins, longest stop highlighted.
7. **Clean map style:** one light style, muted colors, hidden POI clutter. Layers minimal (map type, customers, name labels).

**Not in v1** (data arrives in ~3-min batches, so animation would show nothing real): marker glide, heading-arrow rotation, live pulse, focus mode (tilt / 3D buildings), follow mode, dark map style, clustering (≤ 100 markers).

Live updates use polling (every 30–60s). Marker updates do not count as new map loads; only page loads count toward the Google free cap.

---

## 9. Costs

| Item | Cost |
|---|---|
| Fused Location Provider, Activity Recognition, `LocationManager` | Free |
| Room, WorkManager, Retrofit | Free (open source) |
| Firebase Crashlytics (optional) | Free |
| Google Maps JavaScript API (admin) | Free up to monthly cap (~10,000 map loads at time of writing); expected admin use ~7,500/month for 5 admins |
| MapLibre + OpenFreeMap (fallback) | Free |
| Nominatim reverse geocoding | Free (1 request/second) |
| PHP + MySQL | Existing shared hosting |
| Google Play Console | Not in v1 (sideloaded APK); $25 one-time + card later |
| Monitoring (healthchecks.io, UptimeRobot) | Free, no card |
| Off-site backups (company Google Drive / OneDrive + rclone) | Free tier |
| Mobile data per employee | ~1–3 MB/day |

**Avoid unless needed:** Google Geocoding API and Roads API (paid beyond free limits). Google pricing changes over time; check the current pricing page before launch.

---

## 10. Architecture: Website, Admin, App

One **Laravel** backend, one MySQL database, three subdomains (all pointing to the same `backend/public`, routed with `Route::domain()`):

```
example.com        → public company website (product catalog, enquiry form; Blade + Tailwind for SEO)
admin.example.com  → single admin panel (tracking, employees, products; enquiries in Step 16)
api.example.com    → Android app API
```

Why together: website enquiry → lead → assigned to field employee → tracked visit → sales report, all using the same product table. One login, one deploy, one backup. `api.` can move to a VPS later by changing DNS only.

### Admin access: web panel, not an app

- **Employee Android app**: employees only. Contains tracking, attendance, visits, reports.
- **Admin**: responsive web panel at `admin.example.com`, installable on phones as a **PWA** (add to home screen).
- No admin login inside the employee app: admins need no location permission at all, and admin features ship without app updates.
- **Decided: PWA only**, no native admin/manager app. Setup: `docs/implementation/13-admin-pwa.md`.

### Project layout

```
tracker/
├── backend/   Laravel: website + admin + API
├── android/   Kotlin employee app
└── docs/      PLAN.md, implementation/
```

### Access control (decided)

- **Staff** (`users`, web panel) and **Field Employees** (`employees`, Android app) are separate accounts.
- First Super Admin created with `php artisan tracker:create-admin`; Super Admin creates staff and **custom roles** (spatie/laravel-permission + Filament Shield).
- Default roles: Super Admin, Manager, HR, Sales Coordinator, Website Editor. Managers see **all** employees (no team scoping) and can create field employees.
- Temporary passwords must be changed at first login (staff and employees); 2FA required for staff.
- Details: `docs/implementation/07-roles-and-staff.md`.

### Visit reports (decided)

- 3-step report: **Store** (name + phone required; nearby/search first to avoid duplicates) → **Deal** (outcome: order / follow-up / not interested / shop closed; several products with deal + paid amount, no price shown; cash/online mode; contact person) → **Proof** (≥ 1 camera photo, notes, 1–5 star rating).
- Works offline; GPS + time captured at form open and submit; flagged if submitted > 100 m from the store.
- QR store review (store scans a QR, leaves a 1–5 star review on the website): **deferred to Step 16**.
- Submitted reports name the employee's stop in their activity timeline.
- No payment-collection feature. Details: `docs/implementation/08-visit-reports.md`.

---

## 11. Decisions 2026-12-05

- App drops `ACCESS_BACKGROUND_LOCATION`: tracking starts from a tap; after reboot / kill / update a "Tap to resume" notification.
- v1 distribution: sideloaded APK, not Play. Forced update via `MIN_APP_VERSION` (default 0 = off, 1 at first release) + `APK_URL`; API answers 426 below it. Check Android developer verification (2026–27 rollout) before release. Play later (needs a card), then the Foreground Service (location) declaration.
- QR store review deferred to Step 16 → no Turnstile keys in v1.
- Leave = per-employee holiday (Step 11).
- Location retention 90 days (`tracker.retention_days`).
- Overnight shifts: tracking stops at midnight IST. Accepted.
- Privacy: notice at website `/privacy`; consent stored server-side (`consent_version`, `consented_at`); off-duty markers hidden on the map; ex-employee data purged 12 months after deactivation (`tracker:purge-employee`). See §12.
- No Android Maps key, no FCM in v1. Google Maps (admin) stays; key optional until a card exists.

---

## 12. Data & privacy (DPDP Act 2023)

Field employees are data principals; the company is the data fiduciary. **Confirm with counsel before go-live.**

- **Notice:** plain-language privacy notice at `https://<domain>/privacy` (what is collected, why, how long, who sees it, whom to contact).
- **Consent:** the app shows the notice before first tracking; acceptance stored server-side on the employee (`consent_version`, `consented_at`). Notice changes bump `PRIVACY_VERSION` → asked again (Step 4).
- **Purpose limit:** tracking only on duty (check-in → check-out, stops at midnight IST); off-duty markers are hidden on the live map.
- **Erasure:** `tracker:purge-employee` deletes an ex-employee's personal data 12 months after deactivation (summaries without identity may stay for reports).

| Data | Kept | How |
|---|---|---|
| Raw `locations` | 90 days | `model:prune`, `tracker.retention_days` |
| Selfies | Per existing prune (180 days, `attendance.selfie_retention_days`) | Step 11 |
| Alerts | Per existing prune (180 days, `alerts.retention_days`) | Step 12 |
| Visit photos | While the visit report exists; purged with the employee | Step 8 |
| Everything about a deactivated employee | 12 months after deactivation | `tracker:purge-employee` |
| Backups | DB 7 days, `locations` day files 90 days, deleted photos 30 days | Step 17 §17.10 |
