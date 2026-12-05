# 3 — Map Interface and Tracking States

The most important screen. Everything here applies to the **Live map** (05-screens §3) and, where noted, to **Route history** and **Visit monitoring**.

**v1 scope:** the map exists only on the **admin PWA** (Filament page, Google Maps JS, Step 14); the employee app has no map. v1 map = **static markers** with status ring + age label, selection panel, selected employee's route polyline, minimal layers. §1–2 phone/tablet anatomy is the archived manager-app layout; the admin page layout is Step 14's. See §11 for what is cut.

---

## 1. Anatomy — archived (manager app layout; admin page = Step 14)

### 1.1 Phone (Compact), default state

```
┌────────────────────────────────────────┐ ← edge-to-edge, map behind status bar
│ ▓▓▓▓▓▓▓▓▓▓▓▓ status bar ▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │
│ ╭────────────────────────────────╮ (A) │ A  Glass search bar   56 dp, radius 28
│ │ 🔍  Search employee        (MK)│     │    avatar = manager profile (opens Settings)
│ ╰────────────────────────────────╯     │
│ (All 18)(● Moving 12)(● Stopped 3)… (B)│ B  Filter chips on glass, 32 dp, scroll →
│                                 ╭──╮   │
│                                 │🗺 │(C)│ C  Layer button 48 dp
│      ◉→                         ├──┤   │
│                ◉                │◎ │(D)│ D  Fit-all / my location 48 dp
│        ◉→           ⑤ (cluster) ╰──╯   │
│                                        │
│   ◌ (offline, dashed)        ◉→        │
│                                        │
│ Updated 14:32 · auto-refresh 30 s  (E) │ E  Freshness pill, glass, bottom-left
├──────────────────▬▬────────────────────┤
│ Team now                          (F)  │ F  Bottom sheet, peek 196 dp
│ ┌──────────────┬────────┬────────┐     │    Bento: status counts + alerts
│ │ 12  Moving   │ 3 Stop │ 2 Off  │     │
│ └──────────────┴────────┴────────┘     │
│ [ Live ][ Team ][ Attend ][ Visits ][🔔]│ ← navigation bar (80 dp)
└────────────────────────────────────────┘
```

### 1.2 Phone, employee selected

```
┌────────────────────────────────────────┐
│ ╭────────────────────────────────╮     │
│ │ ←  Rahul Das                ⋮  │     │ search bar turns into title bar
│ ╰────────────────────────────────╯     │
│                                 ╭──╮   │
│                                 │🗺 │   │
│         ·····                   ├──┤   │
│        ·     ╲  route (today)   │⌖ │   │ ⌖ = follow mode toggle
│       ·       ◉→ selected       ╰──╯   │
│      ·      ( halo + accuracy )        │
│   ③ stop                               │
├──────────────────▬▬────────────────────┤
│ (RD) Rahul Das         ● Moving 24 km/h│ sheet peek 220 dp
│      Updated 1 min ago · ±8 m          │
│ ┌──────────┬──────────┬──────────┐     │
│ │ 46.2 km  │ 6 stops  │ 4 visits │     │
│ └──────────┴──────────┴──────────┘     │
│ [ Call ]  [ Route history ]  [ ⋯ ]     │
└────────────────────────────────────────┘
```

### 1.3 Tablet (Expanded)

```
┌──┬──────────────────────────────────────────┬──────────────────┐
│N │ ╭──────────────────────╮ (chips…)   ╭──╮ │ Team now         │
│a │ │ 🔍 Search employee    │            │🗺 │ │ ┌──────┬──────┐ │
│v │ ╰──────────────────────╯            ├──┤ │ │12 Mov│ 3 Stp│ │
│  │                                     │◎ │ │ ├──────┼──────┤ │
│r │              MAP                    ╰──╯ │ │2 Off │ ⚠ 1  │ │
│a │                                          │ └──────┴──────┘ │
│i │                                          │ Employees ▾     │
│l │                                          │ (RD) Rahul ● 1m │
│  │ Updated 14:32                            │ (PS) Priya ● 3m │
└──┴──────────────────────────────────────────┴──────────────────┘
 80dp          flexible                          360 dp side pane (solid)
```

On tablet the side pane replaces the bottom sheet. Selecting an employee swaps the pane content to the employee panel.

---

## 2. Controls — position and why — archived (glass not in v1)

