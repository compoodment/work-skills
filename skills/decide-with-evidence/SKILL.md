---
name: decide-with-evidence
description: Settles an open design or architecture question by reading what is already decided, splitting the research into numbered questions, measuring on the real hardware instead of opining, comparing findings critically, recording one dated report, and putting the owner's part to them as numbered options with a recommendation. Use when a design or architecture decision is open, when asked to research, compare options or "what do you think", or when a point in a long discussion must be settled and recorded.
---

# Decide with evidence

Decisions go wrong two ways: someone builds on a shape nobody picked, or a discussion ends after the first agreement
without anyone attacking it. This skill makes the evidence visible and the outcome recorded. A plain factual lookup is
not this; this is for a choice.

## Prepare

- Read the project's recorded decisions first and say what stays fixed: earlier picks and earlier refusals.
- Split the request into numbered questions. If several people or agents research in parallel, split by area, but have
  each answer every question so the answers can be compared. Helpers may do the reading
  ([delegate-to-subagents](../delegate-to-subagents/SKILL.md)); whoever asked checks their claims.

## Research

- Prefer a measurement on the real hardware to an opinion, and say where each number came from. The same action
  measured on a virtual display and on a real one has differed several-fold.
- Look first at the closest existing implementation, in your own project or in a comparable one, and say what it
  does and what you take from it.
- Reuse other projects' ideas freely and keep it light. Copy code only when it is clearly beneficial, a good fit and
  small, under a licence that allows it, and keep its copyright and licence notice in the project's notices.
- Be critical of each other's findings, and write down what you could not read (a site that refused, a missing file).

## Compare and record

- Compare, do not merge. Where researchers agree, where they differ and why, and one recommendation per question.
- Write one dated report in a place the project keeps reports, linked from the plan or the architecture doc. A report
  left in a scratch folder is lost.
- Ask the owner the questions that are theirs, as numbered questions with lettered options and one marked
  recommendation ([coordinate-with-teammates](../coordinate-with-teammates/SKILL.md)). Explain in terms from products
  they know. Anything visual gets a picture ([offer-design-options](../offer-design-options/SKILL.md)).
- When they answer, write it into the docs at once, with their words, and say where.
- Talk first only when the decision shapes the code. Reversible work can continue meanwhile; do not build on a shape
  the owner has not picked.

## Settling a point in a longer discussion

A discussion between agents, or between an agent and a person, closes a point only when it has facts from more than one
kind of source, real options, several checked rounds, a cheap probe, the owner's part and a recorded outcome. The
checklist and a post template are in [references/settling-a-point.md](references/settling-a-point.md).

After the decision, plan the build with [plan-architecture](../plan-architecture/SKILL.md).
