# Implementation Plan — Shadow Garden: Secret Protocol

- [x] 1. Scaffold the single-file app
  - Create `index.html` with viewport meta, title, Google Fonts link (Cinzel, Chakra Petch) and system fallbacks
  - Set up the layout grid, the `mode-mob` / `mode-shadow` token sets and the transition rules
  - _Requirements: 1.1, 1.3, 1.4, 10.1, 10.2_

- [x] 2. Define the static catalog
  - [x] 2.1 Write `EXERCISES` for Module A (4 holds), Module B (9 breath steps) and Module C (3 rep quests and 1 timed quest), with stat, xp, kind, amount and segments
    - _Requirements: 2.1, 3.1, 4.1_
  - [x] 2.2 Write `RANKS` with thresholds 0/400/900/1800/3200
    - _Requirements: 7.1_
  - [x] 2.3 Draw `POSES`: 17 minimalist stick-figure silhouettes as polyline data plus a head circle
    - _Requirements: 2.1, 3.1, 4.1_
  - [x] 2.4 Draw five rank badge SVGs (blank mob, hood, numbered sigil, seven-point star, sovereign crown)
    - _Requirements: 7.2_

- [x] 3. State and persistence
  - [x] 3.1 `defaults()`, `load()` with try/catch and key merging, `save()` after every mutation
    - _Requirements: 9.1, 9.2_
  - [x] 3.2 `syncCalendar()` advances `day` by the number of elapsed local calendar days on load
    - _Requirements: 8.4_

- [x] 4. Checklist logic
  - [x] 4.1 `setSeg(id, i, val)` and `toggleQuest(id)`, with XP deltas applied whenever the checked state flips
    - _Requirements: 5.1, 6.2_
  - [x] 4.2 Rep pips toggle single sets
    - _Requirements: 4.2_
  - [x] 4.3 `checkClear()` → streak update, clear bonus, awakening trigger (once per day)
    - _Requirements: 1.2, 1.7, 6.4, 8.1_

- [x] 5. Timer engine
  - [x] 5.1 Single active timer with drift-free 100 ms ticking; start/pause/resume; reset
    - _Requirements: 2.2, 5.2, 5.3_
  - [x] 5.2 Hold mode: mm:ss and a progress ring
    - _Requirements: 2.2, 4.3_
  - [x] 5.3 Breath mode: breath count, inhale/exhale cue, scaling ring, selectable pace 4/6/8 s
    - _Requirements: 3.2_
  - [x] 5.4 On finish: mark the segment, beep, auto-check the quest when all segments are done
    - _Requirements: 2.3, 2.4_

- [x] 6. RPG system panel
  - [x] 6.1 Stat bars (Flexibility, Strength, Balance) with level every 150 XP, plus Shadow Mana total
    - _Requirements: 6.1, 6.3_
  - [x] 6.2 Day, streak, best streak, today's completion meter
    - _Requirements: 8.5_
  - [x] 6.3 Current rank badge and progress to the next rank; rank ladder with locked ranks dimmed
    - _Requirements: 7.4_
  - [x] 6.4 Module B pancake progress bar with 9 step markers
    - _Requirements: 3.3_

- [x] 7. Theme and effects
  - [x] 7.1 Dual copy spans (`.m` / `.s`) across header, modules, buttons and panel
    - _Requirements: 1.1, 1.3_
  - [x] 7.2 Awakening overlay sequence (slash → "I AM… ATOMIC." → shockwave → rank), skippable, reduced-motion fallback
    - _Requirements: 1.2, 1.4_
  - [x] 7.3 Preview Awakening toggle
    - _Requirements: 1.5_
  - [x] 7.4 XP toasts and rank-up modal queue
    - _Requirements: 6.2, 7.3_

