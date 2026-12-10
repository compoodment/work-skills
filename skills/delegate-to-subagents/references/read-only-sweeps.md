# Read-only sweeps and audits

Use when the helper's job is to look for forgotten work, stale docs, inconsistencies or bugs and report, not to change
anything.

## The brief

- A model one step below your own is usually enough.
- Everything it needs is in the brief: the goal, the sources with their paths and read-only commands, what is already
  known or ruled out, and the output sections you want.
- Other revisions are read with `git show REV:path` or `git diff`, never `git checkout`. A reviewer that leaves a
  shared working copy on a detached head can stop someone else's merge.
- Strictly read-only: no posts, no edits, one draft report file in a scratch folder.
- Ask for evidence on every claim (file and line, or a message link), for quotes copied exactly, and for what was read
  in full versus sampled.
- Ask for a lean result: a few strong proposals beat many weak ones. Add a section "what should not change".
- A forgotten-work audit also covers ideas that were proposed and dropped. End it with what the owner explicitly
  refused so it is not revived.

## Check before reporting

- Verify every high-impact finding yourself against the files. Fix or drop what does not hold, and add causes you find.
- Reproduce a bug before listing it. Keep the probe where the next audit can rerun it.
- Give every gap in an inventory ("lacks", "missing") a status the day the report is written:
  **approved** (becomes a task), **open** (someone checks the facts and earlier decisions first), or **declined**
  (with the owner's reason). A gap with no status sits unasked. Turning every gap into work is the opposite mistake.

## Report

Save the checked report in a dated file and say it was a delegated sweep that you verified. Share a short summary: the
top findings, the link, and only the questions the owner must answer.
