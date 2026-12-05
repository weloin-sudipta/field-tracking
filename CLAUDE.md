# Tracker

Field-employee tracking: Kotlin Android app + Laravel backend (website, Filament admin, API) on shared hosting.
Full spec: `docs/PLAN.md`. Build steps: `docs/implementation/NN-*.md`. UI design: `docs/design/`.

## Layout
- `backend/` Laravel: `tracker.test` (website), `admin.tracker.test` (Filament), `api.tracker.test` (Sanctum API). Same `public/`, `Route::domain()`.
- `android/` Kotlin + Compose, package `com.tracker.field`, minSdk 26, Kotlin DSL + version catalog.
- `docs/` spec. Code is source of truth once a step is built.

## Fixed decisions
- DB stores UTC; display `Asia/Kolkata`.
- Shared hosting: no websockets, no long processes; background work = cron + `schedule:run`. Live map polls.
- Staff (`users`, web) and Field Employees (`employees`, app) are separate accounts. Roles: spatie/laravel-permission + Filament Shield.
- App works offline first: Room queue → WorkManager upload.

## Commands
- Backend tests: `cd backend && php artisan test --compact 2>&1 | tail -30`
- Android tests: `cd android && ./gradlew testDebugUnitTest -q 2>&1 | tail -30`

## Working rules (token budget)
- One step per session. Read ONLY the current step's doc, plus earlier code it touches.
- Find docs via `docs/INDEX.md` first (step → topics, tables, endpoints, classes, cross-step edits). Never search across all docs blindly.
- Don't read whole docs. Map sections first: `grep -n '^## ' docs/implementation/NN-*.md`, then Read with offset/limit.
  Steps 08, 09, 10, 11, 12, 14, 15, 17 are large (40–110 KB) — always read by section.
- Don't read other steps' docs; check the built code (`grep`) instead.
- Design: read `docs/design/` only for UI work. Once tokens exist in code (CSS vars / Compose theme), use those, not the docs.
- Generate boilerplate with `php artisan make:*` / Gradle, don't hand-write it.
- Pipe long output through `tail`/`grep`. Use `grep -n` before Read.
- Every step ships with its tests (doc's "Tests" section). Finish with the step's "Done when" checklist.
- No Playwright / browser automation / screenshot-driven checks, and no MCP browser tools. Test with Pest/PHPUnit feature tests (HTTP + Livewire/Filament helpers), JVM unit tests, and `curl`. UI looks are checked by the user manually.
- Don't loop on failures. Small, obvious fix (typo, import, one assertion) → just fix it. Anything big (same failure after 2 tries, design/schema/doc change, new dependency, multi-file rework, env/tooling problem) → STOP and show the user a short summary first: what failed, root cause, proposed fix, files touched. Wait for OK before starting.
- Don't open or read image files (screenshots, golden images) unless the user asks.

## Status
Each finished step adds one line: step number, date, one-line deviation from the doc (if any).
- [ ] 01 requirements
- [ ] 02 Laravel setup
- On hold: 16 (website/enquiries) — waiting for HTML design.
