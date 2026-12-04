# Tracker — Field Employee Tracking System

Project plan and technical specification.

Tracker is an Android app plus a PHP/MySQL backend and admin panel. It tracks how far field employees travel, shows their route on a map, records stops and activity, and collects sales reports. The backend runs on shared hosting.

---

## 1. Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Android app | **Kotlin (native)** | Most accurate and reliable background GPS. Flutter and React Native background-location plugins are often killed by the OS or drift. |
| Location | Google **Fused Location Provider** (`PRIORITY_HIGH_ACCURACY`) | Free. Uses the same GNSS chip as native GPS outdoors, plus faster first fix, WiFi/cell fallback indoors, and lower battery use. Fallback: native `LocationManager` GPS on phones without Google Play Services (e.g. Huawei). |
| Background tracking | **Foreground Service** (`foregroundServiceType="location"`) | Only reliable way to track for a full working day. Shows a permanent notification. |
| Activity detection | Google **Activity Recognition API** | Detects STILL, WALKING or IN_VEHICLE. Used for stop detection and to save battery. |
| Offline storage | **Room** (SQLite) | Points are stored on the phone first, so nothing is lost without network. |
| Sync | **WorkManager** + Retrofit/OkHttp | Uploads points in batches and retries automatically. |
| In-app map | Google Maps SDK for Android | Free, unlimited. Vector map with rotate, tilt and 3D buildings. |
| Push notifications | Firebase Cloud Messaging (FCM) | Free. Used for admin alerts and tasks. |
| Backend | **PHP 8 + MySQL** (shared hosting) | Laravel (upload `vendor/` if hosting has no Composer) or plain PHP with PDO. |
| API auth | API token (random string, stored hashed in DB) | Simple. JWT not needed. |
| Admin panel | PHP + **Google Maps JavaScript API (vector map, Map ID)** | Uber/Ola-style map: rotate, tilt, 3D, custom style, best India road data. Free up to a monthly map-load cap (~10,000/month at time of writing). Fallback: **MapLibre GL JS + OpenFreeMap** (free, unlimited, no key). |
| Charts | Chart.js | |
| Reports | PhpSpreadsheet (Excel), Dompdf (PDF) | |
| Background jobs | cPanel **cron** | Shared hosting cannot run long processes, so cron computes summaries. |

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

### Tracking
- Live location of all employees on the admin map
- Route playback (path replay with a time slider)
- Total distance per day, week and month
- Moving time vs. stopped time vs. idle time
- Average and top speed
- First and last location of the day

### Stops and activity
- Number of stops
- Each stop: place (address), arrival, departure, duration
- Longest stop
- Stops at known customers vs. unknown places
- Hold/idle alert when stopped longer than a set number of minutes

### Attendance
- Check-in / check-out with selfie and GPS
- Geofence check-in (allowed only near the office or assigned area)
- Tracking runs only during duty hours (privacy and Play Store requirement)

### Sales and visits
- Customer list with latitude/longitude
- Visit check-in / check-out (auto-detected by geofence)
- Visit report: order items, amount, notes, photo, signature
- Daily sales report submission
- Target vs. achievement
- Beat plan / route plan assigned by admin

### Alerts
- GPS turned off
- Fake GPS detected
- Low battery
- Phone offline too long
- App killed (no points received for N minutes)

### Extras
- Travel allowance (TA/DA) auto-calculated from distance × rate per km
- Expense claims with bill photo
- Leave requests
- Tasks pushed from admin
- Report export to Excel / PDF

---

## 4. Database Schema (core tables)

```sql
employees(id, name, phone, token_hash, active)

locations(id BIGINT, employee_id, lat DECIMAL(10,7), lng DECIMAL(10,7),
          accuracy, speed, bearing, activity, battery, is_mock, recorded_at, received_at,
          INDEX(employee_id, recorded_at))

stops(id, employee_id, lat, lng, address, start_at, end_at, duration_sec, customer_id NULL)

daily_summary(employee_id, date, distance_m, moving_sec, stopped_sec,
              stop_count, longest_stop_sec, first_at, last_at,
              PRIMARY KEY(employee_id, date))

attendance(id, employee_id, type ENUM('in','out'), lat, lng, selfie_path, at)

customers(id, name, lat, lng, radius_m)

-- employees also gets: color CHAR(7), photo_path

visits(id, employee_id, customer_id, in_at, out_at, notes, photo_path)

sales_reports(id, employee_id, visit_id NULL, amount, items_json, created_at)

alerts(id, employee_id, type, message, at, seen)
```

**Data volume:** one point every 15 seconds is about 2,000–3,000 rows per employee per day. Archive or delete raw `locations` rows older than 3–6 months; `daily_summary` keeps the totals.

---

## 5. API Endpoints

```
POST /api/login
POST /api/locations/batch     # array of points, uploaded every 2–5 minutes
POST /api/attendance
POST /api/visits
POST /api/sales-reports
GET  /api/customers
GET  /api/tasks
```

