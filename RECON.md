# Samaya Life Planner — Recon (public pages only)

**Status:** Recon complete (landing page + live replica surface). Build fixes not started (per task: recon + gap list first).
**Model:** opencode/big-pickle (OpenCode).
**Date:** 2026-12-23 (workspace check).

## Assignment ack
- Original to replicate (reference): https://timingastrology.com/lifeplanner (public page only). Clean-room; factual parity only; no copied assets/text/branding.
- New replica repo (acknowledged): https://github.com/Manojstars/samaya-life-planner (reported created). Hosting target: GitHub Pages https://manojstars.github.io/samaya-life-planner/.
- Push/publish rule: prepare push-ready structure only. **No push/publish performed.** Muse/Manu approve any push.
- Existing replica (parity 78, baseline for diff): https://manojstars.github.io/subway-gymers/samaya-life-planner/ (live, HTTP 200 on 2026-12-23).

## Evidence (what I inspected)
| Source | What was checked | Result |
|---|---|---|
| https://timingastrology.com/lifeplanner | Fetched landing HTML (`curl -sS -L`) and saved to /tmp/opencode/samaya/original.html; extracted visible text/structure | HTTP 200 (Vercel), title "Timing Life Planner · turn your birth chart into your 2027 life plan". |
| https://manojstars.github.io/subway-gymers/samaya-life-planner/ | Fetched live replica HTML/JS bundle (`curl -sS -L`) and saved to /tmp/opencode/samaya/replica.html; extracted hash routes | HTTP 200 (GitHub Pages). Single-page app bundle (~635 lines fetched); routes found: `#/`, `#/app/align`, `#/app/birth`, `#/app/calendar`, `#/app/day/${date}`, `#/app/gift`, `#/app/journal`, `#/app/mitra`, `#/app/onboarding`, `#/app/people`, `#/app/people/${i}`, `#/app/reveal`, `#/app/settings`, `#/app/today`, `#/checkout`, `#/pricing`. |
| https://github.com/Manojstars/samaya-life-planner | HEAD check (`curl -sSI`) | HTTP 404 to unauthenticated request (repo may be private/empty/not public yet). Not verified as accessible. |

## Product map (original, from public landing page)
**Product:** "Timing Life Planner" — 2027 astrology-based planner built around the user's birth chart. One-time purchase, no subscription. Works on phone/laptop (web).