| Element | Position | Size | Why there |
|---|---|---|---|
| **Search bar** | Top, below status bar, 16 dp side margins | 56 dp high, radius 28, glass | Top is where Android users expect search; full width = big tap target |
| **Manager avatar** (in search bar, right) | Trailing icon | 32 dp avatar in 48 dp target | Profile/settings without a separate button |
| **Filter chips** | 8 dp below search, horizontal scroll | 32 dp high | Status filter is the 2nd most used action; close to search |
| **Layer button** | Right edge, 16 dp below chips | 48 dp, radius 16, glass | Secondary action; right side = thumb reach for right-handed use, also standard in Google Maps |
| **Fit-all / my location** | Below layer button, 8 dp gap | 48 dp | Single tap: if employees visible → "fit all employees"; long-press → manager's own location. Managers rarely need their own location; fitting the team is the common need. |
| **Zoom +/−** | Hidden by default; shown if "Show zoom buttons" enabled in Settings (accessibility) | 48 dp each, stacked | Pinch-zoom is standard; buttons help motor-impaired users |
| **Freshness pill** | Bottom-left, 12 dp above sheet | 32 dp high, glass | Always-visible honesty about data age; bottom-left doesn't collide with Google logo (logo moved via map padding) |
| **Compass** | Google Maps built-in, top-left under chips, only when rotated | system | Appears only when needed; tap resets north |
| **Bottom sheet** | Bottom, above nav bar | peek 196 dp | Thumb zone; map keeps upper ~65% of screen |

**Map padding** (`contentPadding`): top = status bar + 56 + 8 + 32 + 16 dp; bottom = sheet peek + nav bar. Camera fits and the Google logo use this padding.

---

## 3. Data freshness (honesty rules)

### 3.1 Principle

> **The map shows the last *known* position, never a claimed live one.** Every position carries its age.

### 3.2 Freshness levels

Thresholds assume uploads every 3 minutes (README A3). They live in server config and are sent to the app — UI never hard-codes them.

| Level | Age of last point | Marker treatment | Label |
|---|---|---|---|
| **Fresh** | ≤ 5 min | Full colour, status ring solid | "1 min ago" |
| **Delayed** | 5–15 min | Full colour, **small clock badge** bottom-right (orange `warning`) | "Delayed · 9 min ago" |
| **Offline** | > 15 min (during duty hours) | Desaturated avatar, **dashed grey ring**, no heading arrow | "Offline · last seen 42 min ago" |
| **Off duty** | Outside duty hours | 50% opacity, hollow ring | "Off duty · last seen 18:05" |

Rules:
- Speed (and heading arrow, Not in v1) shown **only** when Fresh. A stale direction is misinformation. (MUST)
- Offline markers stay at the **last known position**, styled as stale, with the time in the label. They are not removed (the last place is useful) and not animated. (MUST)
- The global freshness pill shows **when the map data was fetched** ("Updated 14:32"), separate from each employee's point age. (MUST)
- If the manager's app itself is offline: pill turns `warning` → "No connection · showing data from 14:32". All markers keep their own ages. (MUST)

### 3.3 Stopped vs Offline — the key difference

| | **Stopped** | **Offline** |
|---|---|---|
| Meaning | Phone is reporting normally; employee is **not moving** | Phone is **not reporting**; we don't know what the employee is doing |
| Data | Fresh points arriving, all within ~75 m | No new points for > 15 min |
| Trust | High — we know where they are **now** | Low — we only know where they **were** |
| Colour | Amber, solid ring | Grey, dashed ring, desaturated avatar |
| Label | "Stopped · 18 min" (duration of current stop) | "Offline · last seen 42 min ago" |
| Manager action | Usually none (customer visit, lunch) | Maybe call — phone off, no signal, app killed |

---

## 4. Markers

### 4.1 Anatomy (zoom ≥ 13)

```
        ▲  heading arrow (moving + fresh only), 10×8 dp,
       ╱ ╲ status colour, white 1.5 dp outline, rotates with bearing
    ╭───────╮
   │ ╭─────╮ │ ← status ring 3 dp (solid / dashed)
   │ │ RD  │ │ ← 2 dp white separator
   │ ╰─────╯ │ ← avatar 36 dp (photo or initials on identity colour)
    ╰───────╯                           ● alert / clock badge 14 dp,
      Rahul   ← name tag (optional, zoom ≥ 15)   top-right / bottom-right
```

