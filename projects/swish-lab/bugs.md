# Swish Lab bug list

Full review pass on 2027-01-01. Each entry: page or endpoint, what happens,
expected behavior, severity, status.

## API

1. **GET /api/today ignores `?date=`** — `?date=2026-12-31` returned the
   `20270101` slate. Expected: the games on the requested PHT date.
   Severity: wrong data. Status: fixed (`buildTodayDate`, worker). Verified
   live: `2026-12-31` returns date `20261231` with 6 final games; `2027-01-01`
   returns the current slate; a bad date returns 400 `bad_date`.
2. **GET /api/standings served a stale cache** — `updated` was ~5.6 hours old
   because the saved standings had a 12-hour TTL. Expected: refresh after
   game nights. Severity: stale data. Status: fixed (TTL now 1 hour).
   Verified live: `updated` is now minutes old.
3. **GET /api/playerlog returned 400 for `?athleteId=`** — the route only read
   `id`. Expected: accept the same athlete id under either name. Severity:
   broken API call. Status: fixed (accepts `id` or `athleteId`). Verified live:
   both return 200.
4. **GET /api/game-props cold path returned pass 0 for every game** — a cold
   isolate reads the saved board, and the gate needs each game's tip-off time
   from `board.games`. Older saved boards can lack it. Severity: wrong data.
   Status: fixed (candidate now stores `start`; `gamePropsOfBoard` and the new
   counts function fall back to it). Verified live: 9 games, pass equals the
   real 65% / 1.70 / 7-of-10 count per game (DEN @ MIN = 5).
5. **Error 1102 (Worker exceeded CPU limit) on /api/rec-history, /api/game
   and /api/game-props** — intermittent `503 error code: 1102` pages from
   Cloudflare, found during the endpoint check. Expected: 200 with data.
   Severity: breaks the page. Status: fixed. Rec history caches its response
   for 20 s and rebuilds/settles at most once a minute. The props index counts
   without building full prop objects and reads one saved board (today first).
   Game detail is cached for 15 s. Verified live: 8 of 8 calls returned 200
   for each route after deploy.

## UI / front end

6. **Expired sign-in kept the app in a broken "signed in" state** — the saved
   email stayed as the user after the token refresh failed, so Top Picks,
   Builder, Player Checker and Fantasy showed "The server may be busy" with a
   Retry that could not work. Expected: sign out and show the sign-in prompt.
   Severity: breaks the page. Status: fixed in `App.tsx` (any token error other
   than a network drop clears the session; a 401/403 from `/api/board` also
   signs out). Verified live: header shows "Sign in" and the signed-out
   prompts load.
7. **Header overflowed on a 390px phone screen** — the account button ran past
   the right edge (`scrollWidth` 381 vs 375). Expected: no horizontal scroll.
   Severity: visual only. Status: fixed (tighter gaps, account name capped to
   88px and truncated). Verified live at 390px: `scrollWidth` equals the
   viewport width, no element past the edge.
8. **Today page showed leaked template text** — "Top 5 of the day: 65%+
   chance, $1.70+ odds, $7 of last 10" from `${...}` inside JSX text.
   Expected: real numbers. Severity: visual / wrong text. Status: fixed in
   `Today.tsx`. Verified in the build output; live check below.
9. **Game sheet Props tab showed "Tip time TBD" for a live game** — the header
   only read `game.time`, which exists for upcoming games. Expected: the
   period and clock for live games and "Final" for finished games. Severity:
   wrong label. Status: fixed in `GameSheet.tsx`.
10. **Standings tab said "NBA 2027-28 regular season"** — the ESPN season year
    is the end year. Expected: 2026-27. Severity: wrong label. Status: fixed
    in `StandingsTab.tsx`.
11. **Settings said odds come from "xbet feed, with Bovada as backup"** — the
    only real feed is Bovada; xbet is a label. Expected: true source.
    Severity: wrong label. Status: fixed in `Header.tsx`.
