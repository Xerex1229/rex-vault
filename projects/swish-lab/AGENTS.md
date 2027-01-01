# Swish Lab agent notes

## Secrets and safety

- Never print, commit or attach secret values. Say only that a value exists and works.
  `.dev.vars` is gitignored and not tracked: never commit or print its secrets.
- `/prototype.html` must stay 78,776 bytes with SHA-256
  `7f0ad9741d3af952c787c1b92b4d62f2e001f6865bb344e9f4687c9534a305f6`. It now
  carries the live-call quarter lock and the "Show model flip" demo button.
  Check it after every build and deploy
  (`node scripts/verify-prototype.js hosting/public/prototype.html`).
- Use `scripts/build-preserve-prototype.sh` to build (it restores the file from
  `hosting/prototype-canary.bin`).
- Never place bets and never store or automate an xbet login. Do not add xbet
  links or "Open in xbet" buttons: the old `1xbetasia.com/event/<id>` URLs
  were invalid and did not open on a phone. They were all removed on
  2027-01-01. Save buttons only save a tracked bet to My Record, and no
  external xbet link opens. Copy buttons that only copy text are fine.
- The app is English, phone-friendly, with the soft warm orange theme.

## Pick rules

- A pick is shown only when it passes ALL of these: chance **65%+**, odds **1.70+**,
  **7 of the last 10** games vs the line, and the game starts on the board's Manila
  (PHT) date. This applies everywhere: Top 5, Other Top Picks, "Top picks right now",
  and the board's `picks` list. The worker and the UI both filter.
- No pick if nothing passes. When nothing passes, show a short plain-words line that
  says why (65% / 1.70 / 7-of-10, pinned list does not count as a pass).
- `PINNED_TOP5` / `PINNED_OTHER_TOP` are hand-researched lists kept as a labelled
  **Pinned** list only. They do not set the Top 5 and do not bypass the gate.
- Top 5 is chosen by the gate from the full real prop pool, ranked by `propLegScore`.
- No team total Overs. Team totals stay in Research only and are marked lower confidence.
- Chance calibration: automatic props subtract 22 points, team picks 10, team totals 25
  (clamp 5-95). Curated pins keep their own chance. Do not calibrate twice.
- Live calls: minimum **1.60 odds**. Calls below 1.60 are **recorded only**. Live
  parlays use calls at 1.60+ odds only.
- Race to 10 is removed. Do not add it back.

## Prop data (Bovada only)

- The only real prop source is Bovada (`BOVADA_URL`). xbet has no readable feed: the
  site returns an HTML page after a 302, so it is not parsed. `BOOK = "xbet"` is a
  label only; lines and prices come from Bovada's decimal odds.
- Fetch budget is 40 subrequests. A warm slice covers up to 2 games (rosters + player
  logs + one mate log). Cron and `/api/warm?key=...` fill all games.
- `buildCandidates` stores **every real line and both sides** the book posts with its
  model chance (points, rebounds, assists, threes, P+R, P+A, R+A, PRA). Do not drop
  props early; the gate filters picks later.
- Saved board shape is `boardV` 6. Stored candidates feed `/api/board`,
  `/api/checker` (Player Checker) and `/api/recommendations`, so all three read the
  same live props.
- Players with no book line show their ESPN stats and splits, a clear "No line from
  the book" note, and no Single bet / Add to parlay buttons.

## Cache rules

- `wrangler.jsonc`: `assets.run_worker_first: true` and `html_handling: "none"`, so the
  Worker sets every header. The Worker fetches `/index.html` for `/` and `/index.html`.
- `/` and `/index.html` (and other HTML files) are served with
  `Cache-Control: no-cache, no-store, must-revalidate`, plus `Pragma: no-cache` and
  `Expires: 0`, and no ETag/Last-Modified.
- `/assets/*` (hashed) are served `Cache-Control: public, max-age=31536000, immutable`.
  Other `.css` files use `no-cache, must-revalidate`.
