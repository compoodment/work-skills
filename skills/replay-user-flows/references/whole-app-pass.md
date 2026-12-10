# Whole-app pass

## Inventory table

Build it from the build you are testing, not from memory.

| Area | Action | Start state | Input | Expected | Observed | Status |
|---|---|---|---|---|---|---|
| File menu | Save as | document with 2 layers | menu, name, Enter | file opens with 2 layers | ... | pass / fail / blocked: reason |

Cover menus, tools and their options, panels, dialogs, shortcuts, gestures, empty states and error states. A
disabled action gets its reason noted, then is tried again once its prerequisites exist. When measuring performance,
mark the start and end of each action in the same replay and link the numbers from the row.

## Task runs

Add a few tasks that go from an empty document or a supplied file to a usable result. Adapt these to the product:

- Make a small deliverable with a shape, edited text and an effect, and export it with transparency.
- Lay out two pages or boards with an element crossing an edge, change focus and zoom, export each separately.
- Import a photo or file, transform it, change a colour, save, close and reopen.
- Draw with a pen tablet or touch, revise it, use undo, and check which settings survive reopening.
- Make a small pixel-aligned asset and compare its on-screen display at actual size with the exported file.

## Variations

- Change the order of steps or move focus mid-way.
- Send the same command through a second entry point (menu, shortcut, context menu).
- Repeat a long sequence to watch memory, history length and recovery.
- Use disposable files for clipboard, import and fault cases.

## When a reference product informs the workflow

Record the shared goal, the input and the actual paths in both products. Compare lost discoverability and unexpected
results as well as click count.
