# CLAUDE.md

This is Richard's fork of `bradleyscott/product-management-game` ("Table Stakes"). The goal is to improve the upstream game, not to diverge from it.

## Read first

- `AGENTS.md` is the upstream agent contract. Follow it. Nothing here overrides it.
- `docs/contribution-workflow.md` explains how upstream takes changes.
- `fork-notes/` holds our playtest notes and issue drafts. It is fork-only and must never be part of an upstream PR.

## How we contribute upstream

Upstream is issue-first. A maintainer approves each implementation brief, and their own agent opens the PR. Outside PRs are not the way in. Our loop is:

1. Reproduce the problem on this fork, ideally with a fixed seed (`?seed=2808541300` was the first playtest).
2. Prove it in code: file and line references, a failing test, or `npm run sim` output.
3. Write or refine an issue draft in `fork-notes/issues/` using the upstream bug or feature template headings.
4. Richard files it upstream himself and answers the clarification agent there.
5. Optionally prototype the fix on a `fix/<slug>` branch here, so the issue can link to a working diff as evidence. Prototypes stay on the fork.

Do not file issues, comment or push upstream on Richard's behalf. Draft, then hand over.

## Working rules

- Node 22 (`.nvmrc`). Run `npm ci` once.
- Branch from `main`: `fix/<slug>` for prototypes, `richard/<slug>` for notes.
- Before committing code, run `npm run check`. If you touched the browser flow, also run the smoke test in `AGENTS.md`.
- Engine changes go in `src/engine/` (pure, deterministic, no DOM). Dialogue and facts live in `src/engine/content.ts`; scoring and endings live in `src/engine/score.ts`.
- `npm run sim` is the balance report. Quote its before and after numbers in any balance-related issue.
- Writing style for drafts: NZ/UK spelling, plain punctuation, no em dashes, short and specific.

## Useful commands

```bash
npm run dev          # http://localhost:5173, add ?seed=NNN to replay a week
npm test             # engine unit tests
npm run check:state  # dialogue and state consistency checks
npm run sim          # deterministic balance report
npm run check        # full local gate (mirrors CI)
```
