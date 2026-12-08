---
template: feature_request
title: 'Make the legal-review requirement findable: careful scripted players never clear the data'
labels: enhancement
---

## Problem

A "legally safe" demo needs the synthetic dataset and Ruth's review. Ruth reviews only if the player has already talked to her (the `legal_safe_path` fact) before Wednesday (`syncLegalReview`, `src/engine/game.ts:349-358`). None of that is stated as a requirement during play:

- The Tuesday briefing, when the data is built but not reviewed, says "Ruth still needs to review it tonight" (`game.ts:432-433`). That reads as though she'll do it herself. It doesn't say you need to book her. I also didn't notice this briefing during my run; it may be too transient. Worth checking that it renders.
- Ruth's Wednesday conversation can never clear the data, so a slot spent on her that day is wasted without warning.

The balance report shows the effect. On upstream `ea16914`, `npm run sim` gives:

| Policy    | Avg score | Legal review | Ending           |
| --------- | --------- | ------------ | ---------------- |
| pm        | 86.0      | 0%           | The Gambler 100% |
| careful   | 80.0      | 0%           | The Gambler 100% |
| visionary | 64.0      | 0%           | The Gambler 100% |
| pleaser   | 74.0      | 0%           | The Gambler 100% |

The README notes that only the random policy reaches the top outcome. This looks like the main reason.

## Proposed change

Keep the rule (seeing Legal early is the lesson), but make it findable:

1. Rephrase the Tuesday briefing and interruption to name the action: "Ruth needs to see you today if she's going to review it before Wednesday."
2. On Wednesday, mark Ruth's calendar card: "Too late to review the data."
3. Add or adjust a sim policy that follows the in-game hints. It should reach a legally safe ending, and the sim report should show it.

## Alternatives considered

- Let Ruth review passively once the data is built. That's simpler, but it removes the "loop Legal in early" lesson.
- Have Dana raise it in a Tuesday check-in. That's more in-world, but needs new content.

## Additional context

The briefing and interruption text is at `game.ts:424-441`, and the sim policies are in `scripts/sim.ts`. It's worth confirming with the maintainer whether the 0% legal review for scripted policies is intended.
