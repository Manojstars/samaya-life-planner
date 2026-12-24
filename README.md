# Samaya Life Planner (single-file build)

Clean-room, local-first prototype of a 2027 life-planner web app. All logic lives in one file: `index.html` (inline CSS + vanilla JS, no external assets, no backend).

**No copied assets, code, text, or branding.** Original name, copy, and UI only.

## Current build status
- **Single-file app:** `samaya-life-planner/index.html`
- **File size:** 58,241 bytes (56.9 KB)
- **State:** local-only; data persists in the browser via `localStorage`
- **No backend, no accounts, no payments, no deployment** in this build.

## Routes / views
Default view (no hash) shows the landing page plus the onboarding flow. Hash routes switch to local planner views:

- `#today` — today's date, add/complete/delete tasks
- `#calendar` — current-month grid, prev/next month, day events
- `#golden` — next 30 days with a deterministic "golden day" rule, star/save a day
- `#habits` — add habits, mark done for today, delete, show streak
- `#journal` — dated journal entries: write, save, list, delete

## LocalStorage keys
- `samaya.onboarding.v1` — personal focus choice (`goal`, `style`)
- `samaya.today.v1` — today's task list
- `samaya.calendar.events.v1` — calendar events by date
- `samaya.golden.v1` — starred golden days
- `samaya.habits.v1` — habits and their completion dates
- `samaya.journal.v1` — journal entries

## How to open / run locally
1. Open the file directly: double-click `index.html`, or
2. Serve the folder locally:
   ```bash
   cd samaya-life-planner
   python3 -m http.server 8080
   ```
   Then visit `http://127.0.0.1:8080/index.html`.

## What was tested
Manual browser checks (OpenBot browser against the local file):
- Onboarding flow saves/restores the personal focus choice
- `#today` task add / complete / delete persists in `localStorage`
- `#calendar` month navigation, day selection, event add / delete persists
- `#golden` renders 30 days, deterministic golden-day marking, star / unstar persists
- `#habits` add / mark-today / delete and streak count persist
- `#journal` dated entry create / list / delete persists
- Landing + onboarding remain intact alongside the hash routes

## Known limits / next steps
- No backend, no sign-in, no real data sync or export/delete-all
- Golden-day rule is a simple local placeholder, not real ephemeris / chart math
- No visual theme system yet, no rituals / tarot / people-compare features
- No automated test suite yet (manual evidence only)
- No PWA manifest / installability yet
- No deployment, no real pricing / checkout

**Next:** auth/accounts + backend, real astro calculations, visual themes, expanded features (rituals, tarot, people), export/delete data, PWA install, then deploy.

## Rules
- Do not push/publish/spend/delete without Manu/Muse approval.
- No secrets in repo. No medical/legal/financial claims.
