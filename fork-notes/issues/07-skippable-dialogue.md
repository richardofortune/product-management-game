---
template: feature_request
title: 'Let players skip streaming dialogue'
labels: enhancement
---

## Problem

Every line streams in character by character, followed by an answer screen and a debrief card, for one exchange per conversation. On a replay (the seeded-replay feature encourages replays), most of the 15-20 minute run is spent waiting for text.

## Proposed change

The first press of Space, Enter or a tap while text is streaming completes the line immediately. The next press continues as it does now. Reduced-motion users already get this behaviour or should; streaming could also be off by default when `prefers-reduced-motion` is set.

## Alternatives considered

A settings toggle for text speed. That's more flexible, but it's more UI for a small game.

## Additional context

I haven't checked how the streaming is implemented. It's likely in `src/ui/`. The smoke test (`npm run smoke`) covers the conversation flow and should still pass.
