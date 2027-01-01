# Skills map

All account skills John has enabled, grouped by job. Every coding chat for a system project starts with **system-workflow**, which chains these in order.

## Master
- **system-workflow** - the step-by-step pipeline: read vault, plan, design, build, test, review, tidy, wrap up. Start here.
- **agent-swarm** - one manager agent, maximum subagents (up to 30) working in parallel, manager checks and merges.

## Memory and planning
- **vault-notes** - read this vault first, record requests, rules, fixes; one AGENTS.md per repo.
- **egm-design-review** - spec first, review before coding.
- **writing-plans** - short plan with steps, files and checks.

## Design and UI
- **frontend-design** - distinctive visual direction, copy that does not look templated.
- **tailwind-design-system** - design tokens and components (SWISH LAB theme: #E06224 light, #F08249 dark).
- **web-design-guidelines** - accessibility, focus, forms, touch, dark mode, copy review.
- **improve-animations** - motion rules: timing, easing, springs, reduced motion, performance.

## Code quality
- **poteto-mode** - clean, concise, verified coding style.
- **code-review** - two-axis review of the diff: repo standards and spec.
- **tdd** - test first, then code.
- **systematic-debugging** - find the root cause before fixing.
- **verification-before-completion** - never claim done without seeing the check output.
- **repo-hygiene** - organize files and folders, rename vague code, remove dead and duplicate code, update AGENTS.md. Never changes behavior.

## Front end and platform
- **vercel-react-best-practices** - React performance rules.
- **workers-best-practices** - Cloudflare Workers rules (SWISH LAB runs on Workers).
- **webapp-testing** - Playwright checks, screenshots and browser logs.

## Database
- **supabase** - Supabase products, CLI, auth, RLS and debugging.
- **supabase-postgres-best-practices** - Postgres schema, indexes, migrations, security.

## Removed
- brainstorming, firebase-security-rules-auditor, planning-with-files, poteto-help, excalidraw-diagram-generator - dropped as duplicates or not needed.

## Order of use (short)
1. vault-notes
2. agent-swarm + writing-plans (or egm-design-review for big features)
3. frontend-design, tailwind-design-system, web-design-guidelines, improve-animations (UI work)
4. poteto-mode, vercel-react-best-practices, workers-best-practices, supabase (build)
5. webapp-testing, verification-before-completion (test)
6. code-review, web-design-guidelines, improve-animations review (review)
7. repo-hygiene (only when asked or after a big feature)
8. vault-notes (record result), screenshot, ask John approve or change
