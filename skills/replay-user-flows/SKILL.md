---
name: replay-user-flows
description: Exercises complete app workflows through the real controls, checks what a person would see after each action, and reduces any failure to the smallest seeded sequence that reproduces it. Use for playtesting, simulated user sessions, whole-app passes, verifying that a bug is fixed across a UI workflow, or when a test passes but the real app misbehaves.
---

# Replay user flows

Unit tests prove parts. A replay proves that a person can get from an empty window to a finished result. Choose whole
workflows from the user guide, drive them through the real controls, and keep every run reproducible.

## Plan the flow

Pick complete workflows and the entry points people use. Include plausible interruptions (cancel, close, resize),
pointer and keyboard input, undo and redo, reopening a saved file, and several documents where the app supports
them. Vary what can get stuck or lose state.

## Run it

1. Start from known, disposable input. Run GUI automation on a private or virtual display, and heavy runs on a machine
   that does not need the screen you are working on.
2. Use real controls, the terminal or the command line. After each action, confirm it hit its intended target,
   especially across focus changes, popovers and multiple windows.
3. Look at visible state during and after each edit. Hunt for hangs, hidden actions, a wrong undo, edits lost after
   reopening, and a saved file that differs from the finished result. Inject a write failure, or kill only the
   process you started ([make-saves-durable](../make-saves-durable/SKILL.md)).
4. Reach the same end state by pointer, by keyboard only and with reduced motion. Interrupt moving or running work
   halfway and check that it settles.
5. Record build, seed, actions, input, environment and the first failing assertion. Keep logs and screenshots,
   including those from failures that appear only under load.

## Clean up what you started

A driver that crashes skips its own close. After every run, list the processes started from the run's binary and
folder, stop each by process ID, and check that no window or dialog from the run is left on screen before you say the
run has ended.

## Saving, recovery and files

Wait for the final file, then read its contents: a chooser can close while the write is still going. With several
documents, give each edit distinct content and compare every saved file after switching, undoing or closing. After
interrupting a disposable editor, record which recovery files existed, then verify each restored document separately.
Open fixtures that really are in a supported format, and keep their hashes so a repeat uses the same bytes.

## Whole-app passes

Build an inventory from the build's menus, tools, panels, dialogs, shortcuts, gestures and empty states. For each row:
starting state, input, expected, observed. Mark rows blocked or unverified with the reason. Try disabled actions with
their prerequisites in place. See [references/whole-app-pass.md](references/whole-app-pass.md).

## Reduce a failure

Replay the failure with the same seed, then shrink it to the smallest failing sequence. Check related screens before
assuming one shared cause. Add coverage at the real entry point if existing tests would have missed it, then rerun the
original sequence and its neighbours.

Timing through accessibility queries and other observer pitfalls:
[references/observer-pitfalls.md](references/observer-pitfalls.md). Report scenarios, build, confirmed failures, fixes
and what did not reproduce.
