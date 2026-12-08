---
template: bug_report
title: 'Ruth’s ‘What a safe demo needs’ card says she can review the data when she has just said she can’t'
labels: bug
---

## What happened

On Wednesday Ruth says: "I cannot review it before the demo now, so it stays unreviewed." The debrief card that follows ("What a safe demo needs") ends with: "Ruth can review it before the demo." The two directly contradict each other.

## Steps to reproduce

1. `?seed=2808541300`. Build the synthetic demo dataset on Monday or Tuesday without talking to Ruth.
2. On Wednesday, book Ruth and choose "What does safe look like?".
3. Compare her line with the debrief card.

## Expected behaviour

The card matches the state. On Wednesday, or whenever review is no longer possible, it should say the data stays unreviewed rather than promising a review.

## Environment

- Browser: Chrome (desktop)
- Device: desktop
- Seed: 2808541300

## Extra context

The fact body is static: `FACT_INFO.legal_safe_path.body` in `src/engine/content.ts:314`. Ruth's own dialogue is already state-aware (`content.ts:741-751`, using `s.day >= 3`). Options: make fact bodies accept state like the dialogue does, or drop the final sentence from the static body. `npm run check:state` might be a good place for a consistency check.