12. **Top Picks counted every game as live** — the live call block said "9
    games live" when 1 game was in progress. Expected: only games with live
    status. Severity: wrong data. Status: fixed in `Picks.tsx` (`liveNow`).
13. **Stale hardcoded "97% settled win-rate" copy** on Top Picks and in My
    Record ("What we fixed") — the real quarter calls record was 20W-2L
    (90.9%) and changes daily. Expected: no fixed number; state the rule.
    Severity: wrong label. Status: fixed in `Picks.tsx` and `Record.tsx`.

## Checked and OK

- Public API routes return 200 and `Cache-Control: no-store`: /api/today,
  /api/live, /api/standings, /api/teams, /api/game-props, /api/game,
  /api/rec-history, /api/announcements, /api/gc-bets. `/api/board` returns 401
  signed out. `/` is `no-cache, no-store, must-revalidate`; hashed assets are
  `immutable`.
- Follow-up live checks: API `/api/rec-history?range=all` returns only 1.70+
  items; Live page has no spread card and no xbet buttons; floating Save bet
  pill is on screen at 390px; Player Checker and Picks tables fit 390px with
  sortable headers.
- Signed-out pages: Today, Top Picks, Builder, Record, Live, Research tabs
  (Teams, Lineups, Matchups, Player Checker, Hot Tips, Standings, Fantasy,
  Favorites, Community) show content or a sign-in prompt, no overflow at
  390px, no console errors.
- Modals checked at 390px: Auth, Settings, More, Global Search, Game sheet
  tabs (Summary, Box score, Plays, H2H, Stats, Standings, Props), Player
  Checker from a prop row (no bet buttons on props under the gate).

## Follow-up pass (John, live betting on BKN @ SAC, 2027-01-01)

14. **Old history items below 1.70 odds** — the saved recommendation history had
    1,120 items; 713 were below 1.70 (70 totals / live calls, 643 player
    props). Status: fixed. A one-time stored-data pass removed 713 items and
    kept 407 (backup in `backup/rec_history-before-clean-20270101.json`). The
    worker now drops any item under 1.70 on read, on merge and before save
    (`REC_MIN_ODDS`), so they do not come back.
15. **Phantom live spread on the Live page** — Best Live Pick was "LIVE SPREAD
    · REST OF GAME BKN -31.5" at 2.00 model odds, which is not an xbet market.
    Status: fixed. The model spread is removed from `buildRecommendations`.
    Model lines with no posted market (pace-based) are moved to "Model
    estimates only · not a real market" with no bet buttons. Live book prices
    are shown as "Model odds (estimate, not a book price)".
16. **Recorded-only calls had no buttons** — calls under 1.60 odds only showed
    a label, so John could not save his real Q3 Under 55.5. Status: fixed.
    Recorded-only calls keep the "Not recommended" label and now have Save bet
    and Add to parlay. Save bet writes the bet to My Record singles, where it
    settles from the quarter scores.
17. **Builder blocked real bets under 1.70 odds** — Status: fixed. Builder has
    a "Track a bet you placed" form (bet text, odds, stake). It saves as a
    tracked single in Saved slips and My Record, marked "Tracked · Real bet,
    not a recommended leg", with Won/Lost/Push/Pending buttons.
18. **John's two real bets were not in his record** — Q3 Under 55.5 at 1.895,
    stake 311, WON (Q3 total 55); Q4 Over 55.5 at 1.67, stake 589, WON (Q4
    total 61). Status: added to his saved slips (results already Won) and to
    his live bet history singles as settled Won with the settlement text.
    Account uid `DFXJHRO3kOh5y0cb1uI6MuBIn2d2` (the account with the saved
    3-leg parlay).