| Part | Size | Spec |
|---|---|---|
| Avatar | 36 dp | Photo (centre-crop) or initials (`labelLarge`, white) on identity colour |
| Separator | 2 dp | `#FFFFFF` |
| Status ring | 3 dp | Status marker colour; dashed (4 dp dash, 3 dp gap) when offline |
| Total marker | 46 dp | Anchor at **centre** (not bottom) — the person is *at* that point |
| Heading arrow *(Not in v1)* | 10 × 8 dp | 4 dp outside ring, rotates to `bearing`, flat to map (`flat = true`) |
| Badge | 14 dp circle | Alert: `#DC2626` with white `!`; Delayed: `warning` with white clock |
| Name tag | `labelSmall` on white pill (age label: "Rahul · 2 min"), 20 dp high | Shown at zoom ≥ 15 or when selected; max 14 chars + ellipsis |

### 4.2 Variants

| Variant | Visual |
|---|---|
| Moving | Ring `moving` (arrow Not in v1) |
| Stopped | Ring `stopped` (with white separator for contrast), no arrow, small pause glyph in badge position at zoom ≥ 15 |
| Offline | Avatar 40% saturation, ring dashed `offline`, no arrow |
| Off duty | Whole marker 50% opacity, 1.5 dp hollow ring `#9CA3AF` |
| Alert | Any of above + red badge |
| **Selected** | Scales 46 → **56 dp**, adds 3 dp `primary` outer ring + 8 dp `accentSoft` 30% halo, name tag always visible, drawn on top (`zIndex` max) |
| Low zoom (< 13) | **Dot marker**: 14 dp status-colour circle with 2 dp white border; no avatar (avatars become unreadable and costly) |
| *(Not in v1)* Cluster (< 12, ≥ 2 nearby) | Neutral bubble 36–48 dp (`clusterFill`), white count (`labelMedium`), plus a **mini status bar** under the count showing moving/stopped/offline proportions |

### 4.3 Avatar fallbacks

Photo → initials (first + last name initial) on identity colour → generic person icon on `offline` grey (only if name missing).

---

## 5. Selection and employee panel

| Interaction | Result |
|---|---|
| Tap marker | Select: marker grows, camera eases to it (zoom stays if ≥ 15, else → 16), sheet switches to employee peek (§1.2) |
| Tap map background | Deselect, sheet returns to Team summary |
| Search → pick employee | Same as tap marker |
| Back gesture while selected | Deselect (does not leave screen) |
| *(Not in v1)* Follow toggle (⌖) | Camera keeps selected employee centred on each update; turns off on any manual pan |

### Employee panel (sheet, employee mode)

Peek (220 dp):
1. Row: avatar 40 dp · name (`titleLarge`) · status badge (right)
2. Freshness line: "Updated 1 min ago · ±8 m accuracy · 🔋 64%" (`bodySmall`, `textTertiary`)
3. Bento row (3 equal tiles, 72 dp): distance today · stops · visits
4. Actions: `Call` (tonal), `Route history` (tonal), overflow `⋯` (message, open details)

Half-expanded (~50% height): + current stop/address, last visit, today's timeline (first 5 events).
Full: navigates to **Employee details** instead of growing further (details are not a map task).

---

## 6. Routes

| Rule | Spec |
|---|---|
| Live map shows **today's route only for the selected employee** | Others' routes hidden — 20 overlapping lines is noise |
| Line | 5 dp, employee identity colour, round caps/joins |
| Casing | 7 dp `routeCasing` underneath |
| Direction | Small chevrons every ~100 dp along the line (texture stamp), same colour |
| Data gap (> 10 min) | Dashed `routeGap` straight line between the two points — honest "we don't know the path here" |
| Stops | Numbered circles 24 dp: `stopped` fill, dark number; longest stop has a 2 dp `primary` ring |
| Visits | Customer pin 28 dp (`storefront` icon, `surface` fill, `outline` border), checkmark badge when visit completed |
| Fake-GPS points | **Not** drawn on the route. In Route history only: red ✕ markers when "Show flagged points" is on |
| Start / end | Start: hollow circle 14 dp; End/current: the employee marker |
| Comparing employees (MAY) | Max **3** routes at once in Route history; non-focused at 40% opacity |

---

## 7. Accuracy indicator

