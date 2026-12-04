# 4 — Component Library

All components are built on **Material 3 Compose** components, themed by our tokens. Build a custom component only where M3 has none (marker, bento tile, freshness pill, route indicator).

**Shared interaction states** (all interactive components, from M3 state layers):

| State | Treatment |
|---|---|
| Pressed | State layer `onSurface`/`onPrimary` @ 10% + ripple |
| Focused (keyboard/D-pad/switch access) | 2 dp `primary` focus ring, 2 dp offset |
| Dragged | State layer @ 16%, elevation +1 level |
| Disabled | Container @ 12% `onSurface`, content @ 38% `onSurface`; not focusable |
| Selected | `primaryContainer` fill, `onPrimaryContainer` content |

**Shared accessibility rules:** touch target ≥ **48 × 48 dp** (visual may be smaller, padded via `minimumInteractiveComponentSize`); every icon-only control has a `contentDescription`; status always as text in semantics.

---

## 1. Primary button

| | |
|---|---|
| Purpose | The single main action on a screen/sheet (Sign in, Save, Export) |
| Base | M3 `Button` (filled) |
| Size | Height **48 dp** (above M3's 40 for field use), min width 96 dp; full-width in forms |
| Padding | 24 dp horizontal; 8 dp icon-label gap; icon 18 dp |
| Colour | `primary` fill, `onPrimary` text |
| Type | `labelLarge` |
| Radius | `radiusFull` |
| States | Shared; **Loading**: label replaced by 20 dp circular progress (`onPrimary`), button keeps width, not clickable |
| A11y | Max **one** primary button per screen/sheet; loading state announces "Signing in" via `stateDescription` |

## 2. Secondary button

| | |
|---|---|
| Purpose | Supporting actions (Route history, Call, Cancel) |
| Variants | **Tonal** (`FilledTonalButton`, `secondaryContainer`/`onSecondaryContainer`) — default secondary; **Outlined** (1 dp `outline`, `primary` text) — for "Cancel"-type neutral actions; **Text** (`primary` text) — lowest emphasis, in dialogs and empty states |
| Size / type / radius | Same as primary (48 dp, `labelLarge`, full) |

## 3. Icon button

| | |
|---|---|
| Purpose | Compact actions in app bars, cards, map |
| Variants | Standard (app bars), **Map control** (custom: 48 dp square, `radiusLg`, glass, `elev2`) |
| Size | Icon 24 dp; target 48 dp |
| Colour | Icon `textSecondary`; active/toggled: `primary` icon on `primaryContainer` |
| A11y | `contentDescription` mandatory ("Map layers", "Fit all employees"); toggles expose `toggleableState` |

## 4. Search field

| | |
|---|---|
| Purpose | Find an employee (map, team list) |
| Base | M3 `SearchBar` / `DockedSearchBar` |
| Size | 56 dp high, radius 28 |
| On map | Glass recipe; leading `search` icon, trailing manager avatar 32 dp |
| Elsewhere | `surfaceContainerLow` fill, no border |
| Type | Input `bodyLarge`; placeholder `bodyLarge` `textSecondary` "Search employee" (`textTertiary` is only 4.35:1 on `surfaceContainerLow`) |
| Behaviour | Tap → expands to full-screen search (solid surface) with recent searches + live results (avatar, name, status badge, last seen). Matches name and phone. |
| A11y | `Role` search; results count announced ("5 results") |

## 5. Employee card / row

| | |
|---|---|
| Purpose | One employee in lists (Team, search results, side pane) |
| Base | M3 `ListItem` |
| Size | Min height **72 dp**; padding 16 horizontal, 12 vertical |
| Layout | Leading avatar 40 dp · headline name (`titleMedium`) · supporting "Stopped · Demo Store" (`bodyMedium` `textSecondary`) · trailing: status badge over freshness (`bodySmall` `textTertiary`, "3 min") |
| Optional metric | Distance today (`statSmall`) under the badge in Team list |
| Surface | `surface`, divider `outlineVariant` inset 72 dp |
| States | Shared; selected (tablet list-detail): `primaryContainer` @ 60% background, `radiusMd` inset 8 dp |
| A11y | Whole row one focusable node: "Rahul Das, Moving, 24 kilometres per hour, updated 1 minute ago" |

## 6. Employee avatar

| Size token | dp | Use |
|---|---|---|
| `avatarXs` | 24 | Inline mentions, chips |
| `avatarSm` | 32 | Search bar (manager), compact rows |
| `avatarMd` | 40 | List rows, sheet header |
| `avatarLg` | 64 | Employee details header |
| `avatarMarker` | 36 | Inside map marker |

Circle; photo centre-crop; fallback initials (`labelLarge` at 40 dp, scale proportionally) white on identity colour. **Optional status dot** (lists): 12 dp status colour with 2 dp `surface` border, bottom-right. A11y: decorative inside rows (name already read); standalone avatar has `contentDescription` = name.

## 7. Status badge

| | |
|---|---|
| Purpose | Show tracking status in text form |
| Size | Height 24 dp; padding 8 horizontal; icon 14 dp + 4 dp gap + label |
| Colour | Status `container` fill + status `text` colour for icon & label |
| Type | `labelMedium` |
| Radius | `radiusSm` 8 |
| Content | Icon + word: `navigation` Moving · `pause_circle` Stopped · `cloud_off` Offline · `error` Alert-name · `bedtime` Off duty · `schedule` Delayed |
| A11y | Not interactive; text is read (never icon-only) |

## 8. Statistic (Bento) tile

| | |
|---|---|
| Purpose | One metric in a bento grid |
| Size | 1×1: 88 dp high; 2×1: 2 columns wide; 2×2: 188 dp high (max one per grid) |
| Padding | 16 dp |
| Layout | Top: label (`labelMedium` `textSecondary`) + optional 16 dp icon (status colour only if tile is about that status) · Bottom: value (`statLarge` 1×1-wide / `statMedium` small) + unit (`bodySmall` `textTertiary`) · optional trend line (`bodySmall`: "▲ 12% vs yesterday", success/error text colour) |
| Surface | `surface`, 1 dp `outlineVariant`, `radiusLg`, `elev0` |
| Interaction | Tappable tiles open the related filtered view (e.g. "3 Stopped" → map filtered to Stopped); show `chevron_right` 16 dp top-right only if tappable |
| States | Loading: skeleton blocks for label and value; Error: value "—" + `bodySmall` "Unavailable" |
| A11y | Single node: "Moving, 12 employees, button" |

## 9. Map marker

Spec in **03-map §4**. Implementation: rendered to `BitmapDescriptor` once per `(employeeId, status, freshness, selected, photoVersion, theme)` and cached (LRU, 200 entries). Not a live Composable per frame.

## 10. Route indicator

| | |
|---|---|
| Purpose | Show a route's identity and summary outside the map (route history list, legend) |
| Size | 40 dp high row: 24 × 4 dp line swatch (identity colour, `radiusFull`) + name (`titleSmall`) + distance (`statSmall`) + duration (`bodySmall` `textTertiary`) |
| Map line | Spec in 03-map §6 |
| A11y | Swatch decorative |

## 11. Bottom navigation (Navigation bar)

| | |
|---|---|
| Base | M3 `NavigationBar` (Compact) / `NavigationRail` (Medium+) via `NavigationSuiteScaffold` |
| Items | **Live · Team · Attendance · Visits · Alerts** (5 max) |
| Size | 80 dp + navigation bar inset |
| Colour | `surface`; active indicator pill `primaryContainer` (64 × 32 dp), active icon `onPrimaryContainer`, inactive icon `secondary`, labels always visible (`labelMedium`) |
| Badge | Alerts: M3 `Badge` with unread count (`error` fill), max "99+" |
| Icons | Material Symbols Rounded, filled when active, outlined when inactive: `map`, `group`, `event_available`, `storefront`, `notifications` |
| Behaviour | Re-tap active item → scroll to top / reset map to fit-all |
| A11y | "Alerts, 3 unread, tab 5 of 5" |

## 12. Bottom sheet

| | |
|---|---|
| Base | M3 `BottomSheetScaffold` (standard, map screens) / `ModalBottomSheet` (pickers, layers, filters) |
| Radius | 28 dp top corners |
| Surface | **Solid** `surface` (never glass); `elev4` over map |
| Drag handle | 32 × 4 dp, `outline` @ 40%, 22 dp top padding total; visible always |
| Detents (map) | Peek 196 dp (team) / 220 dp (employee) · Half 50% · Full (only team list; employee → navigates to details) |
| Content padding | 16 dp sides, nav-bar inset at bottom |
| Behaviour | Swipe or tap handle to cycle; back gesture collapses one level; map stays interactive at Peek and Half |
| A11y | Handle has actions "Expand" / "Collapse"; sheet title is a heading |

## 13. Dialog

| | |
|---|---|
| Base | M3 `AlertDialog` |
| Use | Only for decisions that block: confirm destructive actions (Force logout, Delete), permission explanations |
| Size | Width 280–560 dp; padding 24 dp; radius 28 |
| Type | Title `headlineSmall`; body `bodyMedium` `textSecondary` |
| Buttons | Text buttons, right-aligned; confirm on right; destructive confirm uses `error` text |
| A11y | Focus moves to title; back = cancel |

## 14. Snackbar

| | |
|---|---|
| Use | Brief, non-blocking feedback ("Report exported", "Couldn't refresh") |
| Base | M3 `Snackbar` |
| Position | Above bottom sheet peek / nav bar, 16 dp margins |
| Surface | Inverse surface (`#1F2937` light / `#E5E7EB` dark), radius 12 |
| Type | `bodyMedium`; action `labelLarge` in `inversePrimary`: `#A78BFA` on `#1F2937` (light theme, 5.39) / `#6D28D9` on `#E5E7EB` (dark theme, 5.74) |
| Duration | 4 s; with action 8 s; errors with Retry stay until dismissed or retried |
| A11y | Announced as polite live region |

## 15. Filter chips

| | |
|---|---|
| Base | M3 `FilterChip` |
| Size | 32 dp high; padding 12 dp; 8 dp gap |
| Radius | 8 dp |
| Unselected | `surface` (or glass on map), 1 dp `outline` @ 50% border, `textSecondary` label |
| Selected | `primaryContainer`, no border, leading check 18 dp, `onPrimaryContainer` |
| Status chips | Leading 8 dp status dot + count: "● Moving 12" — the dot is the only status colour; chip itself stays neutral/violet |
| Type | `labelMedium` |
| Behaviour | Single-select for status (All/Moving/Stopped/Offline/Alerts) on map; multi-select in reports |

## 16. Date selector

| | |
|---|---|
| Purpose | Choose day/range (route history, attendance, reports) |
| Inline | Row: `chevron_left` · date button "Today, 4 Dec" (`titleSmall`) · `chevron_right` — 48 dp high; right chevron disabled on today |
| Picker | M3 `DatePicker` in modal sheet; range picker for reports; quick chips: Today · Yesterday · Last 7 days · This month |
| Limits | Max past date = data retention (U7); future dates disabled |
| A11y | "Previous day", "Next day"; date announced in full ("Thursday, 4 December 2026") |

## 17. Attendance card / row

| | |
|---|---|
| Purpose | One employee's attendance for a day |
| Layout (row, 72 dp) | Avatar 40 · name + "In 09:12 · Out 18:40" (`bodyMedium`, `tnum`) · trailing: worked hours `statSmall` + state badge |
| States | Present (success badge "Present"), Late (warning badge "Late 32 min"), Absent (error badge "Absent"), On leave (neutral badge), Not checked out (warning "No check-out") |
| Expand | Tap → sheet: check-in/out selfies (64 dp thumbnails, `radiusSm`), map snippet (static 120 dp, solid) with in/out pins, distance from office |
| Note | Attendance badges are **semantic colours**, not tracking status colours |

## 18. Location history card (timeline)

| | |
|---|---|
| Purpose | Chronological events of a day (route history sheet, employee details) |
| Layout | Vertical timeline: 24 dp left rail with 2 dp line (`outlineVariant`) and event nodes; content 16 dp right |
| Event types | **Stop** (amber node 12 dp, "Stopped 32 min · Demo Store · 10:05–10:37"), **Visit** (storefront node, "Visit · Demo Store · Order ₹12,400"), **Drive** (line segment with "Drove 8.4 km · 22 min", no node), **Check-in/out** (primary node), **Gap** (dashed rail, "No data 11:20–11:45"), **Alert** (red node) |
| Type | Time `labelMedium` `tnum` `textTertiary`; title `titleSmall`; detail `bodySmall` |
| Interaction | Tap event → map focuses that segment/point |
| A11y | Each event one node, read in order; gap events are read ("No location data for 25 minutes") |

## 19. Loading state

| Context | Pattern |
|---|---|
| Screen first load | **Skeleton** matching final layout (blocks `surfaceContainerLow`, shimmer to `surfaceContainerHigh`, 1200 ms loop) |
| Refresh | M3 `PullToRefreshBox` indicator; content stays visible |
| Inline action | Button loading state (§1) |
| Map data | Freshness pill shows `CircularProgressIndicator` 14 dp + "Updating…" |
| Rule | No full-screen spinners after first load; never block the map |
| A11y | Skeleton container: `contentDescription` "Loading"; shimmer disabled when animations off |

## 20. Empty state

| | |
|---|---|
| Layout | Centred in available space; 48 dp top padding; icon 48 dp `textTertiary` (Material Symbol, no illustrations); title `titleMedium`; body `bodyMedium` `textSecondary` max 2 lines; optional one text/tonal button |
| Copy rule | Say **what's empty and why**, then what to do: "No visits today · Visits appear when employees check in at a customer." |

## 21. Error state

| Severity | Pattern |
|---|---|
| Field validation | M3 text field error: `error` outline + supporting text below |
| Recoverable (network) | Inline banner at top of content: `warning` container, icon, message, `Retry` text button; data below stays visible |
| Blocking (screen failed, no cached data) | Empty-state layout with `error` icon, "Couldn't load attendance", body with reason, `Retry` tonal button |
| Session expired (401) | Dialog "Signed out · Your session ended. Sign in again." → Login |
| Rule | Never show raw exception text; always offer Retry where it makes sense |
