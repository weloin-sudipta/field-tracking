# 2 — Foundations: Colour, Typography, Layout, Elevation, Glass

**v1 scope:** admin PWA uses only §2–3 colours, status colours and §6 typography (via Filament config, 07 §3.3). Employee app uses all tokens except glass. Map items (§4) apply to the admin live map only.

Contrast ratios are WCAG 2.x, measured. Targets: **4.5:1** body text, **3:1** large text (≥ 18.5 sp bold / 24 sp regular), icons, borders and other non-text UI.

---

## 1. Colour principles

| Rule | Level |
|---|---|
| Status colours (moving / stopped / offline / alert) are **only** used to communicate tracking status. Never for decoration, charts of unrelated data, or brand. | MUST |
| The accent (violet) means **interactive or selected**. Never use it for status. | MUST |
| Colour is never the only signal: every status also has a **shape/icon and a text label**. | MUST |
| Text uses the `*Text` variant of a colour (darker in light theme), never the marker fill. | MUST |
| Dynamic colour (Material You) is disabled. | MUST |
| Gradients: none, except the 1 dp highlight on glass panels (§6). | MUST |

---

## 2. Light theme

### 2.1 Brand / interaction

| Token | HEX | Use | Contrast |
|---|---|---|---|
| `primary` | `#7C3AED` | Filled buttons, active nav indicator icon, links, selected marker ring, focus ring, switches | 5.70 on white; white text on it 5.70 |
| `onPrimary` | `#FFFFFF` | Text/icons on `primary` | — |
| `primaryContainer` | `#EDE9FE` | Tonal buttons, selected list row, active nav pill, selected chip | — |
| `onPrimaryContainer` | `#4C1D95` | Text/icons on `primaryContainer` | 9.23 |
| `accentSoft` | `#A78BFA` | **Soft Lavender.** Selection halo on map, focus glow, progress track fill, chart highlight. **Never text, never icons on light** (2.72 on white). | — |

### 2.2 Neutral / secondary

| Token | HEX | Use |
|---|---|---|
| `secondary` | `#475569` | Secondary icons, inactive nav icons |
| `secondaryContainer` | `#E8EBF0` | Secondary tonal buttons, neutral chips, segmented button unselected |
| `onSecondaryContainer` | `#1F2937` | Text on `secondaryContainer` |

### 2.3 Backgrounds and surfaces

| Token | HEX | Use |
|---|---|---|
| `background` | `#F7F8FA` | Screen background behind lists and bento grids |
| `surface` | `#FFFFFF` | Cards, sheets, dialogs, app bars, list rows |
| `surfaceContainerLow` | `#F1F3F6` | Search field fill, input fill, skeleton base |
| `surfaceContainer` | `#ECEEF2` | Pressed/selected row background (when not primary), table header |
| `surfaceContainerHigh` | `#E5E8ED` | Skeleton highlight, drag handle |
| `scrim` | `#0F1115` @ 32% | Behind modal sheets and dialogs |

### 2.4 Text

| Token | HEX | Use | On white | On `background` |
|---|---|---|---|---|
| `textPrimary` (`onSurface`) | `#111827` | Headings, values, primary labels | 17.74 | 16.69 |
| `textSecondary` (`onSurfaceVariant`) | `#4B5563` | Supporting text, descriptions | 7.56 | 7.11 |
| `textTertiary` | `#6B7280` | Timestamps, captions, units — only on `surface`/`background` (4.35 on `surfaceContainerLow`: not allowed there) | 4.83 | 4.55 |
| `textDisabled` | `#9CA3AF` | Disabled text only (exempt from contrast) | 2.54 | — |

### 2.5 Borders

| Token | HEX | Use | Contrast on white |
|---|---|---|---|
| `outline` | `#8A94A3` | Input borders, outlined buttons, checkbox borders (functional, must be visible) | 3.07 |
| `outlineVariant` | `#E5E7EB` | Card borders, dividers (decorative) | — |

### 2.6 Semantic (non-tracking) feedback

Used in forms, snackbars, banners — **never on the map**.

