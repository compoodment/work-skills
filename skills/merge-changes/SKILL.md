---
name: merge-changes
description: Prepares reviewed commits, rebases onto the current base, runs the exact integration gate and verifies what reached the main branch and what is actually running. Use when asked to commit a finished branch, squash, run the gate, merge or land a batch of changes, or to say whether something is live.
---

# Merge changes

Landing a change is two claims: the right commits reached the main branch, and the thing people use is running them.
Check each, and report each.

## Prepare

- Read the repository's integration instructions first. Work from your own working copy, never someone else's.
- Check that the tree is clean, the commit titles say what changed, and the full diff against the merge base is what
  you intend. Resolve conflict markers, and read the callers of anything the conflict touched.
- Squash or order commits onto the actual merge base. Shell and Git recipes that avoid common mistakes:
  [references/shell-and-git.md](references/shell-and-git.md).

## A batch

Start from one current base. Before combining inputs, record each one's revision and which other inputs it depends
on (a test that exercises a layout change belongs with that change). When one input changes a shared interface or a
caller, run a focused check or compile for that path before the combined gate. Keep commits identifiable so a failure
can be isolated. If a repeatable failure sits in one input and the rest can land, drop that input and what depends on
it, rebuild from the base and gate the new exact candidate.

## The gate

Run the gate on the exact candidate and read its complete output and exit status. A green retry with an unexplained
first failure does not clear it: keep the first failed log and explain it ([run-tests](../run-tests/SKILL.md)).

## Verify what reached main

- The tested commit is an ancestor of the main branch: `git merge-base --is-ancestor <sha> main` with the explicit
  commit. Running it with `HEAD` from the main checkout compares main with itself.
- The checkout that launchers, builds or deployments read has that commit.
- A long-running process keeps its old code until it restarts. Before saying something is live, ask the running
  process or the served artifact for its version.

Report the merged commit you checked and the running version as two separate facts, with the scope, the test results
and any first failure. Use [ship-release](../ship-release/SKILL.md) for a public release.

## Clean up

Remove your finished working copy when the tested revision is reachable from main, the tree is clean, no running
process or open handoff needs it, and the evidence is somewhere durable. Record the path and revision with the
evidence, use `git worktree remove <path>` from outside that checkout, and keep a branch or tag for any revision
people still cite. If work remains there, keep it attached to an active task. A clean checkout whose revision never
reached main is retired in the same message that reports its result, or the message says why it stays.
