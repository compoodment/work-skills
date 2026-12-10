# Why each rule exists

Read when a rule in SKILL.md seems too strict. Each comes from a brief that missed it.

- **Own working copy per editing helper.** A branch forked from an old base nearly deleted a guard that had been added
  since. Rebase and a diff against the base before reporting catches it.
- **Never check out in a shared copy.** A read-only reviewer left the shared checkout on a detached head, and the
  next merge failed.
- **Stop only your own processes, by ID.** A pattern-matched kill (`pkill -f "test-runner ..."`) ended two other
  helpers' runs.
- **One focused run per slice.** On a shared runner one focused run spent minutes queued and compiling for seconds of
  testing. Many small runs multiplied that wait.
- **Split by evidence.** Two features shared one gesture module and one harness, so one helper took both. Rulers and
  text handles did not share them, so they went separately.
- **Name which check covered which real path.** A test's headline and a commit id missed a gap in an idle-restore path.
  The bug hid behind a helper test where the real path could not run.
- **Report in about ten lines.** The owner rereads the report on every later step, so each extra line is paid for again.
- **Boundary cases named concretely.** "Test edge cases" produced nothing. "A project replaced mid-drag" produced a bug.
- **No GUI runs on the machine you are working on** unless it needs that screen. One run froze a laptop mid-session.
