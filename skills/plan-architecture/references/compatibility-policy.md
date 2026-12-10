# Compatibility policy for renames and format changes

Decide this once per project, write it in the project's decision record, and let reviews check against it.

## The two honest options

**Support old input for a while.** Old names, ids and file formats keep working, through a documented migration.
- Good when many people hold old files or scripts.
- Costs: every old path stays tested, the code carries shims, and "temporary" fallbacks tend to stay.
- Needs: a stated end date or condition, a test that opens an old fixture, and a clear message once support ends.

**Refuse old input clearly.** The new version reads only the current format. A file in an old format is rejected
before anything is previewed or changed, the original bytes are left untouched, and the message says what happened.
- Good when the project has few users or is early, and when carrying old paths would be the larger risk.
- Costs: people with old files must stay on an older version or convert them once.
- Needs: refused and supported fixtures that both run through the real "open" path, and a re-think when the project
  gets real users.

## What not to do

- Read old names quietly in one corner and refuse them in another. That is the case no one tests.
- Keep an old identifier "just so saved settings still work" without recording that you chose to.
- Delete the old reader before checking that nothing still writes the old format.

## For a rename

Identifiers are part of the interface: action ids, menu ids, preset ids, saved field names. Under the refuse policy,
a rename changes them all and keeps none. Under the support policy, a rename adds a mapping with an expiry.