### Cron job (every 5 minutes)
- Build stops from newly received points
- Update `daily_summary`
- Reverse-geocode new stops to addresses (Nominatim allows 1 request/second, so geocode stops only, never every point)

---

## 6. Android Risks and Requirements

- **Manufacturers kill background apps** (Xiaomi, Oppo, Vivo, Realme, Samsung). The app must guide users to disable battery optimization and allow autostart. Reference: https://dontkillmyapp.com
- **Permissions:** fine location, then background location ("Allow all the time"), notifications, physical activity.
- **Play Store policy:** background location requires an in-app prominent disclosure, a declaration form in Play Console, and a demo video. Apps are rejected without these. Not required if the APK is distributed privately inside the company.
- **Privacy / legal:** track only during duty hours, inform employees clearly, and get written consent.

---

## 7. Roadmap

| Phase | Scope | Estimate |
|---|---|---|
| 1 | Login, attendance, foreground tracking, Room buffer, batch upload, admin map with path, total distance | 3–4 weeks |
| 2 | Stop detection, daily summary, route playback, activity stats | 2 weeks |
| 3 | Customers, visits, sales reports, photos | 2–3 weeks |
| 4 | Alerts, FCM, TA/DA, Excel/PDF export | 2 weeks |
| 5 | Hardening: manufacturer-specific fixes, Play Store submission | 1–2 weeks |

### Deferred
- Roads API snap-to-road: add only if filtered paths still look noisy.
- WebSockets live map and Kalman filter: add only when moving off shared hosting.

---

## 8. Map Design (Uber/Ola style)

Vector maps on both app and admin panel: smooth zoom, rotate, tilt, 3D buildings, custom colors.

### Showing each employee differently
1. **Unique color per employee** (auto-assigned from a palette), used for marker and route line.
2. **Heading arrow / vehicle marker** rotated by `bearing` (from Fused Location Provider).
3. **Avatar badge:** photo or initials on the marker, name label when zoomed in.
4. **Status ring:** green = moving, amber = stopped, grey = offline, red = alert (fake GPS / GPS off).
5. **Smooth movement:** marker animates between updates over 1–2s instead of jumping.
6. **Clustering** when zoomed out (nearby employees merge into a count bubble).
7. **Focus mode:** click employee in sidebar → camera flies to them (zoom 17, tilt 45–60°, rotated to heading); other employees fade, selected route highlighted.
8. **Follow mode:** camera keeps tracking the selected employee live.
9. **Route playback:** replay the day's path with a time slider (1×/2×/4×); stops as numbered pins, longest stop highlighted.
10. **Clean map style:** muted colors, hidden POI clutter, light and dark themes.

Live updates use polling (every 30–60s). Marker updates do not count as new map loads; only page loads count toward the Google free cap.

---

## 9. Costs

| Item | Cost |
|---|---|
| Fused Location Provider, Activity Recognition, `LocationManager` | Free |
| Room, WorkManager, Retrofit | Free (open source) |
| Firebase Cloud Messaging | Free |
| Google Maps SDK for Android | Free (API key + billing-enabled Google Cloud account required) |
| Google Maps JavaScript API (admin) | Free up to monthly cap (~10,000 map loads at time of writing); expected admin use ~7,500/month for 5 admins |
| MapLibre + OpenFreeMap (fallback) | Free |
| Nominatim reverse geocoding | Free (1 request/second) |
| PHP + MySQL | Existing shared hosting |
| Google Play Console | $25 one-time (skip if APK is distributed privately) |
| Mobile data per employee | ~1–3 MB/day |

**Avoid unless needed:** Google Geocoding API and Roads API (paid beyond free limits). Google pricing changes over time; check the current pricing page before launch.

---

## 10. Architecture: Website, Admin, App

One **Laravel** backend, one MySQL database, three subdomains (all pointing to the same `backend/public`, routed with `Route::domain()`):

```
example.com        → public company website (product catalog, enquiry form; Blade + Tailwind for SEO)
admin.example.com  → single admin panel (tracking, employees, products, enquiries)
api.example.com    → Android app API
```

Why together: website enquiry → lead → assigned to field employee → tracked visit → sales report, all using the same product table. One login, one deploy, one backup. `api.` can move to a VPS later by changing DNS only.

### Admin access: web panel, not an app

- **Employee Android app**: employees only. Contains tracking, attendance, visits, reports.
- **Admin**: responsive web panel at `admin.example.com`, installable on phones as a **PWA** (add to home screen).
- No admin login inside the employee app: admins don't need background location, the Play Store location declaration stays simple, and admin features ship without app updates.
- Separate native admin app: only if the PWA proves insufficient.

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
- After submit the app shows a **QR**; the store scans it and leaves a 1–5 star review on the website (one per visit, 7 days).
- Submitted reports name the employee's stop in their activity timeline.
- No payment-collection feature. Details: `docs/implementation/08-visit-reports.md`.
