---
name: speed-up-test-feedback
description: Measures and shortens the time from a code change to trustworthy test feedback - baseline, bottleneck, check selection rules, test rewrites and lane capacity - without losing failure coverage. Use when asked to make test suites faster, reduce test cost or queue time, change which checks run for which change, or compare feedback time before and after.
---

# Speed up test feedback

The goal is trustworthy feedback sooner, not fewer tests. Measure first, change one thing, and compare under the same
conditions.

## 1. Baseline

Record the commands, the number of checks, elapsed time by section, and the revision. Split the time into waiting
(queue, setup), compiling and running the checks. Most suites hide their cost in one of those three.

## 2. Find the bottleneck

Removing redundant runner turns (setup repeated per check, a build repeated per lane) can save more than removing
fast tests. Check the runner's capacity before parallelising: more parallel jobs on a saturated machine make every
job slower.

## 3. Selecting checks by change

When a rule maps changed files to the checks worth running:

- Log what the rule would have skipped while the full suite still runs, for a stretch of real changes.
- Replay past failures against it. Each one should have been selected; a miss is a bug in the rule.
- Fail on an empty selection instead of passing, and keep a full check for the exact candidate before it lands.

## 4. Rewriting tests

Keep each distinct supported workflow and each regression case. Give each test one clear home. Remove a duplicated
case only after confirming that its callers and outcomes are covered elsewhere.

## 5. Compare

Run before and after under the same conditions: same machine, same revision range, same cache state. Report the
checks saved, the failure coverage that remains, elapsed time, and any extra disk or memory pressure.

## 6. Capacity with a fixed budget

With a fixed number of CPUs, compare two numbers: time to each result, and time until a batch finishes. One wide
lane gives the first results sooner; several narrow lanes can finish a burst sooner. Replay your team's real arrival
pattern with measured cold and warm service times instead of guessing. See
[references/replaying-arrivals.md](references/replaying-arrivals.md).

## 7. Feedback as people experience it

Measure from submission to result, using the runners' own receipts. For delivery time, record which checks held up
a dependent step and count overlapping waits once. Changes landed per day give context for the numbers.

Keep the project's required gates running through the whole experiment. Running the checks themselves:
[run-tests](../run-tests/SKILL.md). Measuring a method: [measure-ui-latency](../measure-ui-latency/SKILL.md) uses the
same A/A discipline.
