---
name: stress-test-ui
description: Tries a screen, page or component with the worst real content and conditions before it ships - long, empty or huge values, narrow and zoomed views, both colour schemes, keyboard only - and fixes what breaks. Use for app windows, dialogs, lists, site pages and choice pages, and when a layout overflows, jumps, is cut off or breaks on someone's phone or desktop.
---

# Stress-test UI

Layouts get checked with tidy sample data and then break on real content. A long checksum runs off a phone screen,
a copy button covers a long command, words break at hyphens, a hover clip makes a grid jump. Find those before anyone
else does.

## Try the content

- **Text:** the longest real value (file names, paths, names, commands, checksums, URLs), a one-character one, an empty
  one, and one with emoji, accents or non-Latin script.
- **Names that arrive from outside** (axis names in a font, layer names in an imported file, a plugin's labels): try
  the longest real one that exists, not the ones on your test machine. Controls built against two short names break
  on the first long one.
- **Numbers:** 0, 1 (singular wording), and the largest real value. Check the product's documented limits.
- **Lists:** none, one, and the most there can be; a missing image, thumbnail or clip.
- **States:** loading, failed, offline, disk full, read-only, data from an older version.

## Try the conditions

- Contrast measured over the real background (gradients and images too), not judged by eye: 4.5:1 for text, 3:1 for
  large text and icons. Nothing people must read under 12 px at its viewing size.
- **Sites:** 320 px wide, 200% zoom, light and dark scheme, reduced motion, no JavaScript, keyboard only (focus visible,
  never on something hidden), a slow connection.
- **Apps:** the smallest supported window (only for "nothing cut off or unreachable"), a large one, high-DPI scaling,
  the real system theme as well as the default, keyboard only, the longest window title and notification.
- Run every case on a private or virtual display, and take a screenshot of each.

## Fix and report

- Fix the cause, not the sample: let text wrap or truncate with the whole value on hover and focus, let flex children
  shrink, keep fixed sizes off things whose content varies.
- Rows of a name and a control share one name column, as wide as the longest name up to a cap, so every control starts
  at the same place.
- Keep the fixed cases in a test or a screenshot script so the next change is checked the same way.
- Report each failure with the case, a screenshot and what changed. Say which cases were not tried.

More cases to try: [references/cases.md](references/cases.md). A tidy-looking result still gets
[remove-ai-look](../remove-ai-look/SKILL.md) before it ships.

## Credit

Adapted, in new words, from the break-ui and mobile-native skills in emilkowalski/skills (MIT). The contrast
ratios are those of WCAG 2.x (text contrast, and non-text contrast for icons); the 12 px floor is a rule of thumb.
See NOTICE.md.
