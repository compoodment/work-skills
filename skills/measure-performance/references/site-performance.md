# Compare page loads and scrolling

Use the site's budgets. Choose the first screen and the heaviest scroll section before editing. Record
start and end offsets, duration and input method. Example targets include a 390 × 844 phone viewport at
three device pixels per CSS pixel and a 1280 × 720 laptop viewport. Label emulation separately from hardware.

Run the same route in Chromium and WebKit where supported. Alternate baseline and changed builds on the same
device with matching cache and network conditions. Compare within each engine. Record transferred bytes,
time until useful content appears, frame intervals and peak memory. Trace the worst stretch.

| Evidence | Change to try | Check again |
|---|---|---|
| A large video downloads before it comes into view | Supply a poster and defer the video request | First screen, transferred bytes and playback delay |
| Each scroll handler forces layout | Read positions together before writing styles once per frame | Layout time and frame gaps |
| A small change repaints a large area | Limit drawing to the visible region or isolate the moving element | Repaint area, frame time and memory |
| Work continues off screen | Pause hidden effects and resume at the current position | Idle cost and the first frame on return |

Try layer promotion only for a measured cost. Extra layers can raise memory use on phones.
Compare screenshots at identical offsets side by side, including reduced motion. Replay jumps and reversals.
Report the scenario, environment, before and after values, baseline variation and missing checks.
Repeat borderline runs. Count a gain only when it exceeds noise and preserves detail and behaviour.