- Vite `emptyOutDir: false`. `scripts/prune-old-assets.js 7` removes hashed files older
  than 7 days, so the last few builds stay alive for a stale `index.html`.

## API notes (2027-01-01 review, see docs/bugs.md)

- `GET /api/today?date=YYYY-MM-DD` (or `YYYYMMDD`) returns that PHT date's
  slate through `buildTodayDate` (reads the two US scoreboard days, keeps the
  games whose PHT tip-off date matches). A bad date returns 400 `bad_date`.
- `GET /api/playerlog` accepts `id` or `athleteId`.
- Standings TTL is 1 hour (`STANDINGS_TTL`); they move after game nights.
- Saved candidates store `start`. `gamePropsOfBoard` and
  `gamePropsCountsOfBoard` use it when `board.games` has no start, so the
  props gate works on a cold read of an older saved board.
- Cloudflare error 1102 means the Worker hit the CPU or memory limit. Keep
  heavy routes cheap: `/api/rec-history` caches each range for 20 s and runs
  its board merge / settle sync at most once a minute (`cache.recSyncAt`);
  `/api/game-props` with no id uses `gamePropsCountsOfBoard` (counts only) and
  caches 30 s; `savedBoardForProps` reads one saved board, not three;
  `/api/game` caches detail for 15 s per game id.

## Rules from the 2027-01-01 live-betting pass

- Recommendation history keeps only items at 1.70+ odds (`REC_MIN_ODDS` in
  `hosting/worker.js`: `recPassesOdds` on read, merge and save). Do not record
  below-1.70 items in history. 713 items were removed from `rec_history`.
- Live page makes no synthetic markets. The model spread is gone. When
  `game.lineSource !== "market"` the totals are model estimates only: show
  them in the "Model estimates only · not a real market" block with no bet
  buttons. Live odds are always labeled model odds (estimate).
- Calls under 1.60 odds stay "Not recommended" but are usable: Save bet saves
  them as tracked bets in My Record singles (they settle from quarter
  scores), and Add to parlay works. No xbet tab opens from a save.
- Builder has "Track a bet you placed" (`saveTrackedBet`): a real bet below
  1.70 odds is saved as a tracked single in Saved slips and My Record, marked
  "Tracked · Real bet, not a recommended leg", with result buttons.
- Live page has a floating "Save bet" pill above the bottom nav
  (`bottom-[calc(env(safe-area-inset-bottom)+64px)]`, z-30). Keep it when you
  edit the Live page; keep `pb-20` on the Live page root so content clears it.
- Picks list and Player Checker props list are tables with sortable header
  buttons (fixed table layout, fits 390px). Picks type filter uses
  `pickTypeOf` (falls back to parsing the prop name). Props have a type filter.

## App safety and UI

- `app/src/main.tsx` wraps `<App />` in an error boundary. On a render crash it shows
  a readable message and a **Back to Today** button instead of a blank page.
- Saved AI usage in `localStorage` (`gemini-usage`) is read through
  `readGeminiUsage()`. It accepts missing, `null`, partial or bad JSON (fixes the My
  Record `lastReset` crash).
- Never put JSX tags inside a string literal. Build markup with JSX (`<>...</>`).
  Never put `${...}` template text inside JSX text either (Today's Top 5 line
  showed a literal `$1.70+` until the 2027-01-01 review).
- Session expiry: `App.tsx` signs out and clears the saved session on any
  token error other than a network drop, and on a 401/403 from `/api/board`.
  Do not keep the saved email as a signed-in user with a dead token.
- Header fits a 390px screen: tight gaps, account name capped to 88px and
  truncated. Check `scrollWidth` equals the viewport width after UI edits.

## AI reasoning

- `POST /api/reason` with `{ pick: {...} }` returns
  `{ why, against, risk, chance_note, usage, source, error }`.
