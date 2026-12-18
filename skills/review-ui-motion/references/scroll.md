# Scroll checks

Use the page's rules to decide whether an entrance plays once, repeats or follows the scroll position.
Try each route in Chromium and WebKit. Record missing coverage when an engine is unavailable.

1. Open at the top and through a deep link. Reload halfway down and return with Back. Compare each restored
   view with a slow scroll to the same position. Look for an early flash or half-drawn content.
2. Use a fast wheel movement, drag the scrollbar, then try Space, Page Down, End and Home. Jump over a whole
   section and return from below. Check the expected completed or reset state.
3. Reverse midway through an entrance. Step through the recording around the reversal. Switch reduced motion
   on during a second pass. Content should settle into a readable state. Try links with scripts disabled too.
4. Rotate or resize across a breakpoint halfway through. Pause where entrances overlap. Check text and focus
   remain visible. Tab both ways and try a touch tap for stuck hover effects.
5. Cross the same boundary repeatedly. Compare listener counts and memory after settling. Check that one
   input still causes one reaction.

For each failure give the route, browser, viewport, scroll offset, action, expected and observed frames,
and the responsible code. Include a still or short clip and list skipped cases.
