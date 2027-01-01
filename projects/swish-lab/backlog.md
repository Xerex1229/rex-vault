# SWISH LAB backlog - working notes

## A. Prototype parity

Prototype features seen in `hosting/public/prototype.html`:
- Nav: Today, Top Picks, Build, Live, More
- More sub-pages: My Record, Research, Community, Alerts, Settings
- Research tabs: Player Checker, Hot Tips, Standings, Fantasy, Favorites
- Game page tabs: Summary, Box score, Stats, Plays, Shot chart, Props, Standings, H2H
- Today: Top 5 day tally, per-game card with odds/chance/rank/result, Top picks right now, Team rankings panel (Race to 10 + team rankings)
- Top Picks: Top 1-5 hit rate strip, filter chips, pick card with rank/market/pick/odds/chance/result, open pick sheet with game plan/projection/why/risk/last 10/next game/game result, add as single / add to parlay
- Build a slip: choose legs, slip builder styles (Single bet / Balanced / Bigger payout), auto build, save slip, saved slips
- Live: live score + quarter, win chances, Best live pick, Other live calls, Oracle quarter call, Your bets today, win probability chart, Live pick, Other live data, Quick Add Single/Parley
- My Record: wins/losses/push/pending/hit rate, Top 5 tally, daily summary, detail sheet
- Player Checker: search, player card with status/line/odds/chance/lean/last 10/opponents/next game projection/season/fantasy
- Hot Tips: system picks list with results
- Standings: East/West + H2H
- Fantasy: player fantasy points table
- Favorites: favorite teams list
- Alerts: alert feed + per-alert toggles + test alert
- Settings: theme, data sources, language, account
- Community: community tips list
- Search: global search across players, teams, games
- Game page: pick for this game, all props for the game, flow, leaders, box score, team stats, play-by-play, shot chart, standings, H2H

Live app coverage (from read files):
- Today: games, filters, live now, Top picks right now (3 picks), KpiStrip, TeamRanksPanel in a "Show details: Race to 10 and team rankings" block. Missing: day Top 5 tally line in Today header.
- Top Picks: Top 5, Other Top Picks, All picks, Best slips, Top 1-5 hit rate. Has LegCard/PickCard/PlayerSheet. Missing: explicit open-pick "game plan" style sheet mirroring prototype pick sheet (PlayerSheet exists); prototype "Top 1 to Top 5 hit rate" strip exists.
- Builder: Quick build, leg count, min odds, handicap, singles, parlay, auto build, styles, save, copy. Present.
- Research: tabs present (Checker, Hot Tips, Standings, Fantasy, Favorites, Community, Alerts, Settings). Need to confirm each tab content matches prototype and add missing pieces.
- Live: live score, win chance, LiveRecommendations (Best live pick + Other live calls), Oracle calls, Your bets today, Live parley slip, win chart, Live player stats, quarter totals, final rows. Missing: explicit "Best live pick" value vs safe split, "Other live data" links (box/leaders/flow/plays/shot/injury/starters), in-game quarter call card as first-class, live parlay suggestions, xbet open button, live parlay group in record.
- My Record: system picks, Top 5 tally, daily summary, history list, saved slips, Live history (singles/parleys). Missing: separate win rates for quarter calls/props/team picks in their own blocks, totals/slips own group, per-rank Top 1-5 record, "what we fixed" notes.

## Notes
- Do not touch hosting/public/prototype.html.
- Prototype is reference only.
