# Shell and Git recipes

- In a script that changes things, start with `set -euo pipefail` and stop when a claim fails. When you log through a
  pipe, keep the gate's own exit status (for example `${PIPESTATUS[0]}`), not the logger's.
- Address the working copy explicitly: `git -C <worktree> ...` or `cd <worktree> && ...`, on every mutating command.
  Inspect `git log --oneline main..HEAD` and the intended diff before pushing. Search for conflict markers after a
  three-way patch.
- Validate a computed path before a destructive command, a recursive copy or a sync. Check that it lies inside the
  expected directory. A variable that is set but empty passes `set -u`, and `rm -rf "$dir/"` then points at the root.
- Let running scripts finish before you edit them in place. An atomic replacement can publish a new version without
  changing the bytes a running job is reading.
- Pass the tested commit explicitly: `git merge-base --is-ancestor <sha> main`. From the main checkout, `HEAD` is
  main itself.
- After a rebase, confirm what changed with `git range-diff` or a diff against the previous candidate before
  trusting an earlier green run.
- Prefer `git worktree remove <path>` to deleting a folder by hand, so the repository's bookkeeping stays right.
