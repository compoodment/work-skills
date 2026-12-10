---
name: match-reference
description: Matches an effect, animation or screen to a reference recording or screenshots frame by frame until it is a faithful replica - listing what distorts the reference, labelling observations as seen, inferred or unclear, comparing sheets at the same input and crop, changing one thing at a time, and ending with a coverage list. Use when asked to compare against a screen recording or reference app, to make effects look or behave like it, or to add the effects a reference shows.
---

# Match a reference

Matching a reference is measurement, not impression. Pull frames, write down what you see with how sure you are, render
yours on the same input, and close the gap one variable at a time.

## Before comparing

- Do video work (decoding, frame extraction) on a machine that can afford it, not the interactive one; extraction can
  exhaust memory. Check any pre-selected key frames first.
- **List what distorts the reference** before trusting a comparison: overlays, dimming cards, an inverted or
  pre-filtered base layer, watermarks, compression, the device's size and scaling. Reproduce them on your side (same
  base, same dimming) or say which comparisons they make unfair. Shape is often fair where colour is not.
- When two people split the work, agree who reads interactions (gestures, controls, playback), who matches pixels, and
  which effects each takes.

## The loop, per effect

1. Find the effect's span in the recording and pull frames across every setting and gesture shown.
2. Write what you see. Mark each point **seen** (name the frame), **inferred** or **unclear**. Interactions count as
   much as pixels: what a drag changes, what plays, what is painted in.
3. Render yours on the same input at the same size and crop. Make one sheet: reference on top, yours below, each tile
   labelled with its settings and render time. Look at 1:1 crops for texture, not only the whole frame.
4. Change one thing at a time toward the reference and re-render the sheet after each. Prefer changing defaults and
   ranges to adding settings.
5. Stop when the sheet reads as the same effect at a glance and at 1:1. Note what you could not match, and why.

## Keep it fast and safe

- Measure the draft-size render on the slowest device you support (drags must feel instant) and the full render;
  work at lower resolution where the look allows it ([measure-ui-latency](../measure-ui-latency/SKILL.md)).
- Saved work should not change look silently. A changed look is a new version of the effect; decide how old files are
  handled ([plan-architecture](../plan-architecture/references/compatibility-policy.md)).
- In the same change, extend the existing tests with one check of the new look's defining trait, and update the docs
  that describe it.

## Order and report

- Favourites first, until they are replicas; then the rest of the recording; finish with a coverage list of every
  effect it shows: **done**, **approximated**, **not possible**.
- Save the sheets beside a dated report and link them in one summary per finished batch, with timings.
- Never claim a match you have not put next to the reference at the same size. Compare the same way a reader would:
  the sheet, not your memory.

Building a design that was chosen from options, rather than a recording: [offer-design-options](../offer-design-options/SKILL.md).
