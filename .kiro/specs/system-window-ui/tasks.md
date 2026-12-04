# Implementation Plan: System Window UI

All tasks edit `index.html` only (plus the spec docs listed in task 12). Verify each task in a browser, using Preview Awakening, New Day and Complete all from Settings to reach each state. After every task the page must still load with no console errors. No automated tests are added. Code placement follows `design.md` section 0.

- [x] 1. State, helpers and migration
  - Add `alloc`, `hiLevel:null`, `notifDay`, `pen` to `defaults()`; merge `alloc` and `pen` like `xp` in the loader (data only, no helper calls, to avoid a TDZ error that would wipe saves).
  - Add `levelOf`, `manaInLv`, `secsToMidnight`, `reduceMotion` before `KEY`; add `ptsFree`, `statVal` and `fixState()` after `isDone`; call `fixState()` before `syncCalendar()` and after Erase.
  - Verify: old save without new fields loads with no errors and keeps its data; Erase resets all four.
  - _Requirements: R5.2, R5.3, R5.7, R5.8, R5.10, N6_

- [x] 2. System window CSS (shadow mode)
  - Add a `system windows` CSS section at the end of `<style>`. First move the shadow body-gradient colours, `.start` and `.toast` gradients to variables `--t1` to `--t4`, with identical default values.
  - Glass background, cyan glowing border, four-corner brackets in `::before`, scan-lines in `::after`, `backdrop-filter` blur.
  - Apply to `.card` and `.modal-card` (no blur on `.qc`); glass fill and border only on `.q`, `.ladder li`, `.hist li`.
  - Keep module accent colours on the carousel cards.
  - Lite: no blur, no scan-lines, solid fallback background.
  - Verify: all tabs in Shadow Mode; Lite on/off; Mob Mode unchanged; text contrast readable.
  - _Requirements: R1.1–R1.8_

- [x] 3. Overlay queue
  - Add `popQ`, `popOpen`, `pump()`; call it from `endOv()` and `#mClose`; make `flushRanks()` respect `popOpen`.
  - Verify: Awakening and rank-up still behave as before.
  - _Requirements: R2.8, R6.7, N5_

- [x] 4. Audio and typewriter helpers
  - Add `chime(kind)` with the blocked-audio fallback (first pointer or key event), honouring `S.sound`.
  - Add `typeInto()` with skip and reduced-motion handling.
  - _Requirements: R2.2–R2.5, R6.4, R6.5_

- [x] 5. Daily Quest notification
  - Add `#notif` markup and CSS (self-styled, works in Mob mode), hidden full-text copy for screen readers, focus handling, Escape/tap-outside/button dismiss.
  - Queue it at startup, after `syncCalendar()` changes the day, and after New Day, gated on `S.notifDay`.
  - Verify: shows once per day; not again after reload; New Day shows it; Sound off is silent; reduced motion prints the text at once.
  - _Requirements: R2.1–R2.9_

- [x] 6. Daily Protocol quest window
  - Extend `cardInner('D')` (shadow branch only) with per-module `Name [done/target]` lines (names from `SHORT`) and the penalty block.
  - Add the one-per-second countdown (`#midCd`), started and stopped by view and page visibility; call `syncCalendar()` at zero.
  - Replace the penalty block with a cleared line when the quest is cleared.
  - Verify: counts update as quests are ticked; no card re-render per second; timer stops on other tabs.
  - _Requirements: R3.1–R3.8, N3_

- [x] 7. Status Window
  - Rewrite `renderAscent()`'s stats card: Level, Title, Energy bar, Mana bar, free points, FLX/STR/BAL rows with `+` buttons.
  - Update `renderTop()` to use `statVal()`.
  - Add CSS for the new rows and `.plus` buttons (44 px).
  - Verify: values match the formulas; Mob Mode renders plainly.
  - _Requirements: R4.1–R4.6, R5.4, R5.9_

- [x] 8. Stat point spending
  - Add the delegated `[data-spend]` handler; disable buttons at zero points; restore focus after render.
  - Verify: points persist after reload; spending cannot go below zero.
  - _Requirements: R5.1–R5.7_

- [x] 9. Level-up detection and pop-up
  - Add `checkLevel()` at the end of `checkRanks()`.
  - Add `#lvl` markup, flash and ring CSS, static fallbacks for reduced motion and Lite, chime, queueing.
  - Verify: Complete all triggers a pop-up once; un-tick and re-tick grants nothing; multi-level jump shows one pop-up; existing save shows no pop-up on load.
  - _Requirements: R5.2, R5.8, R6.1–R6.7_

- [x] 10. Penalty Zone
  - Set `S.pen` in `startDay()`; add `zone-penalty` class handling in `applyMode()`; make `shadow()` return true while the penalty is pending.
  - Add the red theme CSS; add `#penCard` with squats checkbox and 30 s plank countdown; `checkPenalty()`.
  - Verify: Day 1 → New Day without clearing shows the penalty; completing both items restores the theme; reload keeps it; clearing the previous day gives no penalty; hidden page pauses the plank.
  - _Requirements: R7.1–R7.9_

- [x] 11. Final check
  - Walk through the demo flow: first open → notification → Complete all → Awakening → level-up → Status Window → spend points → New Day ×2 → Penalty Zone → clear it.
  - Check Lite on, Sound off and reduced motion on each pop-up.
  - Search the file for franchise names or quotes.
  - Check the console for errors and that `index.html` has no external assets beyond the existing Google Fonts link.
  - _Requirements: N1, N2, N4, N5_

- [x] 12. Spec upkeep (steering: `structure.md`)
  - Add a "Revision 6" note to `shadow-garden-secret-protocol/design.md` and tasks 14 and 15 to its `tasks.md`.
  - Update the README feature list.
  - _Requirements: N5_
