# 5 — Screen-by-Screen Guidelines

## Employee app screens (v1)

Compose, single column, 16 dp margins, plain `background`, **no map, no glass**. Components = 04 numbers (e.g. 04§1 primary button). Shared states unless noted: **loading** 04§19, **empty** 04§20, **error** 04§21 + Retry, **offline** = top banner "Offline — saved, will upload" (data is queued in Room, never blocks the user).

**Login** — phone + password (Step 4). 04§1 primary button, outlined fields 56 dp, show/hide password, `imePadding`. Loading: button spinner, fields disabled. Error: wrong credentials under field; 429 "Too many attempts"; network → 04§14 snackbar. Offline: button disabled + "Needs internet to sign in".

**Change password** — forced on first login / after admin reset (Step 7). Current + new + confirm fields, rules hint, 04§1. Back disabled while forced. Error inline per field. Offline: disabled with note.

**Consent / disclosure** — shown before any tracking (PLAN §12, `POST /consent`). Plain text card: what is tracked, when (duty hours only), why; link to `/privacy`. 04§1 "I agree", 04§2 "Sign out". Must scroll to end before Agree enables. Offline: Agree disabled.

**Permissions onboarding** — order per Step 9 §9.14 (no background location): one card each for precise location (required), notifications, activity recognition, battery-optimisation exemption, maker autostart tips, GPS switched on (required). Card = why + 04§1 "Grant" → system dialog; granted shows tick + 04§7 badge. Permanently denied → "Open settings". Check-in stays blocked until the required ones are done.

**Update required** — on 426 from API (Step 4). Full screen, no back: message + 04§1 "Download update" (APK link, Step 17). Nothing else reachable.

