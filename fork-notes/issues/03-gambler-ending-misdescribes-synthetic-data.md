---
template: bug_report
title: 'Unreviewed synthetic data gets the ‘real data on screen’ ending, and Ruth appears in a room she isn’t in'
labels: bug
---

## What happened

I built the synthetic demo dataset (fake guests, visible sample-data label, test phone) but Ruth never reviewed it. The ending was The Gambler: "You told a great story on data you should not have shown." The demo text says "Then Ruth asks what data is on the screen. The demo is impressive and unsafe."

Two problems:

- What was on screen was labelled synthetic data, not data I shouldn't have shown. The ending treats "unreviewed synthetic" the same as "real guest data".
- The demo setup lists who is in the room: the ops director, the flagship front desk lead, Dana and Marcus. Ruth isn't there, yet the ending has her asking questions.

## Steps to reproduce

1. `?seed=2808541300`.
2. Monday: build the synthetic demo dataset (plus anything else). Don't book Ruth on Monday or Tuesday.
3. Tuesday: build the waitlist fix.
4. Run the demo with any framing.

## Expected behaviour

The ending reflects what actually happened. With synthetic data that wasn't reviewed, the consequence should be about process (Legal wasn't in the loop, the pilot needs sign-off) rather than about showing data you shouldn't have. The real-data ending stays for `!demo_data_safe`. Any person who speaks in the ending should be in the room, or the room list should include them.

## Environment

- Browser: Chrome (desktop)
- Device: desktop
- Seed: 2808541300

## Extra context

- `src/engine/score.ts:17` defines `legalSafe = safeData && legalReview`, and `score.ts:58` assigns The Gambler for any `!legalSafe`.
- The demo text is in `score.ts:92-94`, and the headline in `score.ts:76`.
- The room list is in `src/ui/Demo.tsx:61-62` and `src/ui/DemoArrival.tsx:63`.
- This probably needs a maintainer decision on whether "synthetic but unreviewed" is its own archetype or a softer version of an existing one. Scoring can stay as it is. This issue is about the text matching the state.