- [x] 8. Day controls
  - [x] 8.1 New Day / Reset Quests button: advance the day, clear quests, break the streak if missed, return to mob mode
    - _Requirements: 1.6, 8.2, 8.3_
  - [x] 8.2 Demo helper "Complete all quests" and two-tap "Erase all progress"
    - _Requirements: 9.3, 10.3_

- [x] 9. Responsive and accessibility pass
  - 360 px single column, sticky sidebar above 1000 px, 44 px targets, focus rings, `aria-pressed` and `aria-live` for timers and toasts
  - _Requirements: 5.4, 10.2_

- [x] 10. Verify
  - Run the demo script from design.md and check ranks unlock on days 1, 2, 4 and 7
  - Check behavior with storage disabled or corrupted
  - _Requirements: all_

- [x] 11. Guild chat
  - [x] 11.1 Declare `db` (chat rule), `user` (profile) and `room`
  - [x] 11.2 Chat tab: header with online list, message list, typing line, composer with share-progress button
  - [x] 11.3 Live subscription, send, delete own messages, editor clear and prune
  - [x] 11.4 Unread badge and new-message toast
  - [x] 11.5 Read-only and unavailable states; plain-text rendering
  - _Requirements: 11.1–11.10_

- [x] 12. Performance and flow pass
  - [x] 12.1 Render only the visible tab; build the carousel once and update it in place
  - [x] 12.2 Keyed chat list, in-place name refresh, pending-send state
  - [x] 12.3 Idle-free timer loop, wake lock, vibration
  - [x] 12.4 Auto-continue: switch sides, rest between sets, next exercise
  - [x] 12.5 Pose `<symbol>` sprite, delayed saving, Lite effects toggle
- [ ] 13. Submission
  - [ ] 13.1 Public repo with LICENSE visible; `.kiro/` committed (not in .gitignore)
  - [ ] 13.2 Deploy to a public static host (e.g. GitHub Pages) and add the URL to the README
  - [ ] 13.3 Record a demo video under 3 minutes
  - [ ] 13.4 Write the Kiro usage section from real Kiro sessions

- [x] 14. System Window UI
  - [x] 14.1 Glass system windows, brackets, scan-lines, blur and Lite fallbacks
  - [x] 14.2 Pop-up queue, typewriter, chime and the Daily Quest notification
  - [x] 14.3 Daily Protocol quest window with live midnight countdown
  - [x] 14.4 Status Window, stat points and the `+` spend buttons
  - [x] 14.5 LEVEL UP pop-up with flash and ring
  - [x] 14.6 Penalty Zone theme and catch-up quest
  - Details and requirement links: `.kiro/specs/system-window-ui/tasks.md`
  - _Requirements: see `system-window-ui/requirements.md` R1–R7_

- [x] 15. Mana Armory
  - [x] 15.1 Lifetime mana and wallet, credit-once mana, state migration
  - [x] 15.2 Costume table and costume variables in Shadow Mode
  - [x] 15.3 Shadow Armory section, previews, two-tap buy and equip
  - [x] 15.4 Ember and frost overlays with Lite and reduced-motion handling
  - [x] 15.5 Costume colour in chat badges and presence
  - Details and requirement links: `.kiro/specs/mana-armory/tasks.md`
  - _Requirements: see `mana-armory/requirements.md` R1–R6_

- [x] 16. Endless progression & breakthroughs
  - [x] 16.1 Ascension tiers beyond S-Rank in the header and rank bar; "There is no final rank" note on Ascent
  - [x] 16.2 Breakthrough catalog with generated milestones; silent backfill for existing saves
  - [x] 16.3 Breakthrough pop-up (combined list, shard burst, chime, vibration) in the pop-up queue
  - [x] 16.4 Breakthroughs card on Ascent with next targets and earned history
- [x] 17. History lists Day 1 first, with a newest-first toggle
- [x] 18. Installable mobile app (PWA): web manifest, home-screen icons, offline service worker (GitHub Pages only, not registered inside the claude.ai sandbox), iOS status-bar and safe-area handling
