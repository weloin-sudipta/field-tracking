# Tracker — Design System

## Scope (v1)

| Surface | What applies |
|---|---|
| **(a) Admin PWA** (Filament web panel, Step 13/14) | Only colour, status-colour and typography tokens (mapping: 07 §3.3). Map spec 03 for the live map page. Filament supplies all other components/layout. |
| **(b) Employee Android app** (Kotlin + Compose + Material 3, **no map**) | Full token set (Theme.kt), components (04), employee screens (05 "Employee app screens"), insets/touch/a11y (06). |

**Archived — not in v1 (admin is PWA, PLAN §10):** everything written for a native manager app — manager screens (05 "Archived"), NavigationSuiteScaffold/adaptive layouts, in-app map rendering, screenshot matrix (06). Kept for reference only. Glass effects and custom motion are also "Not in v1".

## Documents

| # | File | Deliverables covered |
|---|---|---|
| 1 | [01-philosophy.md](01-philosophy.md) | Design philosophy |
| 2 | [02-foundations.md](02-foundations.md) | Visual style guide, colour, typography, layout & spacing, elevation, glass rules |
| 3 | [03-map.md](03-map.md) | Map UI specification, employee tracking states |
| 4 | [04-components.md](04-components.md) | Component library |
| 5 | [05-screens.md](05-screens.md) | Employee app screens (v1); archived manager screens |
| 6 | [06-android-motion-a11y.md](06-android-motion-a11y.md) | Native Android implementation, motion, accessibility |
| 7 | [07-rules-tokens.md](07-rules-tokens.md) | Do / Don't rules, design token reference (JSON + Kotlin) |

## How to read the rules

| Marker | Meaning |
|---|---|
| **MUST** | Rule. Breaking it is a bug. |
| **SHOULD** | Default. Deviate only with a written reason. |
| **MAY** | Optional recommendation. |

All numbers (dp, sp, ms, HEX) are final values, not suggestions. Every colour pair used for text has a measured WCAG contrast ratio listed next to it.

---

## Assumptions

| # | Assumption | Impact if wrong |
|---|---|---|
| A1 | ~~A native Android manager app will be built.~~ **Resolved (U1): admin = web PWA only**, no native manager app (`PLAN.md` §10, Step 13). Manager screens in this design system apply to the Filament web panel; Compose/Android-specific parts apply to the employee app only. | Scope / timeline |
| A2 | Managers watch **up to ~100 employees** at once. | Clustering, list performance |
| A3 | Location freshness follows the backend: app uploads every **3 min** (`config/tracker.php` `upload_every_min`). So the newest point is normally 0–4 min old. UI never claims "real-time". | Freshness thresholds (§03-map 3.2) |
| A4 | **Status is computed by the server** (`moving / stopped / offline / off_duty / …`) and sent to the app. The UI renders it; it never infers status itself. | One source of truth for web + app |
| A5 | Map = Google Maps JS API on the admin PWA (Step 14), one custom map style. No map in the Android app. | Marker and overlay techniques |
| A6 | Phone portrait is primary; tablets/foldables get adaptive layouts. Landscape phone is supported but not optimised. | Layout effort |
| A7 | English UI first; strings externalised for later localisation (Hindi/Bengali text is ~20–30% longer — layouts must not truncate key values). | Text containers |

## Unresolved requirements (need a decision)

| # | Question | Needed for |
|---|---|---|
| U1 | ~~Confirm: native manager app, web PWA only, or both?~~ **Decided: web PWA only** (Step 13). | Whole scope (A1) |
| U2 | **Assigned areas/territories** are not in the database yet. State 9 ("outside assigned area") needs a `territories` table (polygon or centre + radius per employee). | Tracking state 9 |
| U3 | ~~Device-state heartbeat not in the API.~~ **Solved: Step 12 heartbeat** (`POST /heartbeat`, last contact). | Tracking states 4–6, 10 |
| U4 | Is a **3-minute** upload delay acceptable for managers? Lower = fresher map, more battery and data use. | Freshness thresholds |
| U5 | ~~Manager app scope / roles.~~ **Solved: PLAN §10** — admin is web PWA only; staff permissions via spatie roles + Shield (Step 7). | Team list filters, permissions |
| U6 | Brand: is Soft Lavender the company brand colour, or should the accent follow the company logo? Only `primary*` tokens change. | Colour tokens |
| U7 | ~~Route history retention.~~ **Decided: raw points kept 90 days, daily summaries kept.** Route date picker limited to 90 days. | Route history date picker limits |

## Changes this design makes to other docs

- **Employee identity colours** must come from the identity palette (02-foundations §3.6), never status colours. The Step 3 seeder colours are updated accordingly.
