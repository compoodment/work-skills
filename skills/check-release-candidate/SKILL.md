---
name: check-release-candidate
description: Decides with evidence whether a build may replace the installed version or be sent to anyone, in one GO / NO-GO report with a row of evidence per check - the exact artifact, every way the app starts, what the person sees, a fresh profile, and a trial install that is easy to remove. Use before switching your own install to a new build, before sending a build to testers or users, and when asked "is it ready", "can we switch" or "is this safe to install".
---

# Check a release candidate

Each check below exists because a build once passed something looser. A launch worked while the installer still
listed the old product; an uninstall left a broken shortcut; double-click opened the app while "Open with" did not
list it. The report makes the looser pass visible.

## The report

- One read-only, dated file with a verdict: **GO**, **NO-GO** or **NEEDS-REVIEW**.
- One row per check, with evidence: revision, artifact hash, system, steps, and a log or screenshot. A row without
  evidence has not passed.
- The build under test is one commit that passed the gate, built once, and the hashes match the payload that was
  tested. A rebuilt "same" build is a different build.
- Decide the plan for going back before switching. Some projects fix forward instead of rolling back; whichever it
  is, say so in the report.
- Order of recipients: a test machine first, then the owner, then the public. Say "live" only after checking that it
  is ([merge-changes](../merge-changes/SKILL.md)).

## What the package must repeat

Source tests do not cover what packaging can change. Check on the package bytes: every start path and icon; a fresh
profile's save, reopen, undo and recovery; libraries resolved at run time (for example image-format libraries); anything
that relaunches itself; links handed to the launcher; and any panel that a late fix touched.

## Every way the app starts

A switch checks each one on the build under test, not only the most used.

- **Linux:** the application menu, the terminal command, every desktop shortcut (look in the desktop folder), a file
  opened from the file manager (by association and through "Open with"), and the login or autostart entry if any.
- **Windows and macOS:** the Start menu or Launchpad, desktop shortcuts, a document double-clicked in the file
  manager, and "Open with". The installed-apps list proves registration (name, version, icon), not that it starts.
  Windows installers: [references/windows-installers.md](references/windows-installers.md).
- Each one starts the new build: `--version` or About names the same revision.
- Add every start path found later to the list.

## What the person sees

Check the version on the welcome screen and in About, not only the revision: a build can pass with the right code and
still show the previous version number. A preview's "what's new" text is written like a public one: a few plain
highlights, each starting with a verb, no test steps.

## A trial install

Keep the person's files where they can see them (for example a visible folder in their documents), keep settings and
recovery data in one hidden folder inside it, and install the app in one folder of its own. Removing it is deleting
those two folders and the menu entry, and the hand-over says where each is. A switch of the real install preserves the
existing document, export and recovery locations.

## Speed, before publishing

Run the same scripted workflow on the candidate and on the previous release, on the same machine and fixture, three
times, and compare medians; method and thresholds are in [measure-ui-latency](../measure-ui-latency/SKILL.md). Treat a
flag as a review finding rather than a gate until several batches have shown the noise.

## Hand-over message

Generate it from the report: what is new, how to open it, what is not in it yet, and "reply with what happened and the
build version", so feedback names the build. After the check, publishing is [ship-release](../ship-release/SKILL.md).
