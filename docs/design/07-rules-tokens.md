# 7 — Do / Don't Rules and Design Tokens

## 1. Do

| # | Rule | Why |
|---|---|---|
| D1 | **Prioritise the map** on location screens; keep the centre 60% clear by default | The map answers the core question; covering it defeats the screen |
| D2 | **Show the age of every position** ("1 min ago") and the fetch time ("Updated 14:32") | Managers make decisions (calls, warnings) on this data; stale shown as live = wrong decisions |
| D3 | Use **solid surfaces** for sheets, lists, tables, forms, details | Dense information needs maximum contrast and zero background noise |
| D4 | *(Not in v1 — no glass)* Use **glass only for controls floating over the map** | Keeps spatial context without hurting readability |
| D5 | Use the **4 dp spacing scale** and token radii only | Consistency is what makes minimal UI look designed rather than empty |
| D6 | *(v1: Filament stats widgets only)* **Size encodes importance** in bento grids (widest tile = most important) | Readers scan the biggest number first |
| D7 | Pair every status colour with **icon + text** | Colour-blind users, sunlight glare, grayscale screenshots |
| D8 | Sort lists by **"needs attention" first** | Managers open the app to find problems |
| D9 | Follow **native Android conventions**: system back, nav bar/rail, M3 sheets, snackbars, edge-to-edge | Zero learning curve, predictable behaviour |
| D10 | Use **tabular figures** for all numbers | Updating values don't jitter |
| D11 | Provide an **accessible list equivalent** for every map | Screen-reader users and quick scanning |
| D12 | Draw **data gaps as dashed lines** and label them | Honest about what we don't know |

## 2. Don't

| # | Rule | Why |
|---|---|---|
| X1 | Don't use glass everywhere (lists, sheets, dialogs, tables) | Transparency lowers contrast and looks noisy over complex backgrounds |
| X2 | Don't put more than **3 floating elements** over the map besides the sheet (search, chips, control column) | Each overlay hides map area; clutter hides markers |
| X3 | Don't use gradients | Gradients compete with status colours and age quickly |
| X4 | Don't mix corner radii within a component type | Inconsistent radii are the fastest way to look unfinished |
| X5 | Don't make every metric equally prominent | Equal weight = no hierarchy = slow scanning |
| X6 | Don't use status colours decoratively (green buttons, amber headers, grey "brand" text) | Dilutes their meaning on the map |
| X7 | Don't use the accent (violet) for status, or status colours for selection | Two systems must never overlap |
| X8 | Don't animate markers across data gaps or continuously pulse all markers | Fake motion misleads; constant motion distracts and drains battery |
| X9 | Don't show heading arrow / speed on stale positions | Old direction ≠ current direction |
| X10 | Don't remove offline employees from the map | Last known place is useful — show it, styled as stale |
| X11 | Don't put bento grids on list, table, form or settings screens | Bento is for summaries of unequal importance only |
| X12 | Don't copy the web admin dashboard layout onto the phone | Phones need one task per screen, thumb-zone actions, sheets instead of side panels |
| X13 | Don't use text below 11 sp or Manrope for numbers in rows | Legibility; Manrope figures are proportional |
| X14 | Don't block the UI with full-screen spinners after first load | Keep last data visible with its timestamp |

---

## 3. Design tokens

### 3.1 JSON (source of truth)

Save as `design/tokens.json`. Kotlin and CSS (web admin) are generated or hand-mirrored from it.

