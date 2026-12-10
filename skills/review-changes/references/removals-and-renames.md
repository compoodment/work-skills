# Reviewing removals and renames

A removed or renamed name is a change to every place that still says the old one.

## Search for the old name everywhere it can live

- Source, tests and fixtures.
- Documentation, examples and comments that tell people to type it.
- Scripts, launchers, shortcuts, CI files and packaging.
- Saved data, settings and configuration keys.
- Menu, action and preset identifiers if the project stores them.

## Decide the compatibility policy on purpose

The project either keeps reading the old name for a while or refuses it clearly. Both are defensible; drifting between
them is not. Check which policy the project records, then check the diff follows it.

- **Refuse:** the read path has no fallback to the old name, and a file that uses it is rejected intact with a clear
  message. A fixture opens such a file through the real entry point and shows the refusal and that the bytes were
  not changed.
- **Keep reading:** the fallback has a test, a log line or a note that says when it will go.
- A one-time migration that discards a retired key goes once nothing can still write it.

## A scan can fail both ways

A keyword scan in a gate was tried and dropped in one project: it flagged correct refusal code and missed a fallback
that read two keys with `or_else`. Use a scan to find candidates, then read them.

## Report

For each old name: where it was found, what the diff does with it, and whether a test shows the chosen behaviour.