| Role | Main (text/icon) | Container | On container | Contrast main/white · on-container |
|---|---|---|---|---|
| Success | `#0F7A4F` | `#E3F5EC` | `#0F7A4F` | 5.36 · 4.73 |
| Warning | `#C2410C` | `#FFF1E6` | `#C2410C` | 5.18 · 4.68 |
| Error | `#DC2626` | `#FDE8E8` | `#7F1D1D` | 4.83 · 8.53 |
| Info | `#2563EB` | `#E6EEFD` | `#1E40AF` | 5.17 · 7.48 |

Warning is **orange**, deliberately different from the **amber** "stopped" status, so "something needs attention" is never confused with "employee is stopped".

---

## 3. Tracking status colours

Each status has three tokens: **marker** (fill on map), **text** (labels on light surfaces), **container** (badge background).

### 3.1 Light theme

| Status | Marker fill | Glyph on marker | Text | Container | Notes |
|---|---|---|---|---|---|
| Moving | `#16A36A` | `#FFFFFF` (3.24, icon OK) | `#0F7A4F` (5.36) | `#E3F5EC` | |
| Stopped | `#D99A32` | `#3D2A06` (5.62) | `#8A5A0F` (5.92) | `#FBF1DF` | Fill is 2.44 on white → marker **MUST** have a 2 dp white border + dark glyph; never use fill as text |
| Offline | `#718096` | `#FFFFFF` (4.02) | `#4A5568` (7.53) | `#EDF0F4` | |
| Alert | `#DC2626` | `#FFFFFF` (4.83) | `#DC2626` (4.83) | `#FDE8E8` | Fake GPS, GPS off, permission off |
| Off duty | `#9CA3AF` hollow | — | `#4B5563` (7.1 on container) | `#F1F3F6` | Outline-only marker; not a problem state |

### 3.2 Dark theme

| Status | Marker fill | Glyph | Text | Container |
|---|---|---|---|---|
| Moving | `#34D399` | `#0F1115` (9.83) | `#34D399` (8.97 on surface) | `#12352A` |
| Stopped | `#F2B95A` | `#0F1115` (10.67) | `#F2B95A` (9.74) | `#3A2C12` |
| Offline | `#A0AEC0` | `#0F1115` (8.38) | `#A0AEC0` (7.65) | `#262B33` |
| Alert | `#F87171` | `#0F1115` | `#F87171` (6.24) | `#3B1A1A` |
| Off duty | `#6B7280` hollow | — | `#9CA3AF` (6.79) | `#20242C` |

### 3.3 Status → shape (colour-independent)

| Status | Marker shape | Icon (Material Symbols Rounded) | Label |
|---|---|---|---|
| Moving | Avatar + **heading arrow** outside ring | `navigation` | "Moving · 24 km/h" |
| Stopped | Avatar + **solid ring**, no arrow | `pause_circle` | "Stopped · 18 min" |
| Offline | Avatar **desaturated** + **dashed ring** | `cloud_off` | "Offline · last seen 42 min ago" |
| Alert | Avatar + ring + **red badge with `!`** top-right | `error` | "GPS off" / "Fake GPS" |
| Off duty | Avatar **50% opacity**, thin hollow ring | `bedtime` | "Off duty" |

A colour-blind manager can tell every state apart by shape alone.

---

## 4. Map marker and identity colours

### 4.1 Selection

| Token | Value | Use |
|---|---|---|
| `markerSelectedRing` | `primary` `#7C3AED` (dark: `#C4B5FD`) | 3 dp ring around selected marker |
| `markerSelectedHalo` | `accentSoft` `#A78BFA` @ 30% | 8 dp soft halo outside ring |
| `markerBorder` | `#FFFFFF` (both themes) | 2 dp separator between avatar and status ring; keeps markers readable on any map tile |

### 4.2 Employee identity palette

Identity colour = the employee's avatar background (initials) and **route line**. Chosen to be distinguishable from all status colours and from the violet selection colour. White initials pass on all (≥ 4.6:1).

| Token | HEX | White text |
|---|---|---|
| `identity1` Blue | `#2563EB` | 5.17 |
| `identity2` Pink | `#DB2777` | 4.60 |
| `identity3` Cyan | `#0E7490` | 5.36 |
| `identity4` Indigo | `#4338CA` | 7.90 |
| `identity5` Fuchsia | `#A21CAF` | 6.32 |
| `identity6` Brown | `#78350F` | 9.07 |

