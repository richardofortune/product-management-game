---
template: bug_report
title: 'Forty-location slide: Iris says she can pull the numbers, the board doubts it, and the demo setup forgets the slide'
labels: bug
---

## What happened

- In her first conversation Iris says: "I can pull the numbers."
- The board then asks: "Can Iris get the numbers for all forty locations?" Committing the slide warns that "The slide may stay a flagship story."
- The slide ships as a flagship-only story. The end-of-day summary explains this, but it's the first sign that following Iris's own offer wasn't enough.
- On demo day, the setup lists the waitlist fix and the synthetic dataset as what you have, but leaves out the forty-location slide, even though it shows under Demo assets.

## Steps to reproduce

1. `?seed=2808541300`. Monday: book Iris (any option), then commit the forty-location slide.
2. Read the commit confirmation and the end-of-day summary.
3. Reach the Wednesday demo and read "What story do you open with?".

## Expected behaviour

- Iris's first line shouldn't promise something the board then doubts. Either she hedges ("I can pull the flagship. The group numbers need a proper ask."), or the board question is phrased so it matches what she said.
- The demo setup mentions every built asset, including the slide (and says it's flagship-only if it is).

## Environment

- Browser: Chrome (desktop)
- Device: desktop
- Seed: 2808541300

## Extra context

- Iris's line is at `src/engine/content.ts:649`, and the board question at `content.ts:1248`.
- The demo setup text is built in `src/ui/Demo.tsx:61-70` from `getCurrentWork(state)` and the data flag only. `portfolio_case` isn't referenced there.
