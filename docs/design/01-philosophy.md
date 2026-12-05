# 1 — Design Philosophy

**v1 note:** written for the archived native manager app. In v1 the map lives only on the admin PWA (Filament, Step 14); the employee app has no map. **Selective Glass** and custom **Material Motion** are **Not in v1**; Bento only where Filament stats widgets do it natively (and the Home tiles in the employee app).

## 1.1 The one-sentence brief

> A manager opens the app to answer **"Where is my team, what are they doing, and is anything wrong?"** in under five seconds — so the map leads, numbers support it, and nothing decorative gets in the way.

Every rule in this system traces back to that sentence.

---

## 1.2 The style stack and the job each part does

The six styles are **layers with one job each**, not six competing looks:

```
┌──────────────────────────────────────────────────────────────┐
│ Material Motion        → explains change (where did it go?)  │
│ Selective Glass        → separates controls from the map     │
│ Soft Minimalism        → removes noise so status stands out  │
│ Bento Grid             → groups numbers next to the map      │
│ Material 3             → behaviour, components, a11y         │
│ Map-first layout       → the map is the canvas               │
└──────────────────────────────────────────────────────────────┘
          bottom = foundation, top = finishing layer
```

| Layer | Job | Why it suits employee tracking |
|---|---|---|
| **Map-first** | The map is the screen; everything else floats on or beside it | The core question is spatial. A list of addresses can't show "two reps are in the same area while the north zone is empty". |
| **Material 3** | Component behaviour, states, navigation, accessibility, dynamic sizing | Managers already know Android. Familiar controls = zero learning. M3 Compose components come with TalkBack semantics, touch targets and state layers for free. |
| **Bento Grid** | Small, unequal tiles that group related numbers | Tracking data is many small numbers of different importance (moving count > battery average). Unequal tile sizes encode importance without extra decoration. |
| **Soft Minimalism** | Calm neutral surfaces, few colours, generous space, thin borders | Status colour (green / amber / grey / red) is the most important signal. It only works if nothing else on screen is colourful. |
| **Selective Glass** *(Not in v1)* | Translucent panels *only* where UI floats over the map | Keeps the map visible behind controls so the manager doesn't lose spatial context. Used anywhere else, it hurts readability. |
| **Material Motion** *(v1: Material defaults only)* | Short, purposeful transitions | A marker that *glides* to its new position tells the manager "this person moved". A marker that teleports looks like a glitch. |

---

## 1.3 Why the map is the primary interface

1. **Location is the product.** Distance, stops, visits and attendance are all facts about *places*. Showing them on a map is the shortest path to understanding.
2. **Pattern recognition.** Clusters, gaps in coverage and unusual routes are visible at a glance on a map and invisible in a table.
3. **One screen answers the main question.** Who is moving (green arrows), who is stopped (amber), who is offline (grey) — all at once.
4. **Numbers need a place.** "Stopped 47 min" means little until you see *where*.

**But the map is not always right.** Attendance, reports and long lists are tabular data; forcing them onto a map makes them slower to read. Those screens use solid lists and cards (see 05-screens).

---

## 1.4 How Bento supports the map (and where it doesn't belong)

**v1:** admin = Filament `StatsOverviewWidget` only (native); no custom bento grid.

Bento tiles **summarise what the map shows** — they never repeat it or compete with it.

```
Phone (sheet peek)                     Tablet (side pane)
┌───────────────────────┐              ┌──────────────────────┬──────────┐
│         MAP           │              │                      │ ┌──┬──┐  │
│                       │              │         MAP          │ │12│ 3│  │
│                       │              │                      │ ├──┴──┤  │
├───────────────────────┤              │                      │ │ km  │  │
│ ┌────────┬────┬────┐  │              │                      │ ├──┬──┤  │
│ │12 move │ 3  │ 2  │  │ ← bento in   │                      │ │⚠ │…│  │
│ └────────┴────┴────┘  │   sheet      └──────────────────────┴──────────┘
└───────────────────────┘
```

| Use Bento | Don't use Bento |
|---|---|
| Dashboard sheet / side pane next to the live map | Employee list (use a list — scanning is vertical) |
| Employee details summary (today at a glance) | Attendance table, reports, settings |
| Daily activity summary | Forms (login, filters) |
| Report overview header | Alerts feed (chronological list) |

**Rule:** Bento is for *summaries of different-sized importance*. If every item is the same type and equally important, it's a list.

---

## 1.5 Where glass goes (and where it never goes) — Not in v1

No glass anywhere in v1: admin uses Filament's solid panels, the app has no map to float over. Kept for reference.

Glass exists for one reason: **a control sitting on the map should not fully hide the map**.

| ✅ Glass | ❌ Solid |
|---|---|
| Floating search bar on map | Bottom sheet content (dense info) |
| Map control column (layers, my location) | Employee details, tables, forms |
| Selected-employee popup on map | Lists, dialogs, menus |
| Floating filter chips row on map | Any screen without a map behind it |

On Android, Google Maps renders into its own surface, so **real background blur of the map is not reliably available** (see 02-foundations §6). The "glass" here is therefore mainly *translucency + hairline border + soft shadow*. It must still look intentional without blur.

---

## 1.6 How minimalism improves readability

| Minimal choice | Effect |
|---|---|
| Neutral surfaces (white / near-white, dark grey in dark mode) | Status colours become the only saturated colour → instantly visible |
| One accent (violet) for interaction only | "Violet = tappable / selected" — users learn it once |
| Two font families, ~12 text styles | Clear hierarchy, no guessing which text matters |
| Borders instead of heavy shadows for cards | Cards group content without visual weight |
| Muted map style (no POI clutter, soft roads) | Markers and routes pop |
| Fewer, larger numbers | The eye lands on the metric, not the chrome |

Minimal ≠ empty. Every screen still shows **timestamps, units and states** — just without decoration.

---

## 1.7 How Material 3 keeps it native

- Standard **navigation bar / rail**, **top app bars**, **bottom sheets**, **dialogs**, **snackbars** behave exactly like system and Google apps (back gesture, swipe-to-dismiss, state restoration).
- **Colour roles** (`primary`, `surface`, `onSurface`, …) map 1:1 to our tokens, so light/dark switching and component theming are automatic.
- **State layers** (hover/press/focus/drag) come from M3 — we never design custom pressed states.
- **Dynamic colour (Material You) is OFF**: status colours and brand accent must stay constant so managers can trust what green/amber/grey mean on every device.

---

## 1.8 Balancing looks, usability and performance

| Tension | Decision |
|---|---|
| *(Not in v1)* Glass blur vs. map frame rate | No real-time blur over the map; translucency only. Blur allowed only over Compose content on API 31+. |
| Rich avatar markers vs. 100 employees | Marker bitmaps rendered once and cached; clustering below zoom 12; full avatars only at zoom ≥ 13. |
| *(Not in v1)* Smooth marker animation vs. battery | One interpolated animation per update (≤ 1 s), not continuous animation; no pulsing on unselected markers. |
| Many metrics vs. clarity | Max **4 bento tiles visible** in the sheet peek; everything else one tap deeper. |
| Pretty vs. honest | Timestamps and "last seen" always visible; stale positions styled as stale, never as live. |

**Priority order when rules conflict: Honesty of data → Readability → Performance → Aesthetics.**