```json
{
  "color": {
    "light": {
      "primary": "#7C3AED", "onPrimary": "#FFFFFF",
      "primaryContainer": "#EDE9FE", "onPrimaryContainer": "#4C1D95",
      "accentSoft": "#A78BFA",
      "secondary": "#475569", "secondaryContainer": "#E8EBF0", "onSecondaryContainer": "#1F2937",
      "background": "#F7F8FA", "surface": "#FFFFFF",
      "surfaceContainerLow": "#F1F3F6", "surfaceContainer": "#ECEEF2", "surfaceContainerHigh": "#E5E8ED",
      "inverseSurface": "#1F2937", "inverseOnSurface": "#F3F4F6", "inversePrimary": "#A78BFA",
      "textPrimary": "#111827", "textSecondary": "#4B5563", "textTertiary": "#6B7280", "textDisabled": "#9CA3AF",
      "outline": "#8A94A3", "outlineVariant": "#E5E7EB",
      "scrim": "#0F1115", "scrimOpacity": 0.32,
      "success": "#0F7A4F", "successContainer": "#E3F5EC",
      "warning": "#C2410C", "warningContainer": "#FFF1E6",
      "error": "#DC2626", "errorContainer": "#FDE8E8", "onErrorContainer": "#7F1D1D",
      "info": "#2563EB", "infoContainer": "#E6EEFD", "onInfoContainer": "#1E40AF"
    },
    "dark": {
      "primary": "#C4B5FD", "onPrimary": "#1F1147",
      "primaryContainer": "#3B2A6B", "onPrimaryContainer": "#EDE9FE",
      "accentSoft": "#A78BFA",
      "secondary": "#9CA3AF", "secondaryContainer": "#2A2F38", "onSecondaryContainer": "#E5E7EB",
      "background": "#0F1115", "surface": "#181B21",
      "surfaceContainerLow": "#1C2027", "surfaceContainer": "#20242C", "surfaceContainerHigh": "#2A2F38",
      "inverseSurface": "#E5E7EB", "inverseOnSurface": "#111827", "inversePrimary": "#6D28D9",
      "textPrimary": "#F3F4F6", "textSecondary": "#D1D5DB", "textTertiary": "#9CA3AF", "textDisabled": "#6B7280",
      "outline": "#727B8A", "outlineVariant": "#2A2F38",
      "scrim": "#000000", "scrimOpacity": 0.5,
      "success": "#34D399", "successContainer": "#12352A",
      "warning": "#FB923C", "warningContainer": "#3A2412",
      "error": "#F87171", "errorContainer": "#3B1A1A", "onErrorContainer": "#FECACA",
      "info": "#60A5FA", "infoContainer": "#172A46", "onInfoContainer": "#BFDBFE"
    },
    "status": {
      "light": {
        "moving":  { "marker": "#16A36A", "glyph": "#FFFFFF", "text": "#0F7A4F", "container": "#E3F5EC" },
        "stopped": { "marker": "#D99A32", "glyph": "#3D2A06", "text": "#8A5A0F", "container": "#FBF1DF" },
        "offline": { "marker": "#718096", "glyph": "#FFFFFF", "text": "#4A5568", "container": "#EDF0F4" },
        "alert":   { "marker": "#DC2626", "glyph": "#FFFFFF", "text": "#DC2626", "container": "#FDE8E8" },
        "offDuty": { "marker": "#9CA3AF", "glyph": "#FFFFFF", "text": "#4B5563", "container": "#F1F3F6" }
      },
      "dark": {
        "moving":  { "marker": "#34D399", "glyph": "#0F1115", "text": "#34D399", "container": "#12352A" },
        "stopped": { "marker": "#F2B95A", "glyph": "#0F1115", "text": "#F2B95A", "container": "#3A2C12" },
        "offline": { "marker": "#A0AEC0", "glyph": "#0F1115", "text": "#A0AEC0", "container": "#262B33" },
        "alert":   { "marker": "#F87171", "glyph": "#0F1115", "text": "#F87171", "container": "#3B1A1A" },
        "offDuty": { "marker": "#6B7280", "glyph": "#0F1115", "text": "#9CA3AF", "container": "#20242C" }
      }
    },
    "identity": ["#2563EB", "#DB2777", "#0E7490", "#4338CA", "#A21CAF", "#78350F"],
    "map": {
      "light": {
        "markerBorder": "#FFFFFF", "selectedRing": "#7C3AED", "selectedHalo": "#A78BFA4D",
        "routeCasing": "#FFFFFF", "routeGap": "#9CA3AF",
        "accuracyFill": "#7C3AED1A", "accuracyStroke": "#7C3AED66",
        "geofenceFill": "#2563EB14", "geofenceStroke": "#2563EB80",
        "clusterFill": "#111827", "clusterText": "#FFFFFF"
      },
      "dark": {
        "markerBorder": "#FFFFFF", "selectedRing": "#C4B5FD", "selectedHalo": "#A78BFA4D",
        "routeCasing": "#0F1115", "routeGap": "#6B7280",
        "accuracyFill": "#C4B5FD1F", "accuracyStroke": "#C4B5FD73",
        "geofenceFill": "#60A5FA1A", "geofenceStroke": "#60A5FA80",
        "clusterFill": "#F3F4F6", "clusterText": "#111827"
      }
    },
    "glass": {
      "light": { "fill": "#FFFFFFDB", "fillNoBlurLowApi": "#FFFFFFF0", "borderInner": "#FFFFFFB3", "borderOuter": "#1118270F" },
      "dark":  { "fill": "#181B21D6", "fillNoBlurLowApi": "#181B21F0", "border": "#FFFFFF1A" }
    }
  },
  "typography": {
    "fontFamily": { "heading": "Manrope", "body": "Inter" },
    "styles": {
      "displaySmall":   { "family": "heading", "weight": 700, "size": 32, "lineHeight": 40, "tracking": -0.01 },
      "headlineMedium": { "family": "heading", "weight": 700, "size": 24, "lineHeight": 32, "tracking": -0.01 },
      "headlineSmall":  { "family": "heading", "weight": 600, "size": 20, "lineHeight": 28, "tracking": 0 },
      "titleLarge":     { "family": "heading", "weight": 600, "size": 18, "lineHeight": 24, "tracking": 0 },
      "titleMedium":    { "family": "body", "weight": 600, "size": 16, "lineHeight": 24, "tracking": 0.005 },
      "titleSmall":     { "family": "body", "weight": 500, "size": 14, "lineHeight": 20, "tracking": 0.007 },
      "bodyLarge":      { "family": "body", "weight": 400, "size": 16, "lineHeight": 24, "tracking": 0 },
      "bodyMedium":     { "family": "body", "weight": 400, "size": 14, "lineHeight": 20, "tracking": 0.01 },
      "bodySmall":      { "family": "body", "weight": 400, "size": 12, "lineHeight": 16, "tracking": 0.02 },
      "labelLarge":     { "family": "body", "weight": 600, "size": 14, "lineHeight": 20, "tracking": 0.01 },
      "labelMedium":    { "family": "body", "weight": 500, "size": 12, "lineHeight": 16, "tracking": 0.03 },
      "labelSmall":     { "family": "body", "weight": 500, "size": 11, "lineHeight": 16, "tracking": 0.04 },
      "statLarge":      { "family": "body", "weight": 600, "size": 28, "lineHeight": 34, "tracking": -0.01, "features": "tnum" },
      "statMedium":     { "family": "body", "weight": 600, "size": 20, "lineHeight": 26, "tracking": 0, "features": "tnum" },
      "statSmall":      { "family": "body", "weight": 500, "size": 14, "lineHeight": 20, "tracking": 0, "features": "tnum" }
    },
    "unit": "sp", "trackingUnit": "em"
  },
  "spacing": { "0": 0, "1": 2, "2": 4, "3": 8, "4": 12, "5": 16, "6": 20, "7": 24, "8": 32, "9": 40, "10": 48 },
  "radius": { "xs": 4, "sm": 8, "md": 12, "lg": 16, "xl": 28, "full": 999 },
  "elevation": {
    "0": { "shadow": 0, "border": "outlineVariant" },
    "1": { "shadow": 1, "spotOpacity": 0.08, "ambientOpacity": 0 },
    "2": { "shadow": 4, "spotOpacity": 0.10, "ambientOpacity": 0.06 },
    "3": { "shadow": 8, "spotOpacity": 0.12, "ambientOpacity": 0.06 },
    "4": { "shadow": 12, "spotOpacity": 0.14, "ambientOpacity": 0.08 },
    "shadowColor": "#1A1F2C"
  },
  "border": { "hairline": 1, "focusRing": 2, "statusRing": 3, "markerSeparator": 2, "selectedRing": 3 },
  "opacity": {
    "stateHover": 0.08, "statePressed": 0.10, "stateFocus": 0.10, "stateDragged": 0.16,
    "disabledContainer": 0.12, "disabledContent": 0.38,
    "offDutyMarker": 0.5, "offlineAvatarSaturation": 0.4, "nonFocusedRoute": 0.4,
    "glassLight": 0.86, "glassDark": 0.84, "glassNoBlur": 0.94
  },
  "motion": {
    "duration": { "short2": 100, "short4": 200, "medium2": 300, "medium4": 400, "long2": 500, "markerMove": 1000, "headingRotate": 300, "shimmer": 1200, "livePulse": 2000 },
    "easing": {
      "standard": [0.2, 0.0, 0.0, 1.0],
      "emphasizedDecelerate": [0.05, 0.7, 0.1, 1.0],
      "emphasizedAccelerate": [0.3, 0.0, 0.8, 0.15],
      "linear": [0.0, 0.0, 1.0, 1.0]
    },
    "markerJumpIf": { "distanceM": 1000, "gapSec": 300 }
  },
  "size": {
    "touchTarget": 48, "button": 48, "iconSm": 16, "icon": 24, "iconLg": 48,
    "searchBar": 56, "chip": 32, "badge": 24, "listRow": 72, "listRowCompact": 56,
    "navBar": 80, "navRail": 80, "mapControl": 48,
    "avatar": { "xs": 24, "sm": 32, "md": 40, "lg": 64, "marker": 36 },
    "marker": { "default": 46, "selected": 56, "dot": 14, "dotTouch": 48, "halo": 8, "headingArrowW": 10, "headingArrowH": 8, "badge": 14, "cluster": [36, 48] },
    "bento": { "rowHeight": 88, "rowHeightDouble": 188, "gap": 12, "padding": 16, "sidePaneWidth": 360, "maxPeekTiles": 4 },
    "sheet": { "peekTeam": 196, "peekEmployee": 220, "handleW": 32, "handleH": 4 },
    "route": { "width": 5, "casing": 7, "stopMarker": 24, "visitMarker": 28 },
    "screenMargin": { "compact": 16, "medium": 24, "expanded": 24 }
  },
  "freshness": { "freshMaxMin": 5, "delayedMaxMin": 15, "note": "served by API; values here are defaults" }
}
```