Assigned in order by employee ID (`id % 6`). Admin may override but **MUST** pick from this list (green, amber, grey, red, violet are blocked). With more than 6 employees colours repeat — acceptable because identity is primarily the **avatar + name**; colour is secondary. Only the selected employee's route is drawn at full strength (03-map §6).

### 4.3 Map overlay colours

| Token | Light | Dark | Use |
|---|---|---|---|
| `routeCasing` | `#FFFFFF` | `#0F1115` | 2 dp wider line under every route for contrast against roads |
| `routeGap` | `#9CA3AF` dashed | `#6B7280` dashed | Segment with no data (> 10 min gap) |
| `accuracyFill` | `#7C3AED` @ 10% | `#C4B5FD` @ 12% | Accuracy circle |
| `accuracyStroke` | `#7C3AED` @ 40% | `#C4B5FD` @ 45% | Accuracy circle border |
| `geofenceFill` | `#2563EB` @ 8% | `#60A5FA` @ 10% | Customer / assigned area |
| `geofenceStroke` | `#2563EB` @ 50%, 1.5 dp dashed | `#60A5FA` @ 50% | |
| `clusterFill` *(Not in v1 — no clustering)* | `#111827` | `#F3F4F6` | Cluster bubble (neutral, so it is not mistaken for a status) |
| `clusterText` | `#FFFFFF` | `#111827` | |

### 4.4 Map style

Custom Google Maps style. **v1: light column only** (one style; dark map style Not in v1).

| Feature | Light | Dark |
|---|---|---|
| Land | `#F2F3F5` | `#15181D` |
| Water | `#D6E4F0` | `#0E1A26` |
| Roads (major) | `#FFFFFF`, stroke `#E2E5EA` | `#2A2F38` |
| Roads (minor) | `#FFFFFF` | `#20242C` |
| Road labels | `#6B7280` | `#8A93A3` |
| Parks | `#E3EFE5` (desaturated, lighter than moving green) | `#16221A` |
| POI icons/business labels | **hidden** | **hidden** |
| Transit | hidden | hidden |
| Buildings (zoom ≥ 17) | `#E8EAEE` | `#1D2127` |

Parks are deliberately pale so they never read as "moving" green.

---

## 5. Dark theme (non-status roles)

| Token | HEX | Contrast |
|---|---|---|
| `background` | `#0F1115` | |
| `surface` | `#181B21` | |
| `surfaceContainerLow` | `#1C2027` | |
| `surfaceContainer` | `#20242C` | |
| `surfaceContainerHigh` | `#2A2F38` | |
| `primary` | `#C4B5FD` | 9.34 on surface |
| `onPrimary` | `#1F1147` | 9.25 on primary |
| `primaryContainer` | `#3B2A6B` | |
| `onPrimaryContainer` | `#EDE9FE` | 10.23 |
| `accentSoft` | `#A78BFA` | 6.34 on surface (usable as icon in dark) |
| `secondaryContainer` | `#2A2F38` | |
| `onSecondaryContainer` | `#E5E7EB` | |
| `textPrimary` | `#F3F4F6` | 15.67 on surface |
| `textSecondary` | `#D1D5DB` | 11.70 |
| `textTertiary` | `#9CA3AF` | 6.79 |
| `textDisabled` | `#6B7280` | — |
| `outline` | `#727B8A` | 4.04 |
| `outlineVariant` | `#2A2F38` | — |
| Success / Warning / Error / Info | `#34D399` / `#FB923C` / `#F87171` / `#60A5FA` | all ≥ 6.2 on surface |
| `scrim` | `#000000` @ 50% | |

Dark theme follows the system setting by default; Settings screen offers System / Light / Dark.

---

## 6. Typography

### 6.1 Families

| Family | Role | Weights bundled |
|---|---|---|
| **Manrope** | Headings, screen titles, sheet titles, large display numbers on dashboard hero | 600 SemiBold, 700 Bold |
| **Inter** | Everything else: body, labels, buttons, stats, map labels, timestamps | 400 Regular, 500 Medium, 600 SemiBold |

Both are open-source (SIL OFL) and **bundled in `res/font`** as static TTFs (not downloadable fonts) so the first screen never renders in a fallback font. Approx. size: 5 files ≈ 450 KB.

**Numbers MUST use Inter with tabular figures (`tnum`)** so values don't jitter when they update (12.4 km → 12.7 km).

### 6.2 Type scale