**Home** — top: name + duty status 04§7 badge (Off duty / On duty / On break). Big 04§1 **Check in** → front-camera selfie → confirm → submit (Step 11); on duty it becomes **Check out** (GPS only, confirm 04§13) plus 04§2 **Start/End break** (break type sheet 04§12; tracking paused). Below: 2–3 04§8 tiles (today's distance, visits, duty time) and 04§1 "New visit". Banners for problems (GPS off, permission revoked, battery saver) with fix button. Loading: tile skeletons. Empty: tiles show 0 / "—". Offline: check-in/out still works (queued, trusted time), offline banner.

**Visit report (3 steps)** — stepper header "1 Store · 2 Deal · 3 Proof", draft autosaved (Step 10). **Store**: search cached customers or "New store" form; location captured automatically. **Deal**: product picker from cached catalogue, qty rows, 04§15 chips for options. **Proof**: photos (camera only) + remarks → 04§1 "Submit". Back = previous step; leaving keeps draft. Errors inline per field; missing required step blocks Next. Offline: full flow works from cache, submit queues.

**Visits list** — today/date 04§16, rows: store, time, 04§7 status badge (Queued / Sent / **Needs fix**). **Needs fix** pinned on top with server reason; tap → reopens the report at the failing step. Empty: "No visits yet" + "New visit". Offline: queued rows marked Queued.

**Profile / settings** — name, employee ID, app version, last upload time, Change password, Privacy, Sign out (confirm 04§13; warns if queue not empty). M3 `ListItem` rows 56 dp. Offline: Sign out disabled while queue has items.

---

## Archived (manager native app, not in v1)

Archived — not in v1 (admin is PWA, PLAN §10). Kept for reference; the Filament panel replaces these screens.
### Navigation map

```
Login
  └─► App shell (NavigationSuiteScaffold)
        ├── Live (map + dashboard sheet)  ── screens 2 + 3
        │     ├── Employee panel (sheet) ─► Employee details (5) ─► Route history (6)
        │     │                                                  └► Daily summary (8)
        │     └── Layers / filters (modal sheets)
        ├── Team (4) ─► Employee details (5)
        ├── Attendance (7)
        ├── Visits (9) ─► Visit detail (sheet)
        └── Alerts (10) ─► Employee on map / details
  Manager avatar (top-right everywhere) ─► Profile & Settings (12) ─► Reports (11)
```

| Rule | Level |
|---|---|
| 5 top-level destinations in the nav bar/rail; Reports and Settings via avatar | MUST |
| Each tab keeps its own back stack; switching tabs restores scroll/map position | MUST |
| System back: closes sheet/dialog → deselects → pops stack → on a non-Live tab returns to Live → exits | MUST |
| Deep links from push notifications open Alerts → item, with Live as the back destination | MUST |

Top-level screens use a **large/medium top app bar** with title (`headlineMedium`) and the manager avatar on the right. Detail screens use a **small top app bar** with back arrow and title (`titleMedium`).

---

### 1. Login

```
┌──────────────────────────────┐
│                              │
│   [logo 48dp]                │  48 dp top padding below status bar
│   Sign in                    │  headlineMedium
│   Manager account            │  bodyMedium, textSecondary
│                              │
│   ┌ Email ─────────────────┐ │  outlined text fields, 56 dp, radius 12
│   └────────────────────────┘ │
│   ┌ Password ───────── 👁 ─┐ │
│   └────────────────────────┘ │
│                     Forgot?  │  text button
│   ┏━━━━━━━━ Sign in ━━━━━━━┓ │  primary, full width, 48 dp
│                              │
│   (spacer)                   │
│   v1.0.0 · Privacy           │  bodySmall, textTertiary, bottom
└──────────────────────────────┘
```

| Aspect | Spec |
|---|---|
| Layout | Single column, 16 dp margins, max width 400 dp centred on tablets; plain `background`, no map, no glass, no bento |
| Hierarchy | Title → fields → primary button |
| Interaction | Keyboard: email field `ImeAction.Next`, password `ImeAction.Done` submits; autofill hints (`Username`, `Password`); show/hide password; screen scrolls so button stays above keyboard (`imePadding`) |
| Loading | Button loading state; fields disabled |
| Errors | Wrong credentials → error under password field "Email or password is incorrect"; network → snackbar with Retry; locked (429) → "Too many attempts. Try again in 1 minute." |
| After success | Replace Login in back stack (back doesn't return to it) → Live |

---

### 2. Dashboard (= Live tab, sheet in Team mode)

The dashboard is **not a separate page of cards** — it's the bottom sheet (phone) or side pane (tablet) of the Live map. Managers get the summary *and* the map in one place.

```
Sheet half-expanded (phone)
├─────────────── ▬▬ ───────────────┤
│ Team now            Updated 14:32│ titleLarge + bodySmall
│ ┌───────────────────┬──────────┐ │
│ │ 12                │ 3        │ │ row 1: Moving (2×1, primary metric)
│ │ Moving   ●        │ Stopped ●│ │        Stopped (1×1)
│ ├──────────┬────────┴──────────┤ │
│ │ 2        │ ⚠ 1 alert         │ │ row 2: Offline (1×1), Alerts (2×1,
│ │ Offline ●│ Fake GPS · Amit → │ │        shows top alert, red text)
│ ├──────────┴───────────────────┤ │
│ │ 184.6 km  team distance today│ │ row 3: distance (full width)
│ │ ▲ 12% vs yesterday           │ │
│ └──────────────────────────────┘ │
│ ┌──────────────┬───────────────┐ │
│ │ 16/18 present│ 23 visits     │ │ row 4: attendance, visits (1×1 each)
│ └──────────────┴───────────────┘ │
│ Employees                Sort ▾  │ then employee list (same rows as Team)
│ (RD) Rahul Das   ● Moving  1 min │
└──────────────────────────────────┘
```

| Aspect | Spec |
|---|---|
| Hierarchy | 1) status counts (answer "is anything wrong?"), 2) alerts, 3) distance, 4) attendance/visits, 5) employee list |
| Peek shows | Row 1 + Row 2 only (4 tiles max) |
| Interactions | Tap status tile → applies that map filter + collapses sheet to peek; Alerts tile → Alerts tab filtered; Distance → Reports; Present → Attendance; Visits → Visits |
| Empty | No one on duty → see 03-map §10 |
| Loading | Skeleton tiles |
| Error | Tiles show "—", banner "Couldn't refresh" with Retry; last data kept with its timestamp |

