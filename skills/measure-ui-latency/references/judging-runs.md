# Judging a replay or a benchmark

## Correctness before speed

- Compare exact digests of the committed edit and of the reopened file, plus exported pixels, dimensions, colour and
  alpha.
- Check that each receipt identifies its output and belongs to the document that started it.
- A reproduced correctness failure (a lost edit, an out-of-memory exit on supported input) can block a change on a
  single run.
- A pair whose saved geometry differs is "degraded input", reported with its point counts, even when it is faster.

## Timing

- Start every session with an **A/A run**: the baseline build against itself, with the measuring tool's own query time
  included. The spread is your noise floor.
- A change counts when it is repeatable, visible to a person, and outside that variance.
- Prove the harness can see a regression: inject a known delay and check that it shows up.
- Stress the machine (for example a CPU quota) once, to see how the numbers move under pressure.
- Report the first run, the warm median and the raw samples. Report a one-off tail with the pressure reading beside it.
- Time the observer: accessibility-tree queries and screenshot calls can dominate. Find the target node once, then
  poll its property directly, and time those calls separately so a slow query is not counted as app work.
- A gesture sampler that takes no frame until the input call returns has no onset for a drag, only an end. Do not
  quote it as press-to-first-frame.

## Memory

- Judge what stays after all jobs end against the documented cache budgets, and flag growth across comparable
  repeated loops.
- Report peaks, but do not fail on them until you have calibrated them.

## Reporting

One dated report: build and data identity (hashes), device and display, the three or four numbers above for each run,
the raw samples, failures and skipped runs. Thresholds wait for your own calibration; until then a flag is a review
finding, not a gate.
