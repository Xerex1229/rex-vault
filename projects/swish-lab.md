# SWISH LAB

NBA picks and live analysis app.

- Repo: https://github.com/Xerex1229/swish-lab (private)
- Live: https://app.swish-lab.workers.dev
- Hosting: Cloudflare Workers (worker `app`, assets in `hosting/public`, cron every 3 minutes)
- Backend: Supabase project jtqogckbczghwlopiacp
- Front end: React app in `app/`, built with `npm run build` (tsc + vite). AI Studio is linked to the repo; its front end is the one Rex likes.
- Data: ESPN (scores, lines, injuries), DraftKings via ESPN lines, xbet props, Supabase storage.
- 2027-01-01: deployed version 89beb62a (Today page empty-state fix) and d9073fc6 (mobile account block in Settings).

## Open points
- Push and deploy only with Rex's say.
- Call lock is not finished.

## Notes moved here from the repo (2027-01-01)
- [[projects/swish-lab/AGENTS|AGENTS]] - features, rules and architecture notes
- [[projects/swish-lab/bugs|Bugs]] - every fixed bug with cause and verification
- [[projects/swish-lab/backlog|Backlog]]
- [[projects/swish-lab/designs|Designs]] - EGM design workflow

The SWISH LAB repo no longer keeps markdown notes. All notes live in this vault.