- Primary model: Cloudflare Workers AI (`AI` binding, default
  `@cf/meta/llama-3.1-8b-instruct-fast`, secret `AI_MODEL` can change it). Gemini
  (`GEMINI_API_KEY`, default `gemini-3.8-flash`) is an optional fallback. Results are
  cached per pick hash for 6 hours; errors are not cached.
- `usage` is `null` unless the model returns token counts. The app shows tokens only
  when present.
- If no model answers, the endpoint returns `null` and the app uses the rule-based
  text. Add `"debug": true` (or `?debug=1`) to get `{ error: "reason_unavailable",
  aiModel, aiStatus, aiMessage, geminiModel, upstreamStatus, upstreamMessage, at,
  colo }` instead of `null`; errors are logged with the key scrubbed.
- Usage is saved in `localStorage` key `gemini-usage` and shown in My Record.

## Features and behaviour

- Separate win rates: live quarter calls, player props, team picks, full-game totals
  and Best slips each show their own W/L/P/pending and hit rate (Record and KpiStrip).
- Top Picks after the day ends keeps today's Top 5 with final results, a day summary
  and "Next Top 5 at 9:00 PM.". Per-rank Top 1 to Top 5 records exist on Picks and Record.
- Tapping a Top Picks card (or a Best slip player name) opens the full Player Checker
  view: OVER/UNDER badge, ESTIMATED LINE / ODDS / PROJECTION, FAIR ODDS, VALUE BET,
  probability bar, last 10 chart with Minutes / FGA / FG% / Projection toggles and
  next game projection. There is no raw "Show details" markup.
- Player Checker: search box, injury chips (OUT / DTD), green/red last-10 chart,
  Most likely props, Why it fits and Risks boxes, recent opponents, next game projection.
- Live: best live pick first, other live calls, quarter calls, Oracle advice, Your bets
  today, win chance and projected total.
- Live calls need 1.60+ odds (`LIVE_CALL_MIN_ODDS = 1.6` in `app/src/lib/liveCalls.ts`).
  A call with `recordOnly: true` (or odds below 1.60) is never a Best Live Pick, has no
  Single/Parlay buttons and is never shown as a pick on Picks. It appears only in a
  separate "Recorded only (below 1.60 odds)" list, clearly marked not recommended.
  The saved call history still records these calls. Fix: `LiveRecommendations` and
  `LiveCallsSection` filter at 1.60, and Picks shows only `livePickCalls` (1.60+).
  Also fixed `buildLiveCalls` in `app/src/lib/liveCalls.ts`: it passed arrow
  functions as field names, so it read 0 for chance and returned no calls. It now
  passes the real field names (`"over"`, `"under"`).
- UX pass: game details (stats, standings, props) behind "Show details"; Today day
  summary on top.

## Deployment and checks

- Deployment: `npx wrangler deploy` (Worker `app`, `wrangler.jsonc`, AI binding `AI`,
  assets binding `ASSETS`, cron `*/3 * * * *`).
- Checks: `cd app && npx tsc --noEmit` and `bash scripts/build-preserve-prototype.sh`
  (the build must keep the prototype exact). Re-check the prototype hash after deploy.
- Test `POST /api/reason` with a real pick body and check `/` and `/assets/*` headers
  after every deploy.

## History gate and live calls (batch 3)

- `REC_MIN_ODDS = 1.70` and `REC_MIN_CHANCE = 65` in `hosting/worker.js`.
  Pregame history items need 65%+ chance and 1.70+ odds (`recPassesGate`).
- Exception: a live quarter call (`over_under`, scope Q1–Q4) needs 1.60+ odds at
  first recommendation and stays in history when its live chance or odds drop
  later. It is recorded only from a real posted market line (`lineSource`
  `"market"`); synthetic pace lines are never recorded.
- One live call = one history entry, keyed by game + quarter + pick + line
  (`liveCallKeyW`, also `liveCallKey` in `app/src/lib/liveCalls.ts`).
  `mergeRecItems` and `/api/rec-history` merge duplicates and keep the extra
  fields `firstRecommendedAt`, `firstChance`, `firstOdds`.