---

### 3. Live employee tracking map

Full specification in **03-map**. Summary:

| Aspect | Spec |
|---|---|
| Layout | Full-bleed map, glass search + chips (top), glass controls (right), freshness pill (bottom-left), solid sheet (bottom) / side pane (tablet) |
| Data refresh | Poll every **30 s** while screen visible (lifecycle-aware); pause in background |
| Interactions | Tap marker/cluster, search, filter chips, layers, fit-all, follow mode, pinch/rotate/tilt (tilt max 45°) |
| States | All tracking states (03-map §9), empty/loading/error (03-map §10) |

---

### 4. Employee list (Team tab)

```
┌──────────────────────────────┐
│ Team                    (MK) │  medium top app bar
│ ╭ 🔍 Search employee ──────╮ │  search field (solid)
│ (All 18)(Moving)(Stopped)(Off│  filter chips
│ 18 employees     Sort: Status│  bodySmall + sort button
│ ─────────────────────────────│
│ (RD) Rahul Das      ● Moving │  employee rows 72 dp
│      Near Salt Lake  46.2 km │
│ (PS) Priya Sen     ● Stopped │
│      Demo Store · 18 min     │
│ (AK) Amit Kumar   ⚠ Fake GPS │
│ ...                          │
└──────────────────────────────┘
```

| Aspect | Spec |
|---|---|
| Layout | List (not bento, not cards) — homogeneous items scanned vertically |
| Default sort | **Needs attention first**: alerts → offline (during duty) → delayed → stopped (longest first) → moving → off duty. Alt sorts: Name, Distance today, Last seen |
| Row content | See component 5; supporting line = current place or stop |
| Interactions | Tap → Employee details; long-press/overflow → Show on map, Call; pull to refresh |
| Tablet | List-detail: list 360 dp left, details right |
| Empty | "No employees yet · Add employees in the web admin panel." (employee management stays on web unless U1 says otherwise) |
| Loading / error | Skeleton rows (6) / blocking error state |

---

### 5. Employee details

```
┌──────────────────────────────┐
│ ←  Rahul Das            ⋮    │  small top app bar
│ ┌──────────────────────────┐ │
│ │ (RD 64)  Rahul Das       │ │  header card: avatar lg, name titleLarge,
│ │          ● Moving 24 km/h│ │  status badge, freshness line,
│ │  Updated 1 min ago · 🔋64%│ │  actions row
│ │ [Call] [Show on map] [⋯] │ │
│ └──────────────────────────┘ │
│ Today, 4 Dec        ‹  ›     │  date selector
│ ┌─────────────┬────────────┐ │
│ │ 46.2 km     │ 6 stops    │ │  bento: day summary (same as screen 8)
│ │ distance    │ longest 42m│ │
│ ├──────┬──────┴────────────┤ │
│ │ 4    │ 5h 12m moving     │ │
│ │visits│ 2h 40m stopped    │ │
│ └──────┴───────────────────┘ │
│ ┌ Route preview (static) ──┐ │  140 dp map snapshot, tap → Route history
│ └──────────────────────────┘ │
│ Timeline                     │  location history card (component 18)
│ 09:12 ● Checked in           │
│ 09:20 ─ Drove 8.4 km         │
│ 09:44 ● Stopped 32 min ...   │
│ Info                         │  card: phone, duty hours, app version, device
└──────────────────────────────┘
```

