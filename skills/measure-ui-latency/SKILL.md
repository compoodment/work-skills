---
name: measure-ui-latency
description: Measures how fast an interactive app responds - input to visible response, time to first useful and settled result, frame intervals and peak memory - and judges whether a change is a real improvement. Use when asked to make a preview or editor faster, choose a quality tier for slow devices, compare devices, or prove or disprove a performance claim.
---

# Measure UI latency

Keep interaction responsive and memory bounded on the weakest device you support. Use faster hardware to afford richer
previews. Never trade correctness for speed: exported results must stay the same at equal settings.

## What to measure

- **Input to visible response**: time the gesture from the input event to the pixels that show it. For a drag, record
  frame intervals, the longest still interval, and when the matching pixels appear.
- **Time to first useful result** and **time to settled quality** after release, as two separate numbers.
- **Peak memory** and what stays after all jobs end.
- For a save: when the new file replaces the old one, when the "saved" status shows, and when assistive technology
  reports it. These can arrive at different times.

Starting thresholds, to calibrate on your own repeated runs rather than treat as standards: 33 ms p95 frame interval,
66 ms p95 from input to its frame, no still interval over 100 ms, visible feedback to an action within 100 ms.

## Method

1. Replay the **same workflow and the same data** on every target in scope.
2. Use **realistic sizes**: documents your users really open, not test-sized pages. Cover every heavy operation, not
   one. Small inputs are for unit tests of behaviour.
3. Include a crowded or large document, and an edit made while work is still in flight.
4. Run short gestures and sustained repeated ones on the same data. Run with and without tracing to learn its cost.
5. Label where each number came from (virtual display or real screen, fresh profile or warm cache). They can differ
   several-fold (one first-drag measurement was about 300 ms on a virtual display and about 50 ms on a real one). Do
   not call a run "cold" unless you flushed the caches.

## Judging a run

See [references/judging-runs.md](references/judging-runs.md). In short: start with an A/A run of the baseline to learn
its noise, count a change only when it is repeatable, visible to a person and outside that variance, and report a
one-off tail with its system-pressure reading instead of dropping it.

## Clean up

Realistic-size runs write gigabytes. Delete exports, partial files and GPU caches the same day, once the report has
the numbers. Run heavy ones on a machine that does not need the screen you are working on.

Driving the app through real controls while you measure: [replay-user-flows](../replay-user-flows/SKILL.md).