| Token | Family | Weight | Size (sp) | Line height (sp) | Letter spacing (em) | Use |
|---|---|---|---|---|---|---|
| `displaySmall` | Manrope | 700 | 32 | 40 | -0.01 | Single hero number (team total km) — max one per screen |
| `headlineMedium` | Manrope | 700 | 24 | 32 | -0.01 | Large top-app-bar title (top-level screens) |
| `headlineSmall` | Manrope | 600 | 20 | 28 | 0 | Section headers, dialog titles |
| `titleLarge` | Manrope | 600 | 18 | 24 | 0 | Sheet titles, employee name in details, card titles |
| `titleMedium` | Inter | 600 | 16 | 24 | 0.005 | List item primary text, small top-app-bar title |
| `titleSmall` | Inter | 500 | 14 | 20 | 0.007 | Card subtitles, tab labels |
| `bodyLarge` | Inter | 400 | 16 | 24 | 0 | Paragraphs, input text |
| `bodyMedium` | Inter | 400 | 14 | 20 | 0.01 | Default body, list secondary text |
| `bodySmall` | Inter | 400 | 12 | 16 | 0.02 | Helper text, captions, timestamps |
| `labelLarge` | Inter | 600 | 14 | 20 | 0.01 | Buttons, nav labels |
| `labelMedium` | Inter | 500 | 12 | 16 | 0.03 | Chips, status badges |
| `labelSmall` | Inter | 500 | 11 | 16 | 0.04 | Marker name tags, cluster counts, units — **smallest allowed size** |
| `statLarge` | Inter `tnum` | 600 | 28 | 34 | -0.01 | Bento primary metric |
| `statMedium` | Inter `tnum` | 600 | 20 | 26 | 0 | Bento secondary metric, list metric |
| `statSmall` | Inter `tnum` | 500 | 14 | 20 | 0 | Inline metric in rows ("12.4 km") |

### 6.3 Rules

| Rule | Level |
|---|---|
| Max **3 type sizes** in any single card. | MUST |
| Units are smaller and lighter than the value: `12.4` (`statLarge`, `textPrimary`) + ` km` (`bodySmall`, `textTertiary`). | MUST |
| Never below 11 sp. Never all-caps for more than 2 words. | MUST |
| Manrope never for body text or numbers in rows (it is wider, and its figures are proportional). | MUST |
| Timestamps: relative when < 24 h ("4 min ago"), absolute otherwise ("3 Dec, 14:05"). 24-hour or 12-hour follows the device setting. | MUST |

### 6.4 Font scaling and accessibility

- All sizes in **sp**, never dp, so system font size applies.
- Layouts MUST work at **200%** font scale (Android 14 non-linear scaling): text wraps, containers grow, nothing truncates mid-number.
- Bento tiles switch from 2 columns to **1 column** when `fontScale ≥ 1.5`.
- Map marker name tags are capped at **1.3×** scaling (they are bitmap-rendered labels on the map; larger would cover the map). Full name is always available in the selected-employee panel, which scales fully.
- Minimum touch targets unaffected by font scale (48 dp).

---

## 7. Spacing

**4 dp base unit.** Only these values are allowed:

| Token | dp | Typical use |
|---|---|---|
| `space0` | 0 | |
| `space1` | 2 | Icon-to-badge offset |
| `space2` | 4 | Icon-to-label inside chips, tight stacks |
| `space3` | 8 | Between related items (label ↔ value), chip gaps |
| `space4` | 12 | **Bento grid gap**, list row vertical padding |
| `space5` | 16 | **Screen margin (phone)**, card padding, between map controls and edge |
| `space6` | 20 | Sheet content horizontal padding on large phones (optional) |
| `space7` | 24 | **Screen margin (tablet)**, between sections |
| `space8` | 32 | Large section gaps, empty-state spacing |
| `space9` | 40 | |
| `space10` | 48 | Top of empty states, login form top padding |

---

## 8. Layout

### 8.1 Window size classes (Material adaptive) — Not in v1

v1 app is phone portrait single column (16 dp margins); admin layout is Filament's.

| Class | Width | Devices | Navigation | Margins | Columns |
|---|---|---|---|---|---|
| Compact | < 600 dp | Phones portrait | Bottom **Navigation bar** | 16 dp | 4 |
| Medium | 600–839 dp | Foldables, small tablets, phone landscape | **Navigation rail** | 24 dp | 8 |
| Expanded | ≥ 840 dp | Tablets landscape | **Navigation rail** (or drawer ≥ 1200 dp) | 24 dp | 12 |

