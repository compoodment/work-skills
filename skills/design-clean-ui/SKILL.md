---
name: design-clean-ui
description: Designs and simplifies app screens, game HUDs, tools and pages so the person's work leads - less clutter, contextual controls, progressive disclosure, plain labels, live feedback, nothing that jumps or resizes - while keeping the product's own style and needed information. Use when designing visible UI, or when a screen is cluttered, busy, not clean, or a popup or panel is in the way.
---

# Design clean UI

A complex tool does not need a screen full of controls or text. Let the person's work lead, simplify how things are
presented, and never remove what the tool can do. Generic-looking choices and copy: [remove-ai-look](../remove-ai-look/SKILL.md).
Moving parts: [review-ui-motion](../review-ui-motion/SKILL.md).

## Design around the task

- Find what the person does here and what they must see or act on now. Take it from the brief and the product; ask
  only when the answer would change the design.
- Start from the content or activity. Let placement, grouping, previews and direct manipulation explain before text
  does. In a game, prefer cues in the world.
- Frequent actions stay at hand. Rare controls live in a clearly named panel or menu, or appear when their tool or
  object is selected. They still need a findable route: hiding everything is not progressive disclosure, and routine
  actions behind extra clicks only look sparse.
- Every heading, badge, bar, icon, border and sentence earns its place. Cut repeated instructions, ornamental labels
  and containers that add no hierarchy.
- Match the control to the job: an on/off setting is a checkbox with its label, a choice between named values is a
  segmented control, a button runs an action, and only the main action is filled.
- Group controls by what they do, not how often they are used. "More" and "Advanced" buckets are a last resort.

## Words and state

- Short, consistent action names that describe the outcome. A visible label wherever an unfamiliar icon would need
  guessing; every icon control has an accessible name.
- A tooltip names the control or its outcome ("Brush (B)"). It does not explain what a control fails to do. Essential
  instructions and recovery never depend on hover, and tooltips also open on keyboard focus.
- State sits next to what it is about: selection, saved or unsaved, real progress. Never colour alone. Routine success
  can be brief; an unresolved save or export failure stays visible until handled.
- One word per thing everywhere: menus, tooltips, docs. After a rename, search every visible string.

## Stability and flow

- Nothing the person did not ask for moves, opens or resizes. A hint, toggle or new value never shifts its neighbours:
  reserve the space, or put the text where it fits.
- Changes show while the person makes them: a value edited in a popover updates the work at once, with no
  open-change-close-reopen loop.
- Overlays fit the smallest supported window, close on an outside click and on Esc, and never cover the next action.
- Design and judge at the sizes people actually use. The smallest supported window only has to avoid cut-off or
  unreachable controls; do not rearrange a good layout for it.
- Draw custom icons and check them at 16, 20 and 24 px. Do not use emoji as icons.
- Check each system the product ships to, and a high-contrast setting.

## Keep character and access

Cut competing chrome, not the work's character: keep the requested palette, bold type and identity where they serve
the brief. Quiet does not mean tiny, low-contrast or generically minimal. Keep visible keyboard focus, comfortable hit
targets and alternatives to gestures. Show the focus outline when keys move focus, hide it after a pointer press.

Details to reach for: [references/craft.md](references/craft.md). A project's approved look wins over any tip.

## Check the result

- Look at the rendered screen at real size. Squint test: after five seconds, say the screen's job and its one main
  action; shrunk or in greyscale, that action still stands out.
- Walk the main task, finding a rare action, and recovering from a failure. Fix any ambiguity or extra step the
  simplification added. If you cannot render it, say so.
- Then run [remove-ai-look](../remove-ai-look/SKILL.md) and [stress-test-ui](../stress-test-ui/SKILL.md).

## Credit

Ideas adapted, in new words, from Impeccable (Apache-2.0), Anthropic's frontend-design skill (Apache-2.0), Vercel's web
interface guidelines and Charles Liu's design skills (MIT). See NOTICE.md.