- `addSingleBet` / `addParleyBet` never add a second record for a selection
  that is already saved (pending, won or lost).
- Live Oracle: no advice for `market === "spread"` legs; advice-change alerts
  fire only while the game is live and the quarter or game is not decided.
- Live alerts: `App.tsx` polls `/api/live` every 20 s on every page (plus on
  `swish-live-update`). A live call with a real market line and 1.60+ odds
  raises one alert per call (`swish-live-call-notified` in localStorage),
  shown as a pop-up and in the bell. Tap opens the call on the Live page
  (`focus` prop: gameId + callKey). No toast bar.
- Live page: horizontal team pills with score and clock, one per game; only
  the selected game is shown, with parlays, call record, next tip-offs and
  finals behind `<details>`. `scripts/shots-390-batch3.mjs` takes the 390px
  screenshots and patches `/api/live` in that browser only to show market
  lines when the public API has pace lines.

## Model rules (logic pass)

- One place decides live call status: `app/src/lib/liveCalls.ts`.
  - `rateCall(call, game)`: GOOD = real posted market line (`lineSource ===
    "market"`) and the safe side (`kind === "safe"`). RISK = value side or no
    posted market.
  - `isRecommendedCall`: GOOD, real market, 1.60+ odds at first recommendation
    (`LIVE_CALL_MIN_ODDS`), or locked in `swish-live-recommended`.
    `rememberRecommendedCalls(games)` locks a call. A locked call stays
    recommended when chance or odds move later.
  - `isRecordOnlyCall`: GOOD below 1.60 odds, never recommended, keeps Save bet
    and Add to parlay.
  - RISK calls and model-only lines have no bet buttons. Picks, the Live page,
    the floating Save bet, the live call alert and oracle advice all use these
    helpers. The old `buildRecommendations` in `Live.tsx` was deleted.
- History (`hosting/worker.js`): `REC_MIN_ODDS = 1.70`, `REC_MIN_CHANCE = 65`,
  `REC_LIVE_MIN_ODDS = 1.60`. Live quarter calls are judged on `firstOdds`
  (1.60+) and stay locked: `mergeRecItems` keeps their first chance, odds,
  pick, line and result. `recsFromLiveView` records live quarter calls only.
- Settlement: `settleLiveCall` (app) settles from quarter line scores and the
  final score (overtime counted in the final total). The worker settles the
  same way in `settleRecItem`. `addCallBet` writes `live-call-log` and
  `updateCallsState` settles it on score updates.
- `saveSlipBet` and the live bet adders never save a selected bet again once
  it exists in My Record (pending, won or lost).
- Oracle advice (`oracleAdviceFor`) needs `leg.market === "total"` and
  `game.lineSource === "market"`; no alert after a quarter or game is decided.
- Live details open in a `Sheet` modal. The floating Save bet shows on the
  Live page whenever live data is loaded and opens the tracked bet form only
  on tap. Record history has sortable column headers (Pick, Chance, Odds,
  Result).

## Saving live calls (blocker fix)

- Every live call card is savable: GOOD recommended (market line, 1.60+), GOOD
  recorded-only (market line under 1.60) and model estimates (no posted line,
  safe side). RISK / value side cards still have no bet button.
- `Save bet` on a card (and the floating pill) opens one confirm sheet:
  `Odds (optional)` is prefilled with the shown odds, `Stake (optional)` is
  blank (stake 1 by default). One tap on `Save single bet` saves. Only type
  odds or stake to track the money.
- Model-estimate calls keep the label `Model estimate only · not a recommended
  pick`; saving is still allowed. Saved singles go to `addSingleBet`
  (`swish-live-bets`, synced to `bet_history:<uid>.json`) and appear in
  My Record -> Bet history. They settle from the real quarter line score or
  final score (`settleLeg`) and show WON / LOST / PENDING.
