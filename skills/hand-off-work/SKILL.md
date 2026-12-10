---
name: hand-off-work
description: Hands work to another person or agent, or hands it back to the requester, so the receiver can continue without asking - recording who does a later task before promising it, naming the checkout, base commit, what is ready, what was run and what is limited, and closing each point as delivered, decided or transferred. Use when handing off, promising something for later, saying something is done or live, or closing a task with several points.
---

# Hand off work

A handoff fails when the receiver has to rediscover what the sender knew. A promise fails when nobody is recorded as
the one who keeps it. Both are fixed by writing four facts down at the time.

## Before promising "later"

Record who does it, what starts it, and a link to the evidence, in a place that outlives the conversation: a to-do, an
issue, a scheduled reminder. Then cite that record in what you said. "I'll look at it later" with no owner and no
trigger is a lost item. A task that waits on something becomes a recorded item with the wait as its trigger; it does
not stay as an open claim that looks like active work.

## A handoff names

- **Where:** the checkout, branch or commit, and the base revision you started from. Record the base at the start and
  check it at the handoff; if the base moved, say so.
- **What is ready**, and what is not.
- **What was run**, on which revision, with the result. See below.
- **What is limited:** known gaps, cases not tried, things you chose not to touch.
- **How to continue:** the next action and who takes it.

A template is in [references/handoff-template.md](references/handoff-template.md).

## Run the cheapest check that could disprove it

Before a handoff, or before an expensive run, take the cheapest check that could prove your claim wrong, and run it
with the inputs the receiver will use. Run it again when an input changes. A check of a neighbouring property does not
count: that the build compiles does not show that the file opens.

## An item stays yours until the receiver says it is theirs

Sending a message is not a transfer. Until the receiver names the item as theirs in their own tracking, keep it open
under your name and keep an eye on it.

## Before you say done or live

- Check the real state, not the to-do text, which is old. Look in the code, the main branch and the thread for the
  thing itself before telling someone an item is open, stale or finished, or before closing it on someone's word.
- "Merged" and "running" are different facts. Report both: the commit you checked on the main branch, and the version
  the running process or the served artifact reports ([merge-changes](../merge-changes/SKILL.md)).
- A plan or an open to-do is pending, not done. Say what is verified and what still needs work.

## Close each point as one of three things

- **Delivered:** a commit on the main branch or a check that passed, named.
- **Decided:** the owner's words, written where they are used.
- **Transferred:** a named owner and a record they hold.

A checklist row is none of these. When a request had numbered points, walk the numbers at the end and give each one
its outcome and where it is written, before closing the request. A point that never became an item cannot be caught
by any later check, so enter each point as an item when it is raised.

For the way to talk with the requester while doing this, see
[coordinate-with-teammates](../coordinate-with-teammates/SKILL.md).
