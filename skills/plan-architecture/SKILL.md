---
name: plan-architecture
description: Plans a new software layer, data format, tool or substantial refactor by choosing where each rule lives, how callers share behaviour, where module boundaries go and which checks the change needs. Use when designing a new module or format, adding a second kind of something, splitting a large module, renaming a concept, or when the same rule is copied in several places.
---

# Plan architecture

Most structural trouble is a rule that lives in two places, or a boundary drawn before anyone used it. Plan so that
each rule has one owner, callers go through it, and the next real extension is cheap.

## One owner per rule

- Give each rule one owner that has enough information to enforce it. Validate sizes and ranges at the model boundary,
  not in each screen. Choose the owner of an input stream when it starts and keep it until it ends.
- Route every real caller through the rule and test the callers, not only the rule.
- Fix a bug where its rule lives. Move callers that copy the behaviour to the owner and delete the copies.
- A shared component owns its sizing, drawing, keyboard behaviour and accessibility. The command or document behind it
  owns the edit and its undo. A catalogue that renders the production components in every state (rest, hover, press,
  focus, disabled, high contrast, long labels) turns drift into a visible failure.
- When bypassing the shared component is wrong, add a lint with a deliberate counter-example that must fail it, and
  measure what the lint costs in the gate. Each legitimate exception gets a written reason.

## When a second kind arrives

List what both kinds must expose (bounds, rendering input, durable state, memory cost). Use an enum for a few
distinct behaviours, and a shared declaration for many entries with one contract. Keep specialised operations local.
Let tools ask what an object can do rather than listing its types.

## Where to cut modules

Split large modules by responsibility and move their tests with them. A separate package or crate has to earn its
boundary, by independent use or by measured build improvement. Sketch the next real extension, or try it on a branch,
and count the unrelated rules it forces you to touch. Add an abstraction or a plugin contract when real callers need
it, not before. Record the decision where the project records architecture.

## Change all callers at once

Switch every caller to the new contract and delete the superseded path in the same change. When the shared data
changed, exercise reopen, recovery, undo and export. Historical notes and refusal fixtures may name old versions.
A rename changes identifiers as well as labels (action, menu and preset ids, saved field names). Whether old
identifiers are still read is a policy decision: [references/compatibility-policy.md](references/compatibility-policy.md).

## Checks the plan names

- Known reference outputs or saved fixtures that protect behaviour across the change.
- A concrete input or interleaving that could break the boundary, run through the real path for each kind.
- The cost of any new lint or mutation gate.
- Data: [make-saves-durable](../make-saves-durable/SKILL.md). Performance policy:
  [measure-ui-latency](../measure-ui-latency/SKILL.md). Review of the result: [review-changes](../review-changes/SKILL.md).

If the question is open and the options differ in ways that matter to the owner, settle it first with
[decide-with-evidence](../decide-with-evidence/SKILL.md).