### 8.2 Layout patterns — when to use which

| Pattern | Use when | Don't use when |
|---|---|---|
| **Map-first** (full-bleed map + floating controls + sheet) | Screen's main question is "where" (Live map, Route history, Visit monitoring) | Data is tabular or form-based |
| **Bento grid** | Several summary metrics of **different importance** (Dashboard sheet, Employee summary, Daily summary) | Items are homogeneous (lists), forms, long text |
| **List** | Many items of the same type, scanned vertically (Team, Alerts, Attendance) | Fewer than ~3 items with different meaning |
| **Card stack** | Few heterogeneous blocks on a scrolling page (Employee details sections, Settings groups) | Inside the map area (except the selected-employee panel) |
| **Bottom sheet** | Contextual detail that must keep the map visible | Primary navigation, long forms |
| **List-detail** (2-pane) | Medium/Expanded only: Team + details, Alerts + map | Compact (use navigation instead) |

### 8.3 Bento grid spec — Not in v1

Admin: Filament stats widgets only (native). App Home: plain row of 04§8 tiles, no grid system.

```
Compact (360–599 dp), 4-col grid, margin 16, gap 12
┌──────────────────────────────┐
│ ┌───────────────┬──────────┐ │
│ │   2×1 (wide)  │ 1×1      │ │   cell height: 88 dp (1 row)
│ │ 12 Moving     │ 3 Stop   │ │   wide tile:  2 of 3 columns  (or 4/4)
│ ├──────┬────────┴──────────┤ │
│ │ 1×1  │    2×1            │ │
│ │ 2 Off│  184 km today     │ │
│ └──────┴───────────────────┘ │
└──────────────────────────────┘
```

| Property | Value |
|---|---|
| Columns (phone) | 3 logical bento columns inside the 4-col grid width |
| Row unit height | 88 dp (single), 188 dp (double = 2×88 + 12 gap) |
| Gap | 12 dp horizontal and vertical |
| Tile padding | 16 dp |
| Tile radius | 16 dp |
| Tile surface | `surface`, 1 dp `outlineVariant` border, no shadow |
| Max tiles visible in sheet peek | 4 |
| Tile content | 1 label (`labelMedium`, `textSecondary`) + 1 value (`statLarge` or `statMedium`) + optional 1 trend/caption (`bodySmall`) |
| Tablet side pane | 2 columns, pane width 360 dp |
| fontScale ≥ 1.5 | 1 column, tiles auto-height |

**Importance → size:** most important metric = widest tile, top-left. Never more than **one** 2×2 tile per grid.

### 8.4 Floating controls on map — Not in v1 (archived manager app; admin map layout in 03-map / Step 14)

```
┌──────────────────────────────────────┐  ← status bar inset
│ [≡/←]  [ 🔍 Search employee      ][👤]│  search bar: top, 16 dp margins,
│                                      │  56 dp height, full width - 32
│ [All] [Moving] [Stopped] [Offline] → │  chips row: 8 dp below search, scrolls
│                                  ┌──┐│
│                                  │🗺 ││  control column: right edge, 16 dp,
│                                  ├──┤│  starts 16 dp below chips
│                                  │◎ ││  48×48 dp buttons, 8 dp apart
│            MAP                   └──┘│
│                                      │
│                                  ┌──┐│
│                                  │ +││  zoom: optional (pinch is primary),
│                                  │ −││  above sheet, right edge
│                                  └──┘│
├──────────────── ▬▬ ──────────────────┤  bottom sheet peek
│  bento summary                        │
└──────────────────────────────────────┘  ← navigation bar inset
```

Rules: controls hug **edges and corners only**; the **centre 60% of the map is never covered** in the default state.

### 8.5 Corner radius

| Token | dp | Used by |
|---|---|---|
| `radiusXs` | 4 | Tooltip, inline code, tiny tags |
| `radiusSm` | 8 | Chips, status badges, small thumbnails |
| `radiusMd` | 12 | Text fields, list item selected background, snackbar |
| `radiusLg` | 16 | **Cards, bento tiles, map control buttons, FAB** |
| `radiusXl` | 28 | **Bottom sheet top corners, dialogs, search bar** |
| `radiusFull` | 999 | Buttons (pill), avatars, markers, toggle pills |