### 3.2 Kotlin (excerpt — mirror of JSON)

`ui/theme/Tokens.kt`:

```kotlin
package com.tracker.ui.theme

import androidx.compose.animation.core.CubicBezierEasing
import androidx.compose.material3.Typography
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.Immutable
import androidx.compose.runtime.staticCompositionLocalOf
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.Font
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.em
import androidx.compose.ui.unit.sp
import com.tracker.R

// ---------- Colour schemes ----------

val TrackerLightColors = lightColorScheme(
    primary = Color(0xFF7C3AED), onPrimary = Color(0xFFFFFFFF),
    primaryContainer = Color(0xFFEDE9FE), onPrimaryContainer = Color(0xFF4C1D95),
    secondary = Color(0xFF475569), onSecondary = Color(0xFFFFFFFF),
    secondaryContainer = Color(0xFFE8EBF0), onSecondaryContainer = Color(0xFF1F2937),
    background = Color(0xFFF7F8FA), onBackground = Color(0xFF111827),
    surface = Color(0xFFFFFFFF), onSurface = Color(0xFF111827),
    onSurfaceVariant = Color(0xFF4B5563),
    surfaceContainerLowest = Color(0xFFFFFFFF),
    surfaceContainerLow = Color(0xFFF1F3F6), surfaceContainer = Color(0xFFECEEF2),
    surfaceContainerHigh = Color(0xFFE5E8ED), surfaceContainerHighest = Color(0xFFE5E8ED),
    inverseSurface = Color(0xFF1F2937), inverseOnSurface = Color(0xFFF3F4F6), inversePrimary = Color(0xFFA78BFA),
    outline = Color(0xFF8A94A3), outlineVariant = Color(0xFFE5E7EB),
    error = Color(0xFFDC2626), onError = Color(0xFFFFFFFF),
    errorContainer = Color(0xFFFDE8E8), onErrorContainer = Color(0xFF7F1D1D),
    scrim = Color(0xFF0F1115),
)

val TrackerDarkColors = darkColorScheme(
    primary = Color(0xFFC4B5FD), onPrimary = Color(0xFF1F1147),
    primaryContainer = Color(0xFF3B2A6B), onPrimaryContainer = Color(0xFFEDE9FE),
    secondary = Color(0xFF9CA3AF), onSecondary = Color(0xFF0F1115),
    secondaryContainer = Color(0xFF2A2F38), onSecondaryContainer = Color(0xFFE5E7EB),
    background = Color(0xFF0F1115), onBackground = Color(0xFFF3F4F6),
    surface = Color(0xFF181B21), onSurface = Color(0xFFF3F4F6),
    onSurfaceVariant = Color(0xFFD1D5DB),
    surfaceContainerLowest = Color(0xFF0F1115),
    surfaceContainerLow = Color(0xFF1C2027), surfaceContainer = Color(0xFF20242C),
    surfaceContainerHigh = Color(0xFF2A2F38), surfaceContainerHighest = Color(0xFF2A2F38),
    inverseSurface = Color(0xFFE5E7EB), inverseOnSurface = Color(0xFF111827), inversePrimary = Color(0xFF6D28D9),
    outline = Color(0xFF727B8A), outlineVariant = Color(0xFF2A2F38),
    error = Color(0xFFF87171), onError = Color(0xFF0F1115),
    errorContainer = Color(0xFF3B1A1A), onErrorContainer = Color(0xFFFECACA),
    scrim = Color(0xFF000000),
)

// ---------- Extended colours (status, identity; map + glass: Not in v1) ----------

@Immutable
data class StatusColors(val marker: Color, val glyph: Color, val text: Color, val container: Color)

@Immutable
data class TrackerColors(
    val moving: StatusColors,
    val stopped: StatusColors,
    val offline: StatusColors,
    val alert: StatusColors,
    val offDuty: StatusColors,
    val textTertiary: Color,
    val accentSoft: Color,
    val success: Color, val successContainer: Color,
    val warning: Color, val warningContainer: Color,
    val info: Color, val infoContainer: Color,
    val glassFill: Color, val glassBorder: Color,
    val routeCasing: Color, val routeGap: Color,
    val identity: List<Color> = IdentityColors,
)

val IdentityColors = listOf(
    Color(0xFF2563EB), Color(0xFFDB2777), Color(0xFF0E7490),
    Color(0xFF4338CA), Color(0xFFA21CAF), Color(0xFF78350F),
)

val TrackerLightExtended = TrackerColors(
    moving = StatusColors(Color(0xFF16A36A), Color.White, Color(0xFF0F7A4F), Color(0xFFE3F5EC)),
    stopped = StatusColors(Color(0xFFD99A32), Color(0xFF3D2A06), Color(0xFF8A5A0F), Color(0xFFFBF1DF)),
    offline = StatusColors(Color(0xFF718096), Color.White, Color(0xFF4A5568), Color(0xFFEDF0F4)),
    alert = StatusColors(Color(0xFFDC2626), Color.White, Color(0xFFDC2626), Color(0xFFFDE8E8)),
    offDuty = StatusColors(Color(0xFF9CA3AF), Color.White, Color(0xFF4B5563), Color(0xFFF1F3F6)),
    textTertiary = Color(0xFF6B7280),
    accentSoft = Color(0xFFA78BFA),
    success = Color(0xFF0F7A4F), successContainer = Color(0xFFE3F5EC),
    warning = Color(0xFFC2410C), warningContainer = Color(0xFFFFF1E6),
    info = Color(0xFF2563EB), infoContainer = Color(0xFFE6EEFD),
    glassFill = Color(0xDBFFFFFF), glassBorder = Color(0xB3FFFFFF),
    routeCasing = Color.White, routeGap = Color(0xFF9CA3AF),
)

val TrackerDarkExtended = TrackerColors(
    moving = StatusColors(Color(0xFF34D399), Color(0xFF0F1115), Color(0xFF34D399), Color(0xFF12352A)),
    stopped = StatusColors(Color(0xFFF2B95A), Color(0xFF0F1115), Color(0xFFF2B95A), Color(0xFF3A2C12)),
    offline = StatusColors(Color(0xFFA0AEC0), Color(0xFF0F1115), Color(0xFFA0AEC0), Color(0xFF262B33)),
    alert = StatusColors(Color(0xFFF87171), Color(0xFF0F1115), Color(0xFFF87171), Color(0xFF3B1A1A)),
    offDuty = StatusColors(Color(0xFF6B7280), Color(0xFF0F1115), Color(0xFF9CA3AF), Color(0xFF20242C)),
    textTertiary = Color(0xFF9CA3AF),
    accentSoft = Color(0xFFA78BFA),
    success = Color(0xFF34D399), successContainer = Color(0xFF12352A),
    warning = Color(0xFFFB923C), warningContainer = Color(0xFF3A2412),
    info = Color(0xFF60A5FA), infoContainer = Color(0xFF172A46),
    glassFill = Color(0xD6181B21), glassBorder = Color(0x1AFFFFFF),
    routeCasing = Color(0xFF0F1115), routeGap = Color(0xFF6B7280),
)

val LocalTrackerColors = staticCompositionLocalOf { TrackerLightExtended }

// ---------- Typography ----------

val Manrope = FontFamily(
    Font(R.font.manrope_semibold, FontWeight.SemiBold),
    Font(R.font.manrope_bold, FontWeight.Bold),
)
val Inter = FontFamily(
    Font(R.font.inter_regular, FontWeight.Normal),
    Font(R.font.inter_medium, FontWeight.Medium),
    Font(R.font.inter_semibold, FontWeight.SemiBold),
)

private fun style(family: FontFamily, weight: FontWeight, size: Int, line: Int, tracking: Double, tnum: Boolean = false) =
    TextStyle(
        fontFamily = family, fontWeight = weight, fontSize = size.sp, lineHeight = line.sp,
        letterSpacing = tracking.em, fontFeatureSettings = if (tnum) "tnum" else null,
    )

val TrackerTypography = Typography(
    displaySmall = style(Manrope, FontWeight.Bold, 32, 40, -0.01),
    headlineMedium = style(Manrope, FontWeight.Bold, 24, 32, -0.01),
    headlineSmall = style(Manrope, FontWeight.SemiBold, 20, 28, 0.0),
    titleLarge = style(Manrope, FontWeight.SemiBold, 18, 24, 0.0),
    titleMedium = style(Inter, FontWeight.SemiBold, 16, 24, 0.005),
    titleSmall = style(Inter, FontWeight.Medium, 14, 20, 0.007),
    bodyLarge = style(Inter, FontWeight.Normal, 16, 24, 0.0),
    bodyMedium = style(Inter, FontWeight.Normal, 14, 20, 0.01),
    bodySmall = style(Inter, FontWeight.Normal, 12, 16, 0.02),
    labelLarge = style(Inter, FontWeight.SemiBold, 14, 20, 0.01),
    labelMedium = style(Inter, FontWeight.Medium, 12, 16, 0.03),
    labelSmall = style(Inter, FontWeight.Medium, 11, 16, 0.04),
)

object StatType {
    val large = style(Inter, FontWeight.SemiBold, 28, 34, -0.01, tnum = true)
    val medium = style(Inter, FontWeight.SemiBold, 20, 26, 0.0, tnum = true)
    val small = style(Inter, FontWeight.Medium, 14, 20, 0.0, tnum = true)
}

// ---------- Spacing, radius, motion ----------

object Space {
    val s1 = 2.dp; val s2 = 4.dp; val s3 = 8.dp; val s4 = 12.dp; val s5 = 16.dp
    val s6 = 20.dp; val s7 = 24.dp; val s8 = 32.dp; val s9 = 40.dp; val s10 = 48.dp
}

object Radius {
    val xs = 4.dp; val sm = 8.dp; val md = 12.dp; val lg = 16.dp; val xl = 28.dp
}

object Motion {
    const val SHORT2 = 100; const val SHORT4 = 200; const val MEDIUM2 = 300
    const val MEDIUM4 = 400; const val LONG2 = 500; const val MARKER_MOVE = 1000
    val Standard = CubicBezierEasing(0.2f, 0f, 0f, 1f)
    val EmphasizedDecelerate = CubicBezierEasing(0.05f, 0.7f, 0.1f, 1f)
    val EmphasizedAccelerate = CubicBezierEasing(0.3f, 0f, 0.8f, 0.15f)
}
```