- The floating Save bet pill targets the selected game's call first
  (`pillTarget` in `Live.tsx`: recommended call, else the safe estimate call).
  With no call it opens the tracked bet form.

## One rating: SOLID / GOOD / RISK

- `app/src/lib/rating.ts` holds the rating; `components/RatingBadge.tsx` shows
  the badge. Badge text is exactly `SOLID`, `GOOD` or `RISK`.
- `ratePick({ chance, odds, lineSource })`: SOLID = posted market line, 70%+
  chance, 1.70+ odds. GOOD = posted market line, 65%+ chance, 1.70+ odds. RISK
  = everything else (lower chance, lower odds, or a model-estimate line with
  `lineSource !== "market"`).
- Live quarter calls show model fair odds (`odds = 100 / chance`), so 65%+
  chance and 1.70+ odds cannot both hold. Live keeps the 1.60+ odds gate:
  `rateLiveOdds` gives SOLID at 1.70+ odds, GOOD at 1.60+ odds, RISK below
  1.60 odds. `rateCall` also returns RISK for model-estimate lines and for the
  value side. `callRating(call, game, lock)` returns the locked rating while a
  recommended call stays recommended after its odds drop.
- Only SOLID and GOOD are recommended picks (alerts, Top Picks, history, Worker
  rec gate unchanged: pregame 65% / 1.70+, live 1.60+ at first recommendation).
  RISK is shown, but never recommended, never alerted, not added to picks or
  history. RISK cards keep Save bet when they are recorded-only or a
  model-estimate safe call.
- Badges are shown on Live call cards, Top Picks (LegCard, Best slips legs, live
  calls block), Today (PickCard), Research Hot Tips, Builder legs (singles,
  parlay legs, leg list), Record history (RecommendationCard, QuarterCallCard),
  My Record saved live singles and parley legs, and live call alert titles.
  The old ESTIMATE badge and the `MODEL ESTIMATE CALLS · NOT RECOMMENDED`
  heading are replaced by the RISK badge. One short line still says the line is
  a model estimate when there is no posted market line.

## Saved-bet monitoring (Live Oracle)

- `lib/oracle.ts` watches pending saved live bets: pending singles and pending
  parley legs (`pendingLiveLegs()`). `oracleAdviceFor(leg, game)` gives Hold,
  Hedge, Switch, Sell or Stay out.
- **Saved-bet advice no longer requires a posted market line.** The old
  `lineSource !== "market"` check is removed. Advice works on any total line,
  also a pace (model) line. Only the removed model spread gets no advice.
  The market-line condition stays only for recommending new live calls
  (`rateCall` / `isRecommendedCall`). Settlement is unchanged (`settleLeg`).
- `startOracleWatch` polls `/api/live` every 2s while a saved bet's game is
  live (4s after two unchanged polls, 30s when no saved bet game is live) and
  recomputes advice on every poll. Live page and My Record reuse the same
  data (`useLiveGames` + `swish-live-update`).
- Advice-change alert: one in-app pop-up and one bell alert per advice change,
  only while the game is live and the quarter or game is not decided. The
  watcher keeps the last call per leg, so the same advice state never alerts
  twice. The alert shows: saved single or parley leg, badge, game, pick, line,
  quarter, odds, stake, chance now, score and clock, advice word (with the
  previous word) and one short reason.
- Tap on the alert (pop-up button `Open saved bet` or bell list item) opens
  My Record and that saved bet's details sheet (`focus` prop on `Record`, then
  `LiveHistory` opens the sheet for that bet or parley leg).
- My Record -> Bet history shows an advice line (advice word, chance now,
  score and clock, reason) on every pending saved single and pending parley
  leg. Every saved bet has a `Details` button with the same complete fields,
  live score and clock, and the current advice.

## Live call lock (stand by the recommendation)

