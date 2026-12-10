# Examples of bugs with a misleading first explanation

- **A timing test that measured the wrong event.** A pacing test read a worker call and then relied on wall-clock time.
  On a busy machine neither marked when the pacing guarantee began. Observe the event the rule promises, or use a
  fake clock.
- **A fix that held on one screen only.** A copy button was moved off a long line, but phone browsers still broke the
  line after hyphens. After fixing a layout rule, check the same rule at other widths and on sibling pages.
- **A file mode set by the wrong process.** A private file came out world-readable because its mode came from the
  publishing process's default permission mask. Fix where the mode is produced, not where it is noticed.
- **Paths resolved from the wrong directory.** A build script run from a secondary git worktree wrote its output
  beside the worktrees. Resolve shared locations from the repository's common git directory
  (`git rev-parse --git-common-dir`), not from the current directory.
- **A decision that drifted.** When behaviour someone approved seems to have changed, read and cite the record of the
  decision before changing the area, so the fix does not undo it.

## Verifying claims

A passing run proves only what it ran. Before accepting "it passes now", ask which revision it ran on, which entry
point it exercised, and whether the same command failed before the fix.

## Credit

The verify-before-claiming discipline here is shaped by the verification guidance in obra/superpowers (MIT).
