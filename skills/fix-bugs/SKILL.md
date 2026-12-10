---
name: fix-bugs
description: Reproduces a concrete defect, proves its cause, finds the other callers and siblings that share it, fixes it once at the source and verifies the fix on the real entry point. Use when a bug is reported, a test fails for an unknown reason, a previous fix did not hold, or before claiming something is fixed.
---

# Fix bugs

Read the project's recorded decisions before changing behaviour. Keep approved features, data and documented behaviour
unless they are the defect, and ask before removing a feature. Similar failures can have separate causes.

1. **Capture the case.** The exact action, expected result, actual result, version, environment and starting state.
   Read earlier fixes for the same area. Keep several plausible causes open until each is checked.
2. **Reproduce and find the first wrong decision.** Run the failing case on the current code before editing anything.
   Find the first wrong value or state, then explain why the failing input reaches it, why a working input does not,
   and what changed. For timing or load problems, reproduce under the same load rather than on an idle machine.
3. **Find everything that shares the cause.** Shared helpers, duplicated rules, real callers, sibling screens and
   pages. Check the original path, one sibling that shares the rule, and one that is meant to behave differently.
   Fix the cause once, where the rule lives.
4. **One focused fix, one check.** Commit the fix with the check that proves it. Run the changed tests and the
   project's required gate, then verify the running version and its behaviour, not only the source.
5. **Report what the person sees.** The cause, the paths fixed, before and after proof, and what still needs proof.

## Before you say "fixed"

- Run the exact proving command fresh. Read its full output and its exit status.
- Make sure the check can fail: it should be red on the old code, or with the defect reproduced in a fixture.
- Verify a helper's claim against the diff and a run of your own.
- Keep the bug open if the original case, an affected sibling, the live version or preserved behaviour is unverified,
  and say which.

## When it repeats

Read [references/examples.md](references/examples.md) when a bug keeps coming back, a timing test measures the wrong
event, or a tool writes somewhere unexpected.

## Related

[run-tests](../run-tests/SKILL.md) covers choosing and reading checks, and
[review-changes](../review-changes/SKILL.md) covers a second look before the fix lands.