- One lock per game + quarter in `swish-live-recommended` (`quarterLock()` in
  `lib/liveCalls.ts`). The first recommended call freezes game, quarter, pick
  side, line, odds, badge and reason. `rememberRecommendedCalls` never replaces
  a locked quarter and never locks the opposite side. New locks only happen in
  a new quarter or a new game.
- `lockedRecommendation(game, lock)` rebuilds THE recommendation for the live
  quarter from the lock plus the current game: frozen pick/line/odds/badge,
  current chance for the locked side, and `modelFavors` / `modelFavorsChance`
  when the model now favors the other side.
- `displayLiveCalls(game)` returns only the locked call while the quarter is
  locked (opposite side never shown as a call). `recommendedLiveCalls(game)` is
  used by Live pill, Top Picks live block, Gemini note and the live call alert.
  `isRecommendedCall` / `callRating` only accept the locked key for a locked
  quarter; any other side is RISK and never recommended.
- Locked card copy: badge stays frozen, shows current chance, and when the
  model favors the other side (or chance dropped) shows
  `Still recommended · chance now X%`. Inside `Why this call` (Show details)
  only, a small note: `Model now favors Under 55 (59%). This is not a new call.`
- History: `hosting/worker.js` `mergeRecItems` keeps one locked record per
  game + quarter and skips a flipped side or new line in the same quarter.
  Saved-bet advice still updates for the locked bet (Oracle is separate).
- Alerts: the live call watcher loops `recommendedLiveCalls` and alarms once per
  locked key, so a flipped side never creates a new alert. Saved-bet advice
  alerts are unchanged.
- `/prototype.html` has the same behaviour: `LIVE_LOCK` frozen Q3 Over 54.5
  GOOD, "Still recommended · chance now 41%", Show details note and a "Show
  model flip" demo button.

## 2026-12-31 Parity, Theme, PWA & AI Studio Migration Update
- Migrated repository to run on Node.js 22 via `/server.mjs` bridging `/api/*` directly to `hosting/worker.js` while preserving Cloudflare Worker deployment compatibility.
- Updated warm soft orange theme across both live app (`app/src/theme.css`) and prototype (`hosting/public/prototype.html`): `#E06224` (light) / `#F08249` (dark).
- Updated mobile bottom nav to 6 tabs: `Today`, `Picks`, `Builder`, `Research`, `Live`, `More` (My Record & Settings).
- Removed all `xbet` / `1xbetasia.com` links and misleading bookmaker copy across `Live.tsx`, `Header.tsx`, `Picks.tsx`, `Builder.tsx`, `PickSheet.tsx`, `PlayerDetailSheet.tsx`, `CheckerTab.tsx`, `legs.ts`, `App.tsx`, and `prototype.html`.
- Added installable PWA support (`manifest.webmanifest`, `sw.js` that skips `/api/`, generated PNG icons, `PWAInstallButton`, `OfflineIndicator`).
- Added unit test suite `app/tests/rules.test.ts` (`npm test`).
- Rebuilt `hosting/public/prototype.html` to full feature/rule/label parity (superseded previous freeze hash). New size: `46018` bytes; SHA-256: `ed99e06ee0554e4c1c1a18429e3dffd4406babea83f35afc8ad7814c75f8c5f7`. Synced `hosting/prototype-canary.bin` and `scripts/verify-prototype.js`.

## 2027-01-01 Session & Picks board fix
- `Today` takes `boardLoading` from App; showing "Loading today's picks board…" only while a board request is in flight. A loaded board with 0 picks shows the empty-state copy.
- `App.tsx` restore and `loadBoard`: an AuthError (non-network) or board 401/403 clears the session and sets `user`/`board` to null, so the signed-out screens and Sign in button show.
- Deployed via wrangler from the cloud clone; version 89beb62a.

## 2027-01-01 Mobile account block
- Header Settings sheet now holds the account block (email + Sign out, or Sign in) so phone users have a sign-in control. Version d9073fc6.