| Aspect | Spec |
|---|---|
| Layout | Scrolling card stack on `background`; bento only for the day summary block |
| Hierarchy | Who + current status → today's numbers → where (route) → what happened (timeline) → static info |
| Route preview | Static map snapshot (`GoogleMap` lite mode) — not interactive, avoids a second live map |
| Overflow | Force logout (dialog, destructive), Message, Copy phone |
| Interactions | Date ‹ › changes all sections; tap timeline event → Route history focused on that time |
| Empty day | Bento shows 0 values; timeline empty state "No activity on this day" |
| Error | Section-level errors (one failing section doesn't blank the page) |

---

### 6. Employee route history

```
┌──────────────────────────────┐
│ ╭ ← Rahul Das · 4 Dec ▾ ──╮  │  glass title bar on map (date dropdown)
│                         ╭──╮ │
│   ○───────③────          │🗺 │ │  route (identity colour, casing)
│          ╲      ╲        ╰──╯ │  stops numbered, visits as store pins
│   ①       ②       ◉ end      │
│ ╭ ▶  09:12 ━━━━●━━━━ 18:40 ╮ │  glass playback bar: play/pause,
│ ╰ 1× ───────────────────── ╯ │  time scrubber, speed 1×/2×/4×/8×
├────────────── ▬▬ ────────────┤
│ 46.2 km · 6 stops · 4 visits │  sheet peek: summary line
│ Timeline …                   │  half/full: timeline (component 18)
└──────────────────────────────┘
```

| Aspect | Spec |
|---|---|
| Layout | Map-first; playback bar glass, 16 dp above sheet |
| Playback | Marker moves along route at selected speed; scrubbing jumps the marker; timeline highlights current event; camera follows unless user pans |
| Toggles (overflow) | Show flagged (fake GPS) points · Show stops · Show visits · Show gaps |
| Interactions | Tap stop/visit pin → sheet scrolls to that event; tap timeline event → camera fits that segment |
| Empty | "No location data for 4 Dec" + date selector; map centred on employee's last known area |
| Loading | Route draws when loaded; sheet skeleton |
| Large days | > 5,000 points → server returns simplified polyline (Douglas-Peucker) for display; stats always from full data |

---

### 7. Attendance overview

```
┌──────────────────────────────┐
│ Attendance              (MK) │
│ Today, 4 Dec        ‹  ›     │
│ ┌───────┬───────┬──────────┐ │  bento strip (3 × 1×1): Present, Late,
│ │16 Pres│ 2 Late│ 2 Absent │ │  Absent — tap filters list
│ └───────┴───────┴──────────┘ │
│ (All)(Late)(Absent)(No out)  │
│ (RD) Rahul  In 09:12 Out —   │  attendance rows (component 17)
│ (PS) Priya  In 09:41 ⚠Late 41│
└──────────────────────────────┘
```

| Aspect | Spec |
|---|---|
| Layout | Bento strip (3 tiles) + list |
| Interactions | Tap row → sheet with selfies, map snippet, distance from office; date navigation; export (overflow → Reports) |
| Empty | Holiday/weekend: "No attendance on this day" |
| Notes | Check-in outside allowed area shown with `warning` badge "Checked in 2.1 km from office" |

---

### 8. Daily activity summary

Shown inside Employee details (per employee, per day) and as a full screen from Reports for the **whole team**.

| Aspect | Spec |
|---|---|
| Layout | Bento grid (this is the screen bento is made for) |
| Tiles (employee) | Distance (2×1, `statLarge`), Stops + longest stop (1×1), Visits (1×1), Moving vs stopped time (2×1, horizontal stacked bar `moving`/`stopped`/gap=`outlineVariant`), First/last location times (2×1), Max speed (1×1), Fake GPS points (1×1, only shown if > 0, `error` text) |
| Tiles (team) | Team distance (2×2 allowed here), Active employees, Avg distance per employee, Total visits, Top 3 by distance (2×1 mini list) |
| Charts | Only the moving/stopped bar and an hourly distance sparkline (`primary` line); no pie charts |
| Empty | All zeros + "No tracking data for this day" note |

---

### 9. Visit monitoring

```
┌──────────────────────────────┐
│ Visits                  (MK) │
│ [ List | Map ]   Today ‹ ›   │  segmented button switches view
│ ┌──────┬──────┬────────────┐ │  bento strip: Completed, In progress,
│ │ 18 ✓ │ 3 ◷  │ ₹1.2L orders│ │  Order value
│ └──────┴──────┴────────────┘ │
│ ◷ Demo Store · Rahul · 14 min│  in-progress first (live)
│ ✓ City Mart · Priya · 09:40  │
│   32 min · ₹12,400 order     │
└──────────────────────────────┘
```

| Aspect | Spec |
|---|---|
| Layout | List by default; Map view = customer pins (completed ✓, in progress ◷ pulsing once on appear, not visited = hollow) |
| Row | Status icon · customer (`titleMedium`) · employee + time (`bodyMedium`) · duration + order value (`statSmall`) |
| Detail sheet | Check-in/out times, duration, photo, notes, order items, distance between check-in point and customer location (flag if > customer radius) |
| Empty | "No visits yet today · Visits appear when employees check in at a customer." |

---

### 10. Alerts and notifications

```
┌──────────────────────────────┐
│ Alerts                  (MK) │
│ (Unread 3)(All)(Fake GPS)(…) │
│ TODAY                        │  sticky date headers, labelMedium
│ ● ⚠ Fake GPS detected   13:22│  unread: 8 dp primary dot + titleMedium
│     Amit Kumar · near Park St│
│   🔋 Low battery 12%    12:05│  read: titleMedium regular, textSecondary
│     Priya Sen                │
└──────────────────────────────┘
```

| Aspect | Spec |
|---|---|
| Layout | Chronological list, grouped by day |
| Row | Type icon 24 dp in 40 dp container (`error`/`warning` container colours by severity) · title · employee + place · time |
| Severity | Critical (`error`): fake GPS, GPS off, permission removed, tracking stopped, outside area · Warning (`warning`): offline during duty, low battery, long stop · Info: check-in late |
| Interactions | Tap → mark read + open employee on Live map (selected) or relevant screen; swipe → mark read; "Mark all read" in top bar |
| Push | Critical alerts → Android notification (channel "Critical alerts", high importance); warnings → channel "Warnings", default importance; info → in-app only. Notification tap deep-links here. |
| Empty | "No alerts · You'll be notified about fake GPS, GPS off and offline employees." |

---

### 11. Reports

| Aspect | Spec |
|---|---|
| Layout | List of report types (cards) → report screen with date range + filters → preview → Export |
| Report types | Distance, Attendance, Visits, Sales, Stops |
| Report screen | Date range selector (chips: This week / Last week / This month / Custom) · employee multi-select chip · bento header (totals, 3–4 tiles) · table preview (solid, horizontally scrollable, sticky first column, `bodyMedium` `tnum`, 48 dp rows, zebra off, dividers `outlineVariant`) |
| Export | Primary button "Export" → modal sheet: Excel / PDF → downloads via server (Step: reports) → system share sheet / open file; progress in button |
| Empty | "No data for this range" + suggestion to widen range |
| Note | Heavy reports are generated server-side; app shows preview of first 50 rows |

---

### 12. Profile and settings

| Group (card) | Items |
|---|---|
| Account | Avatar, name, email · Change password · Sign out (outlined, `error` text, confirm dialog) |
| Appearance | Theme: System / Light / Dark (segmented button) · Show zoom buttons (switch) · Show name labels on map (switch) |
| Map | Default map type · Clustering (switch) · Auto-refresh interval (30 s / 60 s) |
| Notifications | Critical alerts (switch) · Warnings (switch) · Daily summary at 19:00 (switch) → each opens system channel settings if blocked |
| Reports | Entry row → Reports |
| About | App version · Privacy policy · Licences (Manrope, Inter, OSS) |

Layout: scrolling list of grouped cards (`surface`, `radiusLg`, `elev0`), M3 `ListItem` rows 56 dp, switches trailing. No bento, no glass.
