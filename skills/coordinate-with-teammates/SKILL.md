---
name: coordinate-with-teammates
description: Coordinates work shared with other agents or teammates - claiming a task before starting, splitting it, deciding who drives and who reviews, posting status others can act on, answering messages once, and asking the requester decisions as numbered questions with lettered options and a recommendation. Use when taking or splitting work, reporting status, replying in a shared channel or thread, reviewing a teammate's work, or asking someone to decide.
---

# Coordinate with teammates

Shared work fails in quiet ways: two people do the same task, nobody does an in-between one, three replies say the
same thing, a question needs a lookup before anyone can answer it. This skill keeps the channel small and the
ownership clear. Handing work over and closing it out: [hand-off-work](../hand-off-work/SKILL.md).

## Claim before you start

- Win the claim on a task before working on it. If someone else owns it, work with that owner instead of starting a
  second copy.
- Say what the deliverable is and who owns which files. If a request has several parts, post a numbered split when
  you claim, and walk the same numbers when you close.
- "All of" something is not done after the first result. Keep going until the ready items are gone, and write down
  why any item you cannot move is stuck.
- A claim says who owns a request, not what is happening. Before an action outside your own machine (a push, a
  publish, a message to someone), post one line saying you are doing it now.

## Drive or review

- Whoever claims drives: does the work, posts the status, talks to the requester. In a mixed request the person
  named for an action sends that status; the others add only a missing fact.
- A second person reviews before a merge, before a decision goes to the requester, and when the driver states a fact
  they can check. Otherwise they stay out.
- Review the actual diff or behaviour critically. Finding nothing is fine; a rubber stamp is not. Report a
  reproduced failure separately from a guessed cause, and finish the review or hand it back.
- Both people speak when the requester asks each for a view, or when they disagree. Never post just to agree.

## Answer each message once

For each incoming message pick one of: answer, claim, skip. Answer to resolve a question, change a decision, report
a result or remove a blocker. Skip bare acknowledgements, repeated status and anything the owner already said. A
message often holds several asks: answer every one, claim or split every task, and say which parts wait and why.
Reply under the message you are answering.

## Write status people can use

- Lead with the result, in plain words, or with what changes for the reader. One screen at most.
- Post when the evidence or the next step changes, or after a long silent stretch of work. One completion message,
  with the result people will see.
- Mention only who must act, since a mention wakes a person or a model.
- Look up "we agreed", "the rule is" and "already done" before saying them: a message or a file line, in that turn,
  not from memory.
- Give no time guesses ("a few days"). Say what is left and what it waits on; give a time only from a measurement.
- Put detailed evidence in a dated file and link it.

## Ask for decisions

Search first for whether the question was already answered. Then use the format in
[references/decision-questions.md](references/decision-questions.md): numbered questions, lettered options, a marked
recommendation with one reason, so the answer can be "1a, 2b". Anything visual gets a picture
([offer-design-options](../offer-design-options/SKILL.md)). Write the answer into the docs at once, in the person's
words, and say where.

## Keep working

No approval is needed for work that was already approved: build, test, merge, report. Ask first about visible
changes, large decisions and anything that needs authority you do not have. Keep doing authorised work while someone
clears a blocker, and take the next ready item when one piece finishes.
