# 6 — Native Android Implementation, Motion, Accessibility

**v1 scope:** employee app only (Compose, **no map**). Sections marked **Not in v1** were written for the archived native manager app (admin is PWA, PLAN §10) and are kept for reference only.

## 1. Stack

| Concern | Choice |
|---|---|
| Language / UI | Kotlin, **Jetpack Compose**, **Material 3** (`androidx.compose.material3`) |
| Adaptive layout | **Not in v1** — phone single column only (was `NavigationSuiteScaffold`, `ListDetailPaneScaffold`) |
| Map | **Not in v1** — the app has no map |
| Icons | Material Symbols **Rounded** (vector drawables, weight 400, fill 0/1) |
| Fonts | Manrope + Inter static TTFs in `res/font` |
| Images | Coil (avatars, selfies) |
| Min SDK | 26 |

Dynamic colour **off**: `MaterialTheme(colorScheme = trackerLightColors / trackerDarkColors)` from tokens (07-rules-tokens §3).

---

## 2. Theme wiring (Compose)

```kotlin
@Composable
fun TrackerTheme(darkTheme: Boolean = isSystemInDarkTheme(), content: @Composable () -> Unit) {
    val colors = if (darkTheme) TrackerDarkColors else TrackerLightColors
    val ext = if (darkTheme) TrackerDarkExtended else TrackerLightExtended   // status, identity
    CompositionLocalProvider(LocalTrackerColors provides ext) {
        MaterialTheme(
            colorScheme = colors,
            typography = TrackerTypography,
            shapes = TrackerShapes,
            content = content,
        )
    }
}
```

- M3 roles cover brand/neutral/error. **Status and identity** colours live in `LocalTrackerColors` (M3 has no slots for them).
- Components read only tokens — no HEX literals in feature code (lint check: forbid `Color(0x` outside `theme/`).

---

## 3. Edge-to-edge, system bars, insets

| Rule | Implementation |
|---|---|
| Edge-to-edge on all versions | `enableEdgeToEdge()` in `MainActivity.onCreate` |
| *(Not in v1)* Map draws behind bars | `GoogleMap(modifier = Modifier.fillMaxSize())` with no inset padding |
| Overlays respect insets | `Modifier.windowInsetsPadding(WindowInsets.safeDrawing.only(Top + Horizontal))` on the top controls; sheet adds `navigationBars` padding |
| *(Not in v1)* Map padding | `GoogleMap(contentPadding = PaddingValues(top = topOverlayHeight, bottom = sheetPeek + navBar))` — keeps logo and camera centre visible |
| Status bar icons | Follow theme (`WindowCompat.getInsetsController(...).isAppearanceLightStatusBars`) |
| Display cutouts | `safeDrawing` includes cutout; never place controls under a cutout |
| Keyboard | `imePadding()` on forms and expanded search |

---

## 4. Back navigation

- **Predictive back** enabled (`android:enableOnBackInvokedCallback="true"`); Compose Navigation + M3 sheets support it.
- Back order: close sheet/dialog → previous visit step → pop screen → exit. No custom predictive-back animations (**Not in v1**); system default only.
- Never intercept back to show "Press again to exit".

---

## 5. Touch targets and gestures

| Rule | Value |
|---|---|
| Minimum target | 48 × 48 dp (M3 `minimumInteractiveComponentSize`) |
| Spacing between targets | ≥ 8 dp |
| *(Not in v1)* Map markers | Tap area 48 dp even for 14 dp dots (Maps SDK hit area = bitmap; render dot markers on a transparent 48 dp canvas) |
| *(Not in v1)* Gestures | Pinch zoom, two-finger rotate, two-finger tilt (max 45°), double-tap zoom — all Google Maps defaults. Every gesture-only action has a button alternative (zoom buttons setting, compass reset). |
| Swipe actions | None in v1 |

---

## 6. Accessibility (TalkBack, scaling, contrast)

### 6.1 Must-haves

| Area | Rule |
|---|---|
| Contrast | Text ≥ 4.5:1, large text/icons/borders ≥ 3:1 (all tokens pre-checked, 02-foundations) |
| Colour independence | Status = colour + shape + text (02-foundations §3.3) |
| Font scaling | Up to 200%; layouts reflow (02-foundations §6.4) |
| Content descriptions | All icon buttons, markers, avatars-standalone, images |
| Merged semantics | List rows, bento tiles, status badges read as one sentence (`Modifier.semantics(mergeDescendants = true)`) |
| Headings | Screen titles and section headers marked `heading()` for TalkBack heading navigation |
| Live regions | Snackbars and offline/problem banners (polite) |
| Focus order | Top → bottom, left → right |
| Reduced motion | Material defaults follow the system animation scale; no extra handling in v1 |
| Time limits | None; snackbars with actions stay until dismissed when TalkBack is on |

### 6.2 Map and TalkBack — Not in v1 (no app map)

The map canvas is hard to use with a screen reader, so:
- Every map screen has an **accessible list equivalent**: Live → sheet list of employees with the same status/freshness; Route history → timeline.
- Markers: `contentDescription` = "Rahul Das, Moving, updated 1 minute ago" (`MarkerState` + `title`/`snippet`), but focus should land on the sheet list first.
- Map gestures are not required to complete any task.

---

## 7. Adaptive layouts — Not in v1

Phone portrait single column only; archived manager-app spec below.

| Window | Live | Team | Details | Route history |
|---|---|---|---|---|
| Compact | Map + bottom sheet | List | Full screen | Map + sheet |
| Medium | Map + bottom sheet (wider, max 640 dp, centred) | List-detail if ≥ 700 dp, else list | Detail pane | Map + sheet |
| Expanded | Map + **side pane 360 dp** | **List-detail** (360 dp + rest) | Detail pane | Map + side timeline 360 dp |

