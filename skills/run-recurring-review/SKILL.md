---
name: run-recurring-review
description: Runs a regular self-review of how work and the workspace are going, on a fixed cadence - what the user had to repeat or correct, stale promises, claims and docs, whether yesterday's fix held, wrong reports, machine and storage state, one improvement idea - with evidence for every finding and a log that prunes checks that never find anything. Use when setting up or running a daily or weekly review, when a recurring check is due, or when asked what was forgotten, stale or repeated.
---

# Run a recurring review

A review that finds nothing for weeks is waste; one that finds only what the user already complained about is late.
This one is short, evidence-first and keeps improving itself. Pick a daily or weekly cadence by how fast things go
stale.

## Set it up

- When you finish a review, schedule the next as a tracked item with a date and close your own, so exactly one is
  open.
- Keep a hit log (one row per check per run), the dated reports and a list of what the owner refused. Template:
  [references/report-template.md](references/report-template.md).

## The core, every run

Reread this file at the start of each run, never an earlier copy, and walk every numbered item. An input that is not
available is marked at its item as skipped, with why.

1. **What the owner said twice, or corrected.** A repeated request, an overrule, a confused question showing an
   earlier reply was unclear. If no rule prevents it now, that is the fix. Also questions they answered that still
   wait on them. Never read absence from the clock; people reply at any hour.
2. **Promises and claims.** Messages promising "later" with no tracked item; claims held for a day with no post from
   their holder; items untouched for days, overdue or with the wrong next actor; a request with several points closed
   without a walk; a handed-over item the receiver never took.
3. **Yesterday's fix.** Did it hold? Say so either way.
4. **Wrong reports and loose ends.** A claim later disproved, and which check was skipped; a build, gate or background
   job started with no reported end; a discussion with points left and no post for a day.
5. **The machine.** Confirm storage is mounted before reading any space number; then disk space, memory, scratch
   folders older than a week with no report, and working copies whose branch is already merged (investigate each,
   never delete automatically).
6. **Spend.** Usage per agent and per helper from their own logs, as raw counts beside any money estimate. Count
   spend toward a task only when it is tagged; label the rest unassigned.

## Plus one rotating area

Short beats wide: the core plus one area per day, so a week covers everything. An example week is in
[references/rotation.md](references/rotation.md).

## Evidence or nothing

Every finding names its source: a message link, a file and line, a log line. What cannot be checked is "unknown",
never "fine". Before raising a finding, check it is not already an open item and was not refused before. Read-only
sweeps can go to a helper one model size down; check each finding before posting it
([delegate-to-subagents](../delegate-to-subagents/SKILL.md)).

## The post

One post, at most one screen: **Needs you** (at most six numbered plain questions, each with a recommendation; or
"Nothing needs you"), **Found** (most important first), then the one fix the review made. Details go in the dated
report. Each question for the owner is a tracked item waiting on them.

## Review the review

- Anything the owner caught that the review missed becomes a check, with their message as its reason.
- A check that finds nothing for two weeks moves to the rotation or goes, unless it is cheap and guards something
  serious (storage mounted, free space, recovery): those stay however quiet they are.
- Improve a rule by rewriting or merging its passages, never by adding one rule per incident.
- Once a week, say what changed in the review and why. Findings for another agent become items they own; the review
  changes only its own parts.
