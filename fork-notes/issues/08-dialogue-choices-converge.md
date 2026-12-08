---
template: feature_request
title: 'Discussion: most dialogue options lead to the same fact'
labels: enhancement
status: hold. This is a design preference. Raise it after 01-06 land, and frame it as a question for the maintainer.
---

## Problem

Each conversation offers three options, but in most conversations every option gives the same fact. In `iris-1`, all three set `portfolio_insight`. In `marcus-2`, all three set `buyer_real_need`. In `nadia-2`, all three set `host_story`. The only real difference is the obvious trap options (`metric_theater`, `legal_ignored`). Players quickly learn that what they ask doesn't matter, only whom they book, which undercuts the "ask the right question" theme.

## Proposed change

Open question for the maintainer. One direction: let the better question unlock a small extra (for example, Iris's "What should the demo prove?" adds a framing bonus or a line in the demo), so good questions are rewarded without adding new branches to the main path.

## Alternatives considered

Reduce to two options per conversation, so the choice is clearly "good question vs trap".

## Additional context

The effects are in `src/engine/content.ts` (the `iris-1` options around lines 650-685, and `marcus-2` around 385-415). The scoring in `src/engine/score.ts` reads facts and flags only.