- Foldables: hinge-aware via `ListDetailPaneScaffold`; never place the map's centre on the hinge.
- Landscape phone: navigation rail; sheet max height 100% − top controls.
- State survives configuration changes (selected employee, camera position, sheet detent) via `rememberSaveable` / ViewModel.

---

## 8. Map rendering and overlay performance — Not in v1

The app has no map. Admin map performance is in 03-map / Step 14.

| Topic | Rule |
|---|---|
| Marker bitmaps | Render each marker variant to a bitmap once, cache with LRU keyed by `(employeeId, status, freshness, selected, photoVersion, theme)`; avoid `MarkerComposable` for > 20 markers (it re-renders bitmaps on recomposition) |
| Clustering | On by default; cluster below zoom 12 (`maps-compose-utils` `Clustering`) |
| Updates | Poll result diffed by employee; only changed markers update |
| Polylines | One polyline per route (not per segment); simplified server-side for > 5,000 points; gaps as a separate dashed polyline |
| Overlays | Max 4 glass elements; no blur over the map; no Compose overlays that recompose on every camera move (read camera state with `snapshotFlow` + debounce) |
| Map style | JSON style loaded once per theme (`MapProperties(mapStyleOptions = …)`) |
| Lite mode | Static previews (Employee details, attendance snippets) use `GoogleMapOptions().liteMode(true)` |
| Frame budget | Target 60 fps on mid-range (e.g. 4 GB RAM, Snapdragon 6-series); profile with Macrobenchmark on Live map pan + 100 markers |
| Battery | Polling only while Live tab visible and app in foreground |

---

## 9. Motion

**v1: standard Material 3 Compose defaults only** (navigation, sheets, dialogs, ripples, progress indicators). No custom durations, easings or animations. §9.2–9.3 are **Not in v1**.

### 9.1 Principles

1. Motion explains **what changed** (moved, opened, selected) — never decoration.
2. Short: most transitions 200–300 ms.
3. Never animate data into a misleading state (no gliding across a data gap).
4. Respect reduced motion (§6.1).

### 9.2 Tokens (Material 3) — Not in v1

| Token | Value | Use |
|---|---|---|
| `durationShort2` | 100 ms | State-layer / colour changes |
| `durationShort4` | 200 ms | Chip select, badge change, small fades |
| `durationMedium2` | 300 ms | Sheet detent change, marker select scale, nav transitions |
| `durationMedium4` | 400 ms | Screen container transforms |
| `durationLong2` | 500 ms | Camera flights (short distance) |
| `durationMarkerMove` | 1000 ms | Marker glide between positions |
| `easingStandard` | cubic-bezier(0.2, 0.0, 0.0, 1.0) | Most transitions |
| `easingEmphasizedDecelerate` | cubic-bezier(0.05, 0.7, 0.1, 1.0) | Entering elements (sheet open, dialog in) |
| `easingEmphasizedAccelerate` | cubic-bezier(0.3, 0.0, 0.8, 0.15) | Exiting elements |
| `easingLinear` | linear | Marker glide, progress, playback |

### 9.3 Specific animations — Not in v1

| Animation | Spec |
|---|---|
| **Marker movement** | On new position: interpolate lat/lng **linearly over 1000 ms**; rotate heading arrow via shortest angle (e.g. 350° → 10° goes +20°) over 300 ms. **No animation (instant jump)** if: distance > 1 km, time gap > 5 min, marker is offline/stale, off-screen, or reduced motion. |
| **Marker selection** | Scale 46 → 56 dp + halo fade-in, 300 ms `easingEmphasizedDecelerate`; deselect 200 ms accelerate |
| **Camera to selected** | `animate(CameraUpdate, 500 ms)`; if target > 20 km away → zoom out-then-in is avoided: use direct `move` (long flights are disorienting and slow) |
| **Status change** | Ring colour crossfade 200 ms; badge content crossfade (`AnimatedContent`) 200 ms; no bounce, no shake (an alert badge appears with a single 200 ms scale 0.6 → 1.0) |
| **Bottom sheet** | M3 default spring (≈ 300 ms emphasized); content inside fades with `easingStandard` |
| **Screen navigation** | Top-level tabs: fade-through 200 ms (no sliding between tabs); push detail: shared axis X (slide 30 dp + fade, 300 ms); predictive back drives the same transition in reverse |
| **List → details** | Container transform from row to details on Medium/Expanded only (list-detail); Compact uses shared axis |
| **Loading** | Skeleton shimmer 1200 ms linear loop; circular indicators M3 default; never more than one indicator per region |
| **Notification feedback** | New critical alert while app open: nav badge count changes (200 ms scale), snackbar "Fake GPS detected · Amit Kumar · View"; no full-screen interruptions |
| **Live pulse** | Only on the **selected, fresh, moving** marker: halo opacity 30% → 10% → 30% over 2000 ms, max 1 marker. Off with reduced motion. |
| **Pull to refresh** | M3 default |

---

## 10. Implementation checklist

- [ ] `TrackerTheme` with light/dark `ColorScheme`, `Typography`, `Shapes`, `LocalTrackerColors`
- [ ] Fonts bundled; `tnum` applied to all `stat*` styles (`fontFeatureSettings = "tnum"`)
- [ ] `enableEdgeToEdge()`, predictive back enabled (system default)
- [ ] Font scale 200% checked manually on each screen
- *Not in v1:* `NavigationSuiteScaffold`, map styles/marker cache/clustering, `LocalReducedMotion` wrapper, screenshot-test matrix
- [ ] TalkBack pass on every screen; Accessibility Scanner clean
