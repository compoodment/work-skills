# Data map

One row per place a person's data passes through. Fill it before the feature ships, and update it in the same change
that alters the data.

| Place | What exactly | Where it goes | How it is transformed | Expires |
|---|---|---|---|---|
| App settings file | preferences | person's own machine | none | until they delete it |
| Crash note | build id, OS, stack locations | person's machine; sent only if they choose | paths removed | newest five kept |
| Bug report | text they write + chosen diagnostics | shown first; sent only on confirm | free text opt-in | six months |
| Update check | app version | release host | no identifier | not kept by us |
| Site page load | request | host's journal | no referrer, no query string logged | 30 days |
| Support mail | their message | mailbox | none | deleted after it is handled |

## Questions per row

- Is each field needed for the purpose? If not, remove it rather than hide it.
- Could the field hold something personal by accident (a path, a file name, free text, a query string)?
- What does the fallback or error path record?
- Who else holds a copy (relay, backup, third party)? Does their retention fit yours?
- Does the privacy page say exactly this?

## Test with fakes

Use a fake address, user name, project path and file name. Trigger the normal path and an error path. Search every
output for the fake values. Anything you find is a leak, even if it is "only local".