**Core promise/flows (observed):**
- Hero/offer: "turn your birth chart into your 2027 life plan"; holiday price $69 (was $99), one payment, all of 2027, no renewal, all sales final; phone app "coming soon".
- Capture/sign-in: email/join form, sign-in link (`/start?signin=1&next=/lifeos/`), checkout links (`/lifeos/?buy=planner`, `/lifeos/?buy=report`).
- Interactive demos on landing: 3D sky explorer ("Today's sky / The day I was born"), goal -> golden days calendar sample, "Align my day" brain-dump -> timed tasks, body/Moon (cycle/water/mood) + pour-a-glass, 2027 energy curve (career/love/money/growth), next void Moon/time zone, 6 looks/theme switcher.
- Feature areas (landing "What's inside"): Living birth chart (today's planets moving), Calendar (week/month + golden days + void Moons), Align my day (to-do placed into right hours), Void Moon calendar (every 2027 void Moon), My Universe (travel 2027 on chart, planets in 3D), My Year (career/love/money/growth month by month), Habits & goals, Moon journal, Mood/sleep/water/cycle, Rituals (6 starter templates editable), Tarot, My people (compare charts, find evenings that suit both).
- Pricing/upsell: planner $69 one-time; add-on "Your 2027 Life Strategy" report $39.99 $10 (bundle $79 shown in flow). Comparison vs horoscope/planner/cycle apps (~$195.97/yr).
- Free gift/lead magnet: "Find my best 2027 days" (3 questions -> 6 dates picked from real sky for birthday) + email notes opt-in.
- Trust/claims: NASA JPL DE440 ephemeris for planet positions; Swiss Ephemeris for birth chart; birth time zones/DST handled; 12:00 noon fallback if birth time unknown; private/encrypted mood/sleep/water/cycle notes off until opted in; download/delete data.
- Legal/footer: reflection/entertainment only, not medical/legal/financial advice; Terms/Privacy/Contact; © 2026 Spark Timing, Inc.

**Not verified from landing alone (needs deeper in-app/authenticated pass):** full signed-in app screens, exact onboarding fields, actual calculation outputs, payment/auth backend behavior, account sync, mobile add-to-home-screen flow, Spanish localization coverage beyond landing strings, email flows.

## Gap list vs existing replica (manojstars.github.io/subway-gymers/samaya-life-planner) — toward 100% fidelity
Baseline: replica is a hash SPA with routes for onboarding/birth/today/align/calendar/day/journal/people/reveal/settings/pricing/checkout/gift/mitra. "Parity 78" (reported by Muse) — gaps below are the delta to close.

| # | Gap (factual) | Evidence (original vs replica) | Priority | Notes |
|---|---|---|---|---|
| G1 | Landing page parity | Original is a rich marketing landing with hero, 3D sky demo, goal->golden-days demo, align-my-day demo, body/moon demo, 2027 curve, void-moon block, 6-looks switcher, comparison/pricing, FAQ, gift flow. Replica appears app-first (hash routes incl. #/pricing #/gift #/checkout) — landing sections/demo fidelity not confirmed. | P0 | Verify by side-by-side section audit; rebuild missing sections with own copy/layout. |
| G2 | Brand/copy must be clean-room "Samaya Life Planner" | Original brand is "Timing Life Planner / Spark Timing, Inc." Replica must not copy name/copy. | P0 | Audit all strings/assets for copied text/branding. |
| G3 | Pricing/offer model fidelity | Original: $69 holiday (was $99), one-time, all-2027, no renew; add-on report $39.99->$10, bundle $79; Stripe checkout; all sales final. Replica has #/pricing #/checkout routes but amounts/logic unverified. | P0 | Match factual offer structure; no real payment without approval. |
| G4 | Auth/sign-in + account sync | Original has sign-in (`/start?signin=1`) and "one account keeps plans in sync" across devices. Replica auth/sync not verified. | P0 | Define free-first/local-first approach; document what is not verifiable without backend. |
| G5 | Onboarding + birth-data capture | Original: birthday required; birth time optional (12:00 noon fallback, warns rising/houses estimate); birthplace/city for planet hours; DST/time zones handled. Replica has #/onboarding #/app/birth but field/validation parity unverified. | P0 | Core to chart accuracy. |
| G6 | Living birth chart + today's transits | Original: chart with today's planets moving across it; 3D universe (today/birth day). Replica has #/app/today #/app/reveal #/app/mitra but 3D/chart fidelity unverified. | P0 | Needs ephemeris-based calc (Swiss Ephemeris/astronomy lib) — confirm license/free option. |
| G7 | Golden days by goal (2027) | Original: pick goal (love/career/money/growth/more), marks best 2027 days with "why". Replica route/feature not confirmed. | P0 | Key differentiator. |
| G8 | Align my day (brain dump -> timed tasks) | Original: parses tasks, uses chart + 24 planet hours + void Moon to place tasks. Replica has #/app/align but logic fidelity unverified. | P0 | |
| G9 | Void Moon calendar (2027, to-the-minute) + time zone | Original: every 2027 void Moon on calendar before it starts; next void Moon in user's time zone. Replica has calendar but void-moon completeness/accuracy unverified. | P0 | Data/accuracy risk. |
| G10 | Calendar week/month with golden days + void Moons | Original: week+month views with overlays. Replica has #/app/calendar #/app/day/${date} but overlay parity unverified. | P1 | |
| G11 | My Year (4 lines) + 2027 energy curve | Original: career/love/money/growth across 2027, peaks/slow months, eclipses & Mercury retrogrades marked. Replica not confirmed. | P1 | |
| G12 | Habits & goals + streaks | Original: daily tick-off + streaks. Not confirmed in replica routes. | P1 | |
| G13 | Moon journal + pattern with Moon | Original: write and see own pattern with Moon. Replica has #/app/journal but pattern view unverified. | P1 | |
| G14 | Mood/sleep/water/cycle tracker (private/encrypted, off by default) | Original: side-by-side with Moon; off until yes; encrypted before storage; never sold/ads. Replica has no visible dedicated route; privacy/encryption claim unverified. | P1 | Privacy claim must not be made unless true. |
| G15 | Rituals (6 starter templates, editable) | Original: 6 starter templates you can edit/delete/swap. Not confirmed. | P1 | |
| G16 | Tarot | Original: a card when needed. Not confirmed. | P2 | |
| G17 | My people (compare charts, find evenings) | Original: compare charts and find evenings that suit both. Replica has #/app/people (+ detail) but comparison logic unverified. | P1 | |
| G18 | 6 looks/themes switcher | Original: 6 looks, switch any time, all included. Replica theme parity unverified. | P1 | |
| G19 | 3D universe / planet visualization | Original: fly through sky in 3D (today/birth day), drag/tap planet. Replica #/app/reveal/#/app/mitra unknown. | P1 | Heavy; confirm actual implementation. |
| G20 | Gift/lead magnet flow (3 questions -> 6 dates) + email capture | Original: 3-step gift flow, 6 dates from real sky for birthday, email notes opt-in. Replica has #/gift but flow parity unverified. | P1 | No unsolicited sends. |
| G21 | Localization (Spanish planner / English emails) | Original states "El planner está en español. Los correos llegan en inglés" and has `?lang=` handling. Replica i18n unverified. | P2 | |
| G22 | Legal/compliance pages | Original: Terms, Privacy, Contact, disclaimer (entertainment only). Replica not confirmed. | P1 | Own copy, factual. |
| G23 | Data export/delete | Original: "You can download or delete everything yourself". Not confirmed. | P1 | Required if privacy claim kept. |
| G24 | PWA/mobile install + responsive | Original: works on phone/tablet/laptop, add to home screen. Replica responsive/PWA unverified. | P1 | |
| G25 | Repo/hosting packaging | New repo `Manojstars/samaya-life-planner` is the target (Pages). Repo currently returns 404 unauthenticated; no push-ready content in workspace yet beyond recon. | P0 | Prepare push-ready structure; do not push. |

## Recommended build order (after recon approval)
1. **Recon sign-off (this report) + Muse confirms scope/priority.**
2. **Architecture pass:** data model (profile, chart, transits, tasks, journal, habits, trackers, people), calc engine choice (Swiss Ephemeris-compatible JS/WASM or astronomy-engine), storage (local-first), routing map.
3. **Design/brand pass:** "Samaya Life Planner" visual system (6 looks), own copy, no original assets.
4. **Build pass (P0 first):** onboarding/birth -> chart -> today/transits -> golden days -> align day -> void moons/calendar -> pricing/checkout stub (no live pay) -> landing.
5. **Build pass (P1):** year curve, journal patterns, habits, rituals, people compare, themes, gift flow, legal/export/delete, PWA.
6. **Test + diff:** unit tests for calc/date/void-moon logic, UI smoke, side-by-side diff against original checklist, parity score.

## Push-ready structure (prepared in workspace; NOT pushed)
```
samaya-life-planner/
  RECON.md          # this recon report
  features.csv      # feature map + gap status
  README.md         # repo purpose + deploy notes (no secrets)
  .gitignore        # basic
  (build/ to be added after approval: index.html, assets/, src/, tests/)
```
Target repo name: `samaya-life-planner` (no clash with existing `subway-gymers/samaya-life-planner`; different repo). Suggested Pages path: `https://manojstars.github.io/samaya-life-planner/`.

## Risks / not verified
- I inspected only the public landing page and the live replica bundle surface; I did **not** log in, purchase, or inspect authenticated app state.
- Replica "parity 78" number is from Muse's task card; I did not compute a numeric score.
- Exact calculation parity (golden days, void moons to-the-minute, planet hours) cannot be confirmed without running both apps with the same birth data.
- The new GitHub repo URL returned 404 to an unauthenticated check; existence/access not verified from here.
- No code was built/changed beyond recon files; no tests run.