`Shapes`: `extraSmall = 4.dp`, `small = 8.dp`, `medium = 12.dp`, `large = 16.dp`, `extraLarge = 28.dp` (all `RoundedCornerShape`).

### 3.3 Filament mapping (v1)

Admin PWA does **not** adopt the full token set. **No custom Vite theme, no CSS custom properties.** Set only, in the panel provider / `FilamentColor::register()`:

| Filament | Token |
|---|---|
| `primary` | `Color::hex('#7C3AED')` (`primary`) |
| `success` | Moving `#16A36A` |
| `warning` | Stopped `#D99A32` |
| `danger` | Alert `#DC2626` |
| `gray` | Offline / off duty `#718096` |
| `->font('Inter')` | Inter (Filament loads it; Manrope not used on web) |

Status badges in tables use these same four colours (`->badge()->color(...)`). The live map page (Step 14) uses the status HEX values directly in its JS markers.

**Compose app** uses the full token set via `Theme.kt` (§3.2) — minus glass and map tokens.

---

## 4. Token governance

| Rule | Level |
|---|---|
| New colour = new token with a measured contrast ratio and a written use; no ad-hoc HEX | MUST |
| Change a token value in `tokens.json` first, then Kotlin (and the Filament mapping §3.3 if it is one of those colours) | MUST |
| Tokens are named by **role** (`textTertiary`), never by appearance (`grey500`) | MUST |
| Remove unused tokens each release | SHOULD |
