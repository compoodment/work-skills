---
name: review-ui-motion
description: Reviews and builds motion in an app or site (animations, playing clips, hover effects, scroll entrances, transitions) so each moving thing has a reason, never jumps or blocks, respects reduced motion and stays fast, and finds the bad frame by plotting frame-to-frame differences. Use when adding or changing motion, when something feels glitchy, jumpy, flickery or slow, or before shipping a page or screen that moves.
---

# Review UI motion

Motion should make the work feel alive, not get in the way. This checks how motion behaves, not how much there is: the
project decides the amount.

## For each moving thing

- **Say why it moves:** it shows an effect, shows a change, or gives feedback. Things used many times a day, keyboard
  actions and status updates do not animate.
- **It never moves the layout.** Animate transform and opacity, and overlay new things instead of inserting them. A
  hover clip inserted above a picture makes the grid jump; laid over it and faded in, nothing moves.
- **Interrupted, reversed or repeated quickly, it continues from where it is.** Off screen it pauses and loads
  nothing until seen.
- **Hover effects exist only where hover exists** (a mouse) and are never stuck after a tap.
- **No controls drawn for the motion itself.** A click on a playing clip pauses or plays it; a keyboard way shows only
  on focus.
- **Reduced motion:** content appears at once and still, nothing stays hidden waiting for an entrance. A sign of running
  work (spinner, progress) keeps moving, since a frozen one reads as a hang.
- **Nothing meant to enter is visible before its entrance, and nothing stays hidden if the script fails.**

## Speed

Measure the moving page or screen before and after, on the slowest machine it must run on
([measure-ui-latency](../measure-ui-latency/SKILL.md)). Look for work repeated every frame, off-screen work and large
media; shrink files without losing quality.

## Find the bad frame

Do not judge a clip by watching it. Drive the motion from a controllable clock, capture every frame on a private or
virtual display, and plot the pixel difference between neighbouring frames. A jump is a spike; a stall is a flat line.
Look only at the frames around each spike. One capture at a time, since a capture is heavy work.

## Check

Record the moving parts (a short clip or a frame sheet), go through the list above for each, and report file,
behaviour and fix. Re-check the reduced-motion and keyboard paths after any change.

For timings, presses, entrances, springs, tooltips and theme switches on new motion, read
[references/craft.md](references/craft.md); it never overrides a project's own decisions.

## Credit

Ideas adapted, in new words, from Emil Kowalski's animation skills (MIT) and Charles Liu's polish and UX-animation
skills (MIT), plus timing guidance from charles-unslop (CC BY 4.0). Changes: reworded, condensed and merged; their
shadow, backdrop and gesture advice is not adopted. Not endorsed by the authors. See NOTICE.md.
