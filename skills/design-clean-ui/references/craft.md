# Craft tips for clean UI

Good practice for new screens. Never use a tip to restyle a look the project has approved. Tips marked [web] apply to
HTML pages only.

## Visual craft

- **Nested corners:** inner radius = outer radius minus the padding, so the gap looks even. Only where corners are
  round.
- **Borders:** a see-through dark or light line (about 8-12% opacity) blends into any surface; a fixed grey does not.
- **Palettes:** pick shades in a perceptual space such as OKLCH, so "equal lightness" looks equal. Use it to check a
  ramp rather than to replace an approved one. Blend gradients there too so the middle does not turn grey [web].
- **Icons:** stroke width matches the weight of nearby text; one size, one stroke, one set.
- **Dark mode:** show depth with lighter surfaces, since shadows barely show. One depth cue per surface.
- **Scroll rows:** fade the edges with a mask so cut-off items look intended.
- **Product shots on white:** a multiply blend makes the white vanish on a tinted page [web].
- **Full-height sections:** `100dvh`, not `100vh`, so phone browser bars do not cut them [web].
- **Spacing:** a 4 px grid; same thing, same size; smaller gaps inside a group than between groups. Measure on the
  render: the gap between groups is at least twice the largest gap inside one; a label sits nearer its own field than
  the one above; a heading has more space above than below.
- **Colour:** one neutral ramp with three text roles (main, secondary, muted); keep muted text near 4.5:1 contrast.
- **Grain:** a little noise over a gradient hides banding. Add it only to fix banding.

## Typography

- **Tabs:** reserve the bold width so picking a tab does not shift its neighbours.
- **Links:** an underline offset of about 0.2em so lines clear descenders [web].
- **Headlines:** scale smoothly with width, not in jumps at breakpoints [web].
- **Quotes:** curly quotes and apostrophes in prose and report pages.
- **File names:** shorten in the middle so the extension stays visible; full name on hover and focus.
- **Narrow columns:** automatic hyphenation with the page language set [web], never in checksums and commands.
- **Card titles:** at most two lines with an ellipsis, full text on hover or focus.
- **Weights and numbers:** weights 400-500, 600 for rare emphasis; hierarchy from size and colour. Sentence case rather
  than wide-tracked capitals. Tabular figures and one number format per screen; comparable numbers right-aligned with
  equal decimals.

## Interaction

- **Destructive actions:** Delete sits away from Save and is never the bigger target. A dialog confirming deletion
  focuses Cancel and names the verb on the button ("Delete 3 layers").
- **Undo beats "Are you sure?":** anything reversible happens at once with an undo for a few seconds; confirm only what
  cannot be undone. Closing the window commits the pending action.
- **Hit area, not icon size:** the icon stays small, its clickable zone about 40 px with a pointer and 44 px for touch;
  a row that acts as one link is clickable as a whole.
- **Questions:** before refining a flow, walk it start to finish and list every question the app asks. Reuse an answer
  it already knows if the person can see and correct it. Leave a consequential choice unselected when the app cannot
  know it.
- **First frame and errors:** the first paint shows saved preferences as soon as they are known, and an error keeps
  what the person entered.
- **Reward early, punish late:** show progress as soon as someone types; show an error when they stop or leave.
- **Recognition over recall:** offer a few choices instead of an empty box.
- **Origin-aware popups:** a popup grows from what opened it, not from the screen centre.
- **Human in the loop:** a tool suggests freely and asks before changing the person's work.
- **Optimistic updates:** show the result at once and sync in the background; fall back visibly on failure. Never claim
  "saved" before it is.

## Laws of UX that earn their keep

- **Fitts:** bigger, closer targets are faster.
- **Hick:** more choices, slower choice. Few options, one primary action.
- **Miller:** chunk and group long items; people hold only a handful in mind.
- **Postel:** accept messy input (spaces, case, pasted formats), return clean output.
- **Jakob:** people expect your app to work like the apps they know; Ctrl+Z, Esc and Enter mean what they mean elsewhere.
- **Doherty:** respond within about 400 ms or show progress.

Credit for these tips is in NOTICE.md.