19. **xbet button did not work on his phone** — every "Open in xbet" button
    used a made-up URL (`1xbetasia.com/event/<espnId>`) that does not exist.
    Status: fixed. Removed every button, auto-open and link, and deleted
    `app/src/lib/xbet.ts`. No external xbet link is left in the app. Copy
    buttons (Copy for 1xBet / Copy slip) stay; they only copy text.
20. **Live page was too long to reach the save area** — Status: fixed. A
    floating "Save bet · <game> <pick>" pill sits above the bottom nav on
    phone widths and saves the best real live call to My Record from any
    scroll position.
21. **Picks / props filters and sorting** — Status: fixed. The picks list
    type filter now reads the prop type from the pick when `type` is missing,
    search also matches the prop name, and sorting works from sortable column
    headers. The picks list and the Player Checker props list are now tables
    with sortable headers (Pick / Hit / Chance / Odds) that fit 390px. Props
    also have a type filter (Points, Rebounds, Assists, Threes, Combos).

22. **History items under 65% chance** — Status: fixed. The 65% chance gate
    was added next to the 1.70 odds floor. Backup at
    `backup/rec_history-before-chance-clean-20270101.json`; 339 of 411 stored
    items were removed (180 props, 148 team picks, 9 slips, 2 totals). 72 kept:
    65 pregame items at 65%+ chance and 7 live quarter calls already
    recommended at 50–56% chance (John's exception, odds 1.74+).
23. **Duplicate live calls in history** — Status: fixed. One live call = one
    entry keyed by game + quarter + pick + line. Q2 Over 57 appears once.
    Synthetic pace lines and calls under 1.60 odds are not recorded.
24. **Saved call saved again as a new bet** — Status: fixed. `addSingleBet`
    and `addParleyBet` return the existing record for the same selection.
25. **Pages too long** — Status: fixed. Smaller titles and spacing on Today,
    Top Picks, Builder, Research, My Record and Live. Record history shows 8
    items with "Show 20 more"; long details are behind taps, `<details>` or
    modals. Today's estimates banner was removed.
26. **Live page long scroll** — Status: fixed. Horizontal team pills with
    score and clock; only the selected game is shown. Parlays, call record,
    next tip-offs and finals are collapsed.
27. **Live recommendation alert and late Oracle alert** — Status: fixed.
    A real-market live call at 1.60+ odds raises a pop-up and a bell alert on
    any page; tap opens the call on the Live page. Oracle alerts skip the
    removed model spread and never fire after a quarter or game is decided.

## Not verified

- Signed-in pages with live data (Top Picks with picks, Builder legs, Player
  Checker list, Fantasy table, My Record account data): the preview login is
  expired and there is no test account password. Code paths were reviewed.
- Real Android Chrome device: checks were done in the desktop browser at a
  390x844 viewport.
- Live recommendation pop-up on a real posted market line: at check time all
  live games had pace lines only, so the 390px screenshots use a browser-only
  patch that marks live lines as market. The real API check found no calls
  under 1.60 odds and no non-live item under 65% chance or 1.70 odds.
- Tap on "Open on Live" was not clicked in a screenshot run; the Live focus
  handler and alert wiring were checked by typecheck only.

## Logic and UX pass (batch 4)

28. **Two live recommendation systems contradicted each other** — the legacy
    `buildRecommendations` in `Live.tsx` had no GOOD/RISK rating, no lock and
    no market check, and was shown next to the new call list. Status: removed.
    One call list now uses `app/src/lib/liveCalls.ts`.
29. **RISK calls were recommended and had bet buttons** — Status: fixed.
    `rateCall` marks the value side (and any no-market line) RISK. RISK and
    model-only calls get no bet buttons; Picks, the floating Save bet, the
    live call alert and ready-made parlays use GOOD recommended calls only.
30. **Live call recommendation was not locked** — a call could leave the
    recommended list when its odds moved under 1.60. Status: fixed with
    `swish-live-recommended` (app) and `firstOdds` lock in the worker.
31. **Live calls between 1.60 and 1.69 odds were dropped from history** — the
    live gate used the 1.70 pregame floor. Status: fixed (`REC_LIVE_MIN_ODDS`).
32. **Live call record never saved or settled** — `settleLiveCall` read
    `Number(game.total)` (an object) and `recordOf` returned null, so
    `addCallBet` saved nothing. Status: fixed. The call log is in
    `live-call-log`, settled from quarter line scores and finals.
33. **Worker recorded a live full-game total the app never shows** — Status:
    fixed. `recsFromLiveView` records live quarter calls only.
34. **Oracle advice could fire on a leg whose game has no posted market** —
    Status: fixed (`leg.market === "total"` and `lineSource === "market"`).
35. **Settled Builder slip could be saved again as a new bet** — Status:
    fixed. `saveSlipBet` returns the existing record.
36. **Live page details were in an inline list and the floating Save bet
    hid when no game was live** — Status: fixed. Details open in a modal
    sheet; the floating Save bet shows on the Live page whenever data is
    loaded. Record history has sortable column headers.
37. **Live alert did not react to 2-second score updates** — the Live page did
    not dispatch `swish-live-update`. Status: fixed in `load()`.

## Not verified (batch 4)

- Live settlement on a real quarter end / overtime was checked in code and by
  typecheck, not watched live in a browser.
- Screenshots use a browser-only patch that marks live games as market lines
  because the public API had pace lines at check time. The tap on "Open on
  Live" and signed-in pages (Record sort headers, Builder, Picks) were not
  clicked in a screenshot run.

## Model-estimate save blocker (batch 5)

38. **John could not save his xbet single bet on a model-estimate call** —
    PHX @ NY Q2 over 55 showed "Model estimates only ... No bet buttons", and
    the only path was the floating pill tracked form. Status: fixed. Every
    call card now has Save bet, including model estimates (safe side keeps the
    "not a recommended pick" label). Tap opens one confirm sheet: odds are
    prefilled with the shown odds, stake is optional. One tap on "Save single
    bet" saves to My Record -> Bet history.
39. **Floating pill saved a different game** — it picked the best live call
    across all games. Status: fixed. It now targets the selected game's call
    (recommended first, else the safe estimate call).

## Not verified (batch 5)

- Saving was tested signed out (local My Record); syncing the saved single to
  the account while signed in was not clicked.
- WON / LOST display in My Record was not seen for this new save: the Q2 call
  was still in progress, so the card showed PENDING with "Q2 not finished
  yet". Settlement code is the same `settleLeg` path used before.
- Screenshots patch the quarter chance to 56/44 in that browser only to show
  a SAFE model-estimate call.

## One rating: SOLID / GOOD / RISK (batch 6)

40. **Too many call labels (ESTIMATE, SAFE, GOOD, model-estimate wording)** —
    John asked for one rating with three labels. Status: fixed. Every call and
    pick now shows one badge: SOLID (posted market line, 70%+ chance, 1.70+
    odds), GOOD (posted market line, 65%+ chance, 1.70+ odds) or RISK
    (everything else, including model-estimate calls). Only SOLID and GOOD are
    recommended, alerted, added to picks and history. The old ESTIMATE badge
    and the "MODEL ESTIMATE CALLS · NOT RECOMMENDED" heading are gone; one
    short line still says when the line is a model estimate. Live cards, Top
    Picks, Today, Research Hot Tips, Builder legs, history, My Record saved
    bets and live call alerts all use the same badge.
41. **Live quarter calls cannot meet 65%+ chance and 1.70+ odds together** —
    live odds are model fair odds (100 / chance), so the two rules conflict.
    Status: decided. Live keeps the 1.60+ odds gate: SOLID at 1.70+ odds, GOOD
    at 1.60-1.70 odds, RISK below 1.60 odds, on a model line, or on the value
    side. A recommended call stays recommended (and keeps its badge) if its
    odds drop later.

## Not verified (batch 6)

- Screenshot `shots/rating-solid-good-risk-history-390.png` uses a browser-only
  patch that clones one real quarter call into a SOLID (1.85, market line) and
  a GOOD (1.65, market line) row and keeps one as RISK (pace line).
- Signed-in pages (Top Picks, Research Hot Tips, Builder legs) were not
  clicked in a browser. They share `RatingBadge` / `ratePick`, and the build
  and typecheck pass.
- No new SOLID or GOOD live call occurred naturally after deploy; the Live
  screenshot uses a browser-only patch that marks NY @ PHX as a posted market
  line at 57% (1.75 odds -> SOLID). The live call alert in
  `shots/rating-live-alert-solid-390.png` came from that same patched call.

## Saved-bet monitoring (batch 7)

42. **John's saved pace-line Q3 Over 55 single got no advice and no alert** —
    `oracleAdviceFor` returned null for any game without a posted market line
    (`lineSource !== "market"`). Status: fixed. The market-line condition is
    removed for saved-bet advice. **Saved-bet advice no longer requires a
    posted market line**; it works on pace (model) lines too. The market-line
    condition stays only for recommending new live calls. Settlement is
    unchanged.
43. **Alerts did not say which saved bet it was, and tap did not open it** —
    the alert now carries the saved single or parley leg, badge, game, pick,
    line, quarter, odds, stake, chance now, score and clock, the advice word
    (with the previous word) and one short reason. Tap opens My Record and
    that saved bet's details sheet. My Record -> Bet history shows an advice
    line on each pending saved single and parley leg, and a `Details` button
    opens the same complete fields. Advice refreshes on every `/api/live`
    poll (2s while live, 4s after two unchanged polls).

## Not verified (batch 7)

- Screenshots use a browser-only patch: one pending pace-line single
  (NY @ PHX Q4 Over 55, odds 1.79, stake 1) is seeded in localStorage, the
  game is kept live in Q4, and the Q4 projected total changes after 7s so
  advice moves from Hold to Hedge.
- A pending parley leg advice line, parley details sheet and parley-leg alert
  were built but not clicked in a browser. Only a single was tested.
- Signed-in sync of the saved-bet advice alert was not tested; the run was
  signed out (localStorage).
- No alert is raised once the quarter or game is decided; this was checked in
  the code, not in a browser run.

## Live call lock (batch 8)

44. **Live call flipped side between polls (NY @ PHX Q4 showed one side, then the other)** — the recommendation was rebuilt on every poll, so when the model changed its mind the old call disappeared and the other side became a new call with a new alert. Status: fixed. The first recommended call of a game + quarter is now locked: side, line, odds and badge stay frozen until the quarter ends. The card keeps the locked pick, shows current chance and `Still recommended · chance now X%`, and only inside `Why this call` shows `Model now favors Under 55 (59%). This is not a new call.` The opposite side is never shown as a call, never alerted and never added to history for that quarter. History (worker) keeps one locked entry per game + quarter. Saved-bet advice still updates for the locked bet. `/prototype.html` has the same lock (hash `7f0ad9741d3af952c787c1b92b4d62f2e001f6865bb344e9f4687c9534a305f6`, 78,776 bytes).

## Not verified (batch 8)

- The locked-call screenshot uses a browser-only `/api/live` patch that starts a market-line Q4 at 58% (locked Over 55, SOLID at 1.72) and then flips to 41/59 so the model favors Under 55.
- Worker history dedupe for a flipped quarter was checked by reading the code and `node --check`, not against live rec_history data.
- The prototype flip/demo button was checked by hash and code, not clicked in a browser.
- Win rate: no change to pick gates (65% / 1.70+ pregame, 1.60+ live) was made. A higher win rate is not promised.

## 2026-12-31 Fixes
- **Removed leftover external bookmaker link in Live**: Removed `<a href="https://1xbetasia.com/">Open xbet</a>` from `app/src/pages/Live.tsx` and cleaned remaining `xbet`/`1xBet` text labels across the app and prototype.
- **Root dev server Vite resolution**: Updated `/server.mjs` to resolve `vite` from `app/package.json` via `createRequire` because workspace installs did not hoist `vite` to root `node_modules/`.
- **Service Worker API safety**: Explicitly excluded `/api/*` from caching in `app/public/sw.js` so live scores, odds, and auth are always fetched from network.
- **Open gap — automated 390px browser screenshots**: Chromium/Playwright are not installed in this container, so automated pixel screenshots could not be captured inside the environment.

## 2027-01-01 Today stuck on "Loading today's picks board…" with 0 picks
- **Symptom**: signed-in Today page kept "Loading today's picks board…" all evening while the board had 0 picks.
- **Cause**: Today.tsx treated `picks.length === 0` as still loading (`user ? Loading` fallback), so a board that loaded empty never showed the empty message.
- **Fix**: Today now takes `boardLoading`. Loading text shows only while the board request runs; after load with 0 picks it shows "No pick cleared both 65%+ chance and 1.70+ odds yet. Lines may post later."
- **Also**: a saved sign-in that cannot be restored now clears the session instead of leaving a stuck signed-in shell; a rejected token during a board refresh signs out and asks to sign in again.
- **Deployed**: 2027-01-01 19:3x PHT, version 89beb62a (first pass e9112295).

## 2027-01-01 No Sign in / Sign out on phone
- **Symptom**: on mobile the app looked signed in with no Sign in or Sign out anywhere.
- **Cause**: the account block lived only in the desktop sidebar, hidden below lg.
- **Fix**: Settings sheet (opened from the header gear on phone) now shows "Signed in as <email>" with Sign out, or "You are signed out" with Sign in.
- **Deployed**: 2027-01-01 19:40 PHT, version d9073fc6.

## 2027-01-02 Historical chance evaluation
- Added `scripts/evaluate-calibration.mjs` and `npm run calibration:report -- <rec-history.json> [holdout-days]` to evaluate settled Top 5 props, other pregame props and real-market live quarter calls separately; pregame props are also split by prop type.
- Reports predicted-vs-actual chance, calibration gap, model Brier score, prior-period baseline Brier score and probability bins. It excludes pending/push/non-prop/invalid records.
- The report is diagnostic only and never modifies model chances or pick gates. Require a meaningful holdout sample before calibration changes; this workspace has no live history export to justify changing prediction values.
- Verified with six focused tests, TypeScript validation, syntax checks, and the protected prototype verifier.


## 2027-01-02 Top 5 and Live selection
- Daily Top 5 now uses up to five qualifying player props only, one per player, ranked by `propLegScore`; handicaps and totals remain available outside the Top 5. The Picks page description matches the 65% chance, 1.70 odds and 7-of-last-10 gate.
- Live parlay suggestions now use the live 1.60 odds gate without applying the incompatible pregame 65% chance threshold.
- Validation: worker syntax, calibration tests, app TypeScript, and protected prototype checks passed. Browser preview was verified using clearly labelled synthetic demo picks; external API/font requests were unavailable in this environment. No deployment.


## 2027-01-02 Full player-prop research gate
- The Worker now checks all stored posted player-prop candidates against the market/date gate plus recent-line cushion, minutes trend, assist-role and opponent context before ranking; Top 5 is chosen from the full pool, capped at five unique players. The same full research gate filters recommended props and pinned recommendations.
- The client revalidates server Top 5 flags against the same market, last-10, Manila-date and research gates so stale flags cannot bypass checks.
- Worker syntax, TypeScript, six calibration tests, focused pick-research tests, app production build and prototype verification passed. Build reports the existing large-chunk advisory. Browser preview used demo/history data; no deploy.