- Circle around the **selected** employee only, radius = reported accuracy (m), `accuracyFill` + `accuracyStroke` 1 dp.
- Shown only at zoom ≥ 15 (at lower zoom it's smaller than the marker and meaningless).
- If accuracy > 30 m (poor): stroke becomes dashed, label "Low GPS accuracy ±85 m" in the panel.

---

## 8. Layers (layer button → bottom sheet)

| Option | Default |
|---|---|
| Map type: **Default** / Satellite / Terrain | Default |
| Show: Customer locations | On |
| Show: Name labels | On |

Modal bottom sheet, solid surface (not glass), changes apply immediately (no "Apply" button).

---

## 9. Employee tracking states

Each state lists **map**, **list/panel**, and **data requirement**.

| # | State | Map marker | Panel / list text | Badge / colour | Requires |
|---|---|---|---|---|---|
| 1 | **Moving** | Ring `moving` | "Moving · 24 km/h" | `moving` | ✅ points |
| 2 | **Stopped** | Ring `stopped`, no arrow | "Stopped · 18 min at Demo Store" | `stopped` | ✅ points + stop detection |
| 3 | **Offline** | Dashed grey ring, desaturated, at last known position | "Offline · last seen 42 min ago, near Salt Lake" | `offline` | ✅ last_seen_at |
| 4 | **GPS unavailable** (device location off) | Last known position, offline style + red badge | "Location turned off on phone · since 14:10" | `error` | ✅ heartbeat (Step 12) |
| 5 | **Poor GPS accuracy** | Normal status ring, dashed accuracy circle when selected | "Low GPS accuracy ±85 m" | `warning` text only | ✅ accuracy (only points ≤ 30 m stored; show when latest raw accuracy reported via heartbeat — Step 12) |
| 6 | **Location permission disabled** | Offline style + red badge | "Location permission removed · since 11:02" | `error` | ✅ heartbeat (Step 12) |
| 7 | **Location update delayed** | Full colour + orange clock badge | "Delayed · last update 9 min ago" | `warning` | ✅ last_seen_at |
| 8 | **Selected** | 56 dp, violet ring + lavender halo, name tag, top z-order | Panel in sheet | `primary` | — |
| 9 | **Outside assigned area** | Normal status + red badge; area polygon drawn when selected | "Outside assigned area · 2.4 km away" | `error` | ❌ territories (U2) |
| 10 | **Location sharing disabled** (employee logged out / tracking stopped in app) | No live marker; last position shown only in details | "Tracking stopped by employee · 15:40" | `error` | ✅ heartbeat (Step 12) |
| 11 | **Off duty** (added) | 50% opacity, hollow ring | "Off duty · last seen 18:05" | neutral | ✅ duty hours |
| 12 | **Fake GPS detected** (added) | Status ring + red badge | "Fake GPS app detected · 13:22" | `error` | ✅ `mock_location` alert |

**Priority when several apply** (show the highest in badge and label; list others in panel):
`Fake GPS > Permission disabled > GPS off > Sharing disabled > Outside area > Offline > Delayed > Poor accuracy > Moving/Stopped > Off duty`

---

## 10. Empty, loading and error states on the map

| State | Behaviour |
|---|---|
| First load | Map tiles + **skeleton sheet** (3 grey tiles, shimmer); no markers until data arrives; never show markers from cache without their age |
| No employees on duty | Map centred on office/last area; sheet: illustration-free empty state "No one is on duty right now" + "Duty hours 09:00–19:00" + button "View yesterday" |
| Filter hides everyone | Sheet: "No employees match 'Offline'" + `Clear filter` text button |
| Network error | Freshness pill → warning; snackbar "Couldn't refresh. Retrying…" (auto retry with backoff); markers stay with their ages |
| Map failed to load (no Play Services / key error) | Solid fallback screen: list view of employees with status + "Map unavailable" banner; never a blank screen |
| Location services of manager off | Only affects "my location" long-press → snackbar with "Turn on" action; nothing else changes |

---

## 11. Not in v1

Positions arrive in ~3-min batches and the page polls every 30–60 s, so motion effects would animate guesses, not real movement.

| Cut | Why |
|---|---|
| Marker glide / movement animation | Jumps every few minutes are the truth; a glide invents a path |
| Heading arrow rotation | Bearing from a 3-min-old point is stale direction |
| Live pulse on selected marker | Implies real-time, which the data isn't |
| Focus mode (tilt 45–60°, 3D buildings, fade others) | Decoration; plain pan/zoom to the employee is enough |
| Follow mode | Nothing moves between batches to follow |
| Light + dark map styles | One light style only (02 §4.4) |
| Clustering | ≤ 100 markers render fine without it (README A2) |
