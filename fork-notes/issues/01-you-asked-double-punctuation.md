---
template: bug_report
title: 'Debrief quote adds a full stop after a question mark (“…?.”)'
labels: bug
---

## What happened

After every conversation the debrief shows the chosen option with a full stop appended, so questions render as `You asked: “Is this a training problem?.”`

## Steps to reproduce

1. Start any week (seen with `?seed=2808541300`).
2. Book a conversation and choose any option that ends in `?`.
3. Read the "After <name>" debrief.

## Expected behaviour

The quote keeps the option's own terminal punctuation: `You asked: “Is this a training problem?”`. Options with no terminal punctuation can still get a full stop.

## Environment

- Browser: Chrome (desktop)
- Device: desktop
- Seed: 2808541300

## Extra context

Source: `src/engine/game.ts:381` builds the string as `` `You asked: “${optionLabel}.”` ``. A small helper that only appends `.` when the label doesn't already end in `.`, `?` or `!` would fix it. A unit test on the debrief text would stop it coming back.
