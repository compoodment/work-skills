---
name: run-tests
description: Selects and runs a project's existing checks for a change, reads the output efficiently, reports what a pass actually proves, and handles failed and flaky runs without losing the first failure. Use when asked to check behaviour, run a suite, verify a fix, reproduce a flaky test, or report test results.
---

# Run tests

A test result is evidence about one revision and one set of inputs. Run the right checks, read them whole, and report
only what they prove.

## Choose

- Read the project's required checks and exact commands in its README first. Run the checks for the changed behaviour
  before the whole suite, and include the real entry point with its required smoke check.
- When adding a regression check, show that it catches the symptom on the code from before the fix, or with the defect
  reproduced in the fixture. Keep that red-then-green result.
- For a changed boundary with the operating system, verify an outcome from outside the app: window stacking order,
  the file actually written by a file-chooser flow.
- Give parallel tests separate data and display state. If shared hardware or storage would make timings misleading,
  wait or queue instead.
- Heavy runs (full suites, builds, GUI checks) go to the machine and lock the project designates, not the one you are
  working on.

## Run and read

Run the command that proves the result on the exact revision before reporting a pass. Read the complete output and the
exit status. Report the revision, the paths affected, the command, the number of checks and any ignored case that
matters. For a binary or package, add its hash.

Tool output costs again on every later call. Read a diff as `--stat` and the affected paths first. For a failing run,
keep the exit status, the first error and the log path, then read the lines around the error: a bare `tail` can miss
the cause. See [references/reading-output.md](references/reading-output.md).

## Failures and flakes

- Keep the first failed log. Before retrying, record what failed and why, or say the cause is unknown.
- Reproduce the original conditions: load, order, timing. Where timing races matter, wait on an observable event or use
  a fake clock instead of sleeping.
- An unexplained failure stays open after a passing retry. Say so in the report.
- Extend a meaningful existing check when it already covers the path. Add a new case when the old ones could still pass
  with the regression present.

## Related

Making the suite faster or changing which checks run for which change:
[speed-up-test-feedback](../speed-up-test-feedback/SKILL.md). The final gate before landing:
[merge-changes](../merge-changes/SKILL.md). Finding the cause of a failure: [fix-bugs](../fix-bugs/SKILL.md).
