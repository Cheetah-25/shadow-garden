# Implementation Plan: Mana Armory

All tasks edit `index.html` only (plus the spec docs in task 10). Built after `system-window-ui`. Code placement follows `design.md` section 0. After every task the page must still load with no console errors. Verify by hand in a browser: Settings → Complete all, New Day and Preview Awakening reach each state, and DevTools → Application → Local Storage shows saved fields. No automated tests are added.

- [x] 1. State and migration
  - Add `spent`, `owned`, `costume`, `credited:null` to `defaults()`; merge nothing nested in the loader beyond plain data.
  - Extend `fixState()` (unknown ids dropped, `spent` clamped to `[0, mana]`, invalid costume reset, `credited` seeded from done exercises). Do not call helpers from the loader.
  - Add `wallet()`; reset `S.credited` in `startDay()`.
  - Verify: an old save loads with no errors and wallet equals lifetime mana; Erase resets all fields.
  - _Requirements: R1.2, R1.3, R1.6, R1.9, R4.1–R4.3_

- [x] 2. Credit-once mana
  - Change `award()` so mana is credited once per exercise per day and never subtracted. Keep stat XP and `dayXp` behaviour.
  - Adjust the toast wording for already-credited and un-tick.
  - Verify: tick, un-tick, re-tick leaves mana the same after the first tick; Complete all still pays once; clear bonus still pays once; rank-up still triggers.
  - _Requirements: R1.1, R1.4, R1.5, R1.7_

- [x] 3. Costume table and CSS variable hooks
  - Add the `COS` constant with four costumes, all with the same variable keys.
  - Reuse the `--t1` to `--t4` body-gradient variables added by `system-window-ui`.
  - Verify: Shadow Mode with no costume looks identical to before.
  - _Requirements: R2.2, R3.6, N2, N5_

- [x] 4. Apply costume in Shadow Mode only
  - Add `applyCostume()` and call it at the end of `applyMode()`; skip when Shadow Mode is off or a penalty is active.
  - Verify: equip each costume, toggle Preview, and check `<html>` inline style appears and disappears; Mob Mode is unchanged.
  - _Requirements: R3.5–R3.9_

- [x] 5. Armory markup, styles and previews
  - Add `#armory` to `#v-ascent`, `renderArmory()`, `.arm` CSS and the four original SVG previews.
  - Show wallet and lifetime mana as separate labelled values.
  - Verify: the section sits between the stats card and the ladder; looks right in Mob and Shadow Mode; previews show their own colours.
  - _Requirements: R1.8, R2.1–R2.7_

- [x] 6. Buy and equip flow
  - Add the delegated handler, two-tap arming with a 3.5 s timeout and toast, `buy()` with re-checks and `saveNow()`, `equip()`, and focus restoration.
  - Verify: first tap arms, second tap buys; timeout reverts; cannot buy when short of mana; Golden Eclipse needs S-Rank and 1000 mana; buying doesn't equip; owned state survives reload; rank doesn't change after buying.
  - _Requirements: R2.4–R2.6, R3.1–R3.5, R3.9, R3.10_

- [x] 7. Ember and frost overlays
  - Add `#fx`, `syncOverlay()`, the ember and frost CSS, and the page-hidden pause.
  - Respect Lite, reduced motion, Penalty Zone and the 18-particle cap.
  - Verify: embers appear only with Crimson Moon in Shadow Mode; Lite hides both immediately when toggled; reduced motion hides embers and makes the frost vignette static; taps pass through; tab bar and dialogs stay above.
  - _Requirements: R6.1–R6.8, N4_

- [x] 8. Chat badge colour
  - Send `col` with messages and presence (omit for Abyssal Purple); validate with the hex regex in `msgNode` and `renderPeers`; update presence on equip.
  - Verify: with the chat unavailable locally, check the message object and the colour fallback in the console; old messages without `col` render as before.
  - _Requirements: R5.1–R5.6, N5_

- [x] 9. Final check
  - Walk through: new save → earn mana → buy Crimson Moon → equip → Preview Awakening → toggle Lite → toggle reduced motion → reload.
  - Confirm that Mob Mode never shows costume colours and that lifetime mana never decreases.
  - Search for franchise names or quotes; check the console for errors; confirm no new external assets.
  - _Requirements: N1–N5_

- [x] 10. Spec upkeep (steering: `structure.md`)
  - Add a "Revision 7" note to `shadow-garden-secret-protocol/design.md` and a pointer in its `requirements.md` (un-ticking no longer subtracts mana).
  - Update the README feature list.
  - _Requirements: R1.5, N3_