**One radius per component type.** Nested elements use a smaller radius: inner radius = outer radius − padding (min 4).

### 8.6 Safe areas and insets

- App is **edge-to-edge** (default on Android 15+, enable on older).
- *(Not in v1 — no app map)* Map draws **behind** status and navigation bars.
- Floating controls are offset by `WindowInsets.safeDrawing` (status bar, display cutout, navigation bar) **plus** their margin.
- Map `contentPadding` = top controls height + bottom sheet peek height, so the camera centre, "my location" and Google logo stay in the visible area.
- Lists use `contentPadding` with `navigationBars` inset at the bottom so the last item can scroll above the gesture bar.
- Status bar icons: dark on light theme, light on dark theme; on the map screen follow the **map style** theme.

---

## 9. Elevation and shadow

Soft minimalism: **flat by default, shadow only when floating over the map or modal.**

| Level | Token | Shadow | Used by |
|---|---|---|---|
| 0 | `elev0` | none, 1 dp `outlineVariant` border | Cards and bento tiles on `background`, list rows |
| 1 | `elev1` | 1 dp, spot `#1A1F2C` @ 8% | App bar when content scrolls under it |
| 2 | `elev2` | 4 dp, spot @ 10%, ambient @ 6% | Map controls, chips on map, search bar |
| 3 | `elev3` | 8 dp, spot @ 12%, ambient @ 6% | Selected-employee panel, FAB |
| 4 | `elev4` | 12 dp, spot @ 14%, ambient @ 8% | Bottom sheet (over map), dialogs, menus |

Dark theme: shadows are barely visible, so floating elements also get `surfaceContainerHigh` fill or a 1 dp `#FFFFFF` @ 8% border to separate.

---

## 10. Glass guidelines — Not in v1

No glass in v1 (admin = Filament solid panels; app has no map). §10.1–10.4 (recipe, blur API rules, max 4 glass) kept for reference only.

### 10.1 Where

| ✅ Allowed (only over the map) | ❌ Forbidden |
|---|---|
| Floating search bar | Bottom sheet body |
| Map control buttons column | Tables, forms, lists |
| Filter chip row on map | Employee details, reports |
| Selected-employee mini panel | Dialogs, menus, snackbars |
| Route playback control bar | Any screen without a map behind |

### 10.2 Recipe

| Property | Light | Dark |
|---|---|---|
| Fill | `#FFFFFF` @ **86%** | `#181B21` @ **84%** |
| Border | 1 dp `#FFFFFF` @ 70% (top highlight) + 1 dp `#111827` @ 6% (outer) | 1 dp `#FFFFFF` @ 10% |
| Shadow | `elev2` (controls) / `elev3` (panels) | same |
| Blur | **24 dp** when supported (see 10.3), else none | same |
| Radius | `radiusLg` 16 (controls, panels), `radiusXl` 28 (search bar) | same |
| Text | `textPrimary` / `textSecondary` only (no `textTertiary` on glass) | same |

Contrast check (worst case: black map tile behind 86% white fill → effective `#DBDBDB`): `#111827` = **12.81:1** ✅. Dark (worst case white behind 84% `#181B21` → ≈ `#2E3138`): `#F3F4F6` = **11.83:1** ✅.

### 10.3 Blur — what actually works on Android

| Situation | Real blur? | Do this |
|---|---|---|
| Panel over **Google Map** (MapView = separate SurfaceView) | **No** — map pixels cannot be sampled by Compose blur | Translucent fill only (recipe above). This is the **default**. |
| Panel over **Compose content** (e.g. list scrolling under top bar), API 31+ | Yes, via backdrop-blur library (e.g. Haze) | MAY use 24 dp blur |
| API < 31 | No `RenderEffect` | Raise fill opacity to **94%** |
| Battery saver on / "Reduce transparency"-style accessibility need / `fontScale ≥ 1.5` | — | Use **solid** `surface` (100%) |

**Glass MUST look correct with blur disabled.** Blur is an enhancement, never a requirement.

### 10.4 Performance

- Max **4 glass elements** visible at once.
- No animated blur radius; no glass on scrolling list items.
- Translucent surfaces over the map are cheap (alpha compositing only); never stack glass on glass.
