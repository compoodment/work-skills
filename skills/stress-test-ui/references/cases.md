# Case library

Start from the screen's real data. Add cases here as you find them.

## Strings

- 200+ characters with no spaces (a checksum, a URL).
- RTL text mixed with numbers; combining accents; emoji with skin-tone modifiers; zero-width characters.
- Leading and trailing spaces; a name that is only spaces.
- A file name with the extension that matters at the end: shorten in the middle, keep the extension visible, show
  the full name on hover and focus.

## Quantities

- 0 items, 1 item, exactly at the limit, one past the limit.
- A count that changes the wording ("1 file", "2 files").
- A number wider than its column, in a different locale's format.

## Layout and conditions

- Window narrower than the design; window taller than the screen; a second monitor with a different scale.
- Text size increased at the system level; browser zoom 200%.
- Bold or selected states that change a label's width: reserve the wider width so neighbours do not move.
- A toast or hint that appears: does anything shift?
- Content that loads late: is the space reserved?

## Input

- Tab through everything: is the focus order sensible, the focus ring visible, nothing focusable while hidden?
- Escape closes overlays; Enter does what a user expects; undo works.
- Touch: targets at least about 44 px; no hover-only controls.
- A paste with unexpected content (rich text, a very long line, a newline).

## Rendering

- Both colour schemes and a high-contrast mode.
- No custom fonts available (fallback metrics differ).
- A slow network and a failed image.
