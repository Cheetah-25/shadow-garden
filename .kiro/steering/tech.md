---
inclusion: always
---
# Tech constraints

- One self-contained `index.html`: vanilla HTML, CSS and JS. No build step, no frameworks, no external images. Only Google Fonts load from outside, with system fallbacks.
- All progress goes in `localStorage` key `shadowGarden.v1`, through `save()`, which waits 300 ms and is flushed when the page is hidden or closed. Wrap every storage call in try/catch.
- Rendering: `render()` redraws the top bar, the tab bar and **only the visible tab** (`renderView`). Never rebuild hidden tabs.
- Timers: a single 100 ms interval runs only while a timer is running (`ensureTick` / `step`). Time is measured from `performance.now()` so it doesn't drift.
- Theme: `html.mode-mob` / `html.mode-shadow` hold the color tokens. Copy that differs by mode uses `<span class="m">` and `<span class="s">`. Module colors come from `--mc`.
- Text from other users (chat) is rendered only through `textContent`.
- Accessibility: 44 px touch targets, visible focus, `prefers-reduced-motion` respected, Lite effects toggle.
