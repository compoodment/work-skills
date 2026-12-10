# Replaying arrivals to compare lane layouts

Question: with a fixed CPU budget, is it better to run one wide lane or several narrow ones?

## Inputs

- A real trace of when check requests arrived over a few days, with each request's set of checks.
- Measured service times per check, **cold** (first run on a fresh checkout or empty cache) and **warm** (repeat).
- The candidate layouts: for example, one lane with 12 jobs, or two lanes with 6 jobs each.

## Method

1. Replay the trace through a simple queue model for each layout, using the measured times for how long a request
   takes in that layout.
2. Record for each layout: median and 95th percentile wait, median time to result, and the time until the whole burst
   is done.
3. Check the model against one real burst before trusting its predictions.

## What to expect

In one such comparison, a single wide lane gave the best warm median (1 min 23 s) because each request got every CPU,
but two narrow lanes (2 min 7 s median) finished a burst of arrivals sooner, because requests no longer waited behind
each other. Your numbers will differ; the point is that the two metrics can point different ways.

## Decide with both numbers

If people mostly wait on the first result of one change, favour the wide lane. If they submit in bursts and wait for
all of them, favour more lanes. Say which you chose and why, and keep the trace so the choice can be re-checked when
the workload changes.
