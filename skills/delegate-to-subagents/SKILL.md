---
name: delegate-to-subagents
description: Hands a self-contained piece of work to a subagent or helper agent, then checks what comes back before relying on it. Use when splitting work across agents, starting a helper on a fix, review, research sweep or test run, writing a brief for another agent, or when a helper's report arrives and needs verifying.
---

# Delegate to subagents

A helper starts with an empty head. It knows only the brief, and you see only its summary. Both handoffs lose detail,
so the brief carries the task and the check carries the trust.

## Decide whether to delegate

- Delegate bounded work whose result you can check: read-only sweeps, independent fixes, research, test or
  screenshot runs. Keep decisions, and anything outward-facing (push, publish, post a message), for yourself unless
  the helper was explicitly assigned it.
- A repeatable count is a script, not a helper.
- Split by evidence, not by size. Work that reads the same code and is proven by one verification run goes to one
  helper. Separate decisions and unrelated code go to separate helpers.
- Use a cheaper model for a bounded read-only sweep and a stronger one for a hard bug or a review before a merge.
- Check shared limits first (memory, one-at-a-time test runners, rate limits, spend). The number of helpers is rarely
  the real limit.

## Write the brief

Write it like a handoff to a colleague who has not seen the conversation.

1. **Goal**, in the requester's own words, plus what is already decided or ruled out so the helper does not reopen it.
2. **Where it works.** An editing helper gets its own working copy and branch, made from the exact base commit, and
   the files it owns. Two helpers never edit the same files. A read-only reviewer reads a named revision with
   `git show` or `git diff` and never checks one out in a shared working copy. Name start points by symbol and
   revision, not by line number.
3. **Limits.** No pushing, posting or merging unless assigned. It stops only processes it started, by process ID,
   never by a name pattern.
4. **Proof.** For a bug fix: the failure reproduced through the real entry point, then passing, by the smallest check
   that proves it. One focused run at the end of its slice, not one per edit.
5. **Boundary cases for this change**, named concretely: a project replaced mid-dialog, a release and a new press in
   the same frame, two windows reading one setting. Not a checklist to fill in.
6. **Report shape.** About ten lines (revisions, pass lines, what is left), and a longer file with the cause, the fix
   with file and line, the red-then-green output, what it could not reproduce or test, and open questions.
7. **Before reporting:** rebase onto the named base, confirm the base is an ancestor of HEAD, and show that the diff
   against the base touches only its files.

## When the report comes back

Read it as a claim.

- Open the evidence. Check that the pass line names the revision you will ship and that the diff is only its files.
- A "helper test" where the real path could not run is a stated gap, not a pass.
- Rerun the key check yourself. Verify helper claims against the diff, not against the helper's adjectives.
- Send risky changes to a second reviewer with the facts ([review-changes](../review-changes/SKILL.md)). Send
  follow-up fixes back to the same helper, which keeps its context, with the review's points quoted.
- Fold temporary work-in-progress commits into the reviewed change before it is merged.
- Tell the requester what landed in plain words. Never relay a result you have not checked.

For read-only audits and sweeps, see [references/read-only-sweeps.md](references/read-only-sweeps.md). For why each
rule exists, see [references/why-each-rule.md](references/why-each-rule.md).
