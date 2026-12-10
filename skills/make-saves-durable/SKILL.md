---
name: make-saves-durable
description: Designs and verifies durable saves, autosave, recovery, exports and shared-data updates so that a crash, a full disk or two concurrent writers cannot lose work. Use when writing code that saves, exports, syncs, caches or updates files or records, when reviewing such code, or when a user reports lost or corrupted data.
---

# Make saves durable

First identify the last recoverable state, and the operation that makes the next state durable. Keep the recoverable
copy intact until that operation finishes. Reuse the project's existing atomic-write or transaction helpers. Reliable
hardware does not replace drafts, durable writes or locks.

## Patterns

- **One file.** Write a temporary file in the same directory, flush and sync it, rename it over the target (atomic
  on one filesystem), then sync the directory. Give each new export a fresh destination, enforce that when
  publishing, and never write over the original input.
- **Several files.** Sync the data first, then publish the one record that refers to it. Delete old data only after
  the record is durable. Test interruption on both sides of the publish step.
- **Shared state.** Lock or use a transaction around the whole read, validate and update. Check a revision or identity
  so a stale edit is rejected. A background save marks only the revision it captured as saved, so newer edits stay
  marked unsaved.
- **Uncertain success.** If a request may or may not have landed, journal it or give it a stable key, and return the
  committed result on retry. Compare the content before treating a retry as the same operation.

## What the person sees

- Recovery is offered when the app reopens. Unsaved drafts are kept apart from the last explicit save.
- On failure, say what failed and keep the edits. Never show "saved" before it is true.
- If cleanup or a refresh fails after publishing, the save must still be recognisable so a retry cannot duplicate it.

## Test it

Use disposable data. Interrupt just before and just after publishing: inject a full-disk error, or kill only the
isolated test process. Interleave two writers and check the final state and a reopen. Check that the old file is
still readable after a failed write and that its contents, not just its existence, are right. Per-platform details,
including where the patterns differ: [references/platform-notes.md](references/platform-notes.md).
