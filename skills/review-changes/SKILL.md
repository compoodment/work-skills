---
name: review-changes
description: Reviews a planned or implemented change for correctness and behaviour regressions - reads the exact diff read-only, checks the real callers and entry points, matches the proof to the revision, and closes with a fixed three-line verdict. Use when asked to review a branch, diff or plan, before merging, or when a change crosses an ownership, save or gesture boundary.
---

# Review changes

A review is evidence about one revision, not an opinion about a feature. It ends with a statement that names the
revision, what was checked and what is still unproven.

## Risky boundaries: review the brief first

When a change crosses a boundary between modules, changes who owns an input or gesture, or touches saved data, review
a short brief before the code: the user path, the rule that must hold, and the failure that has to turn the test red.
A small self-contained fix can instead start from its failing test. Name concrete cases for the boundary
("two windows reading one setting", "a project replaced mid-dialog"), not a checklist to fill in.

## Before review

The author rebases once onto the current base and posts the focused check's result for that revision. A full compile of
the affected module catches interface changes that a clean text merge hides. If the base moves during review, rerun
only if the rebase changes a dependency or the behaviour under review.

## Read it

Read the exact branch or diff with read-only commands (`git diff`, `git show`). Never check it out in a working copy
other people use.

1. Identify the behaviour and the decisions that have to survive. Check the real callers, not only the changed file.
2. Find which entry point or failure sequence the author exercised. When a helper test could pass while the real
   caller misses the rule, run a realistic case yourself.
3. Match the proof to the revision or artifact under review. A clean merge does not prove the interfaces still fit.
4. Search for references to anything removed, moved or renamed: docs, scripts, launchers, configuration. See
   [references/removals-and-renames.md](references/removals-and-renames.md).
5. State what could still break and what proved it, or name the concrete case nobody tested.

## Report

Give findings with file and line and the workflow they affect. Separate the observed failure from its inferred cause,
and a source review from a run or a deployment check. Finish the review or return it explicitly to its owner. A review
that says nothing was found is fine when it shows what was looked at.

Close with exactly these three lines, so a missing part is visible:

```
Reviewed <exact commit>: <verdict>
Checked: <what was read or run, with evidence>
Risk left: <remaining case or uncertainty>
```

## Related

Bugs: [fix-bugs](../fix-bugs/SKILL.md). Running checks: [run-tests](../run-tests/SKILL.md). The final merge and what
reached the main branch: [merge-changes](../merge-changes/SKILL.md). Who reviews and who drives:
[coordinate-with-teammates](../coordinate-with-teammates/SKILL.md).
