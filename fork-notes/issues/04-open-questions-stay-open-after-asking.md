---
template: feature_request
title: 'Explain why an open question stays open after you ask it word for word'
labels: enhancement
---

## Problem

Some first-conversation options are the calendar's open question, word for word, but asking them doesn't resolve it:

- Iris's card shows "Open: Is the flagship problem representative of the group?" I chose "Is the flagship representative?" and she answered clearly ("No. The flagship is the loudest location…"). On Tuesday the question was still listed as unknown.
- Marcus's card shows "Open: Does the buyer need live AI, or will a roadmap do?" I chose "Is the AI live, or is a roadmap enough?" and the question stayed open.

The design intent looks deliberate and good: Marcus is giving his own read, and the truth only comes out in his follow-up (`marcus-2`: "I never got the ops director to say live"). But nothing tells the player that, so it reads as a bug and the best reveal in the game is easy to miss.

## Proposed change

When a first conversation touches the open question without resolving it, the debrief says so in one line and points to the follow-up. For example, for Marcus: "That's Marcus's read, not the buyer's. A follow-up might get the real answer." For Iris: "Iris has the shape of it, not the numbers. Ask her again for the forty-location figures."

## Alternatives considered

- Rewrite the first-conversation option labels so they no longer match the open question. That's simpler, but it loses the deliberate "you asked, and still don't know" beat.
- Resolve the question on the first ask. That removes the reason to do follow-ups.

## Additional context

The open questions come from `ACTORS[actor].openQuestion` and `openFact` in `src/engine/content.ts` (around lines 150-230). The open fact is set only by the follow-up (`portfolio_data` from `iris-2`, `buyer_real_need` from `marcus-2`). The matching first-conversation labels are at `content.ts:357` (Marcus) and `content.ts:652` (Iris).
