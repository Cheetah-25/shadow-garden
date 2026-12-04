# Requirements: System Window UI

## Introduction

Shadow Garden: Secret Protocol already has a Shadow Mode (`html.mode-shadow`) that turns on after all 17 quests are cleared or when Preview is used. This feature makes Shadow Mode look like an anime-style "System" interface: glass quest windows, notifications, a status window, stat points, level-up and a penalty state.

All work stays in the single file `index.html`. It uses vanilla JS and inline CSS/SVG, with no external assets, libraries or images. All text, visuals and sounds are original. They must not use franchise names, logos, character names or quotes.

The feature follows the repo steering files (`product.md`, `tech.md`, `structure.md`). Section "Steering constraints" at the end lists how.

## Glossary

- **System window**: a card styled as a translucent navy glass panel with a glowing cyan border.
- **Level**: `floor(S.mana / 150) + 1`. Total mana is `S.mana`. The 150 divisor matches the existing per-stat level step.
- **Stat points**: a spendable currency, 3 per level gained.
- **Penalty Zone**: a red theme shown after a missed day, until a catch-up quest is done.
- **Lite effects**: the existing `S.lite` setting (`html.lite`).
- **Game day**: `S.day`. It advances at the real midnight rollover (`syncCalendar`) or with the New Day button.

## Requirements

### R1. System window styling

**User story:** As a user in Shadow Mode, I want every card to look like a System window, so that the interface feels like a game screen.

1. WHILE Shadow Mode is active, every `.card` and the `.modal-card` SHALL render with a translucent navy background, a 1px glowing cyan border and a soft cyan outer glow.
2. WHILE Shadow Mode is active, those cards SHALL show corner brackets on all four corners and a faint horizontal scan-line overlay.
3. WHILE Shadow Mode is active and Lite effects is off, those cards SHALL apply a `backdrop-filter` blur. The carousel cards (`.qc`) are excluded, because they sit in a horizontally scrolling container and a blur would repaint on every scroll frame. They keep the glass fill without blur.
4. WHILE Lite effects is on, the system SHALL NOT apply any `backdrop-filter`. It SHALL also hide the scan-line overlay and keep a solid, readable background.
5. WHILE Shadow Mode is active, list rows (`.q`, `.ladder li`, `.hist li`) SHALL get the glass fill and cyan border but no brackets or scan-lines.
6. WHILE Shadow Mode is off, card appearance SHALL be unchanged.
7. Overlays on the card (scan-lines, brackets) SHALL NOT intercept pointer events and SHALL NOT reduce text contrast below WCAG AA (4.5:1 for body text).
8. Scan-lines SHALL be static, with no animation.

### R2. Daily Quest notification

**User story:** As a user, I want a pop-up when I first open the app each day, so that I know today's quest.

1. WHEN the app is opened and `S.notifDay !== S.day`, the system SHALL show a `[NOTIFICATION]` pop-up announcing the Daily Quest, then set `S.notifDay = S.day` and save.
2. The pop-up SHALL type its body text one character at a time (typewriter) and SHALL show the day number and the quest goal (exercise count and module count, read from `EX` and `MODS`, not hard-coded).
3. WHEN the pop-up opens and Sound is on, the system SHALL play a short synthesized chime (Web Audio, no audio files). IF the browser blocks audio until a user gesture, the chime SHALL play on the first tap or key press while the pop-up is open.
4. WHEN Sound is off, the system SHALL play no chime.
5. WHEN `prefers-reduced-motion: reduce` is set, the system SHALL show the full text immediately, with no typewriter and no animation.
6. The pop-up SHALL be dismissible by a button, by tapping outside it, and by Escape. WHILE the typewriter is still running, the button and tapping outside SHALL first show the full text, and the next press closes. Escape SHALL close at once.
7. The pop-up SHALL be a labelled dialog. Its full text SHALL be available to screen readers at once, not character by character. Focus SHALL move to the dismiss button and return afterwards.
8. IF another overlay (Awakening, rank-up, level-up) is showing, the notification SHALL wait in a queue and show after it closes.
9. The pop-up SHALL appear in both Mob and Shadow mode, with self-contained System styling.

### R3. Daily Protocol quest window

**User story:** As a user, I want the Daily Protocol card to read as a quest log, so that I can see my goals and the penalty clock.

1. WHILE Shadow Mode is active, the Daily Protocol card (carousel card `D`) SHALL list one line per module in the form `Name [done/target]`, for example `Flexibility [2/4]`. The names SHALL come from `SHORT` (`Flexibility`, `Splits`, `Strength`). Done counts and targets SHALL come from `cardData()` at render time.
2. A line SHALL be marked complete when `done === target`.
3. The card SHALL show a red penalty warning that states the penalty applies if the quest is not cleared, with a live countdown to the next local midnight in `HH:MM:SS`.
4. The countdown SHALL update once per second only while the Home view is visible and the page is visible, and SHALL stop its timer otherwise.
5. WHEN the countdown reaches zero, the system SHALL run the calendar sync so the new day starts without a reload.
6. WHEN the daily quest is already cleared, the penalty warning SHALL be replaced with a "quest cleared" line.
7. The countdown SHALL update in place and SHALL NOT re-render the card each second. It SHALL NOT be announced by a live region each second.
8. WHILE Shadow Mode is off, the card SHALL be unchanged.

### R4. Status Window (Ascent tab)

**User story:** As a user, I want a status screen, so that I can see my level and attributes at a glance.

1. The Ascent tab SHALL show a Status Window card at the top, replacing the current stats card content.
2. It SHALL show: **Level** (derived from `S.mana`), **Title** (the current rank name and grade from `curRank()`), an **Energy** bar, a **Mana** bar and the FLX, STR and BAL stats.
3. The **Mana** bar SHALL show progress inside the current level, as `S.mana mod 150` out of 150, with a numeric label.
4. The **Energy** bar SHALL show today's progress as completed exercises out of total exercises, with a numeric label.
5. Each stat value SHALL equal the stat's existing base level (`floor(xp/150)+1`) plus its allocated points. The header stat row SHALL show the same values.
6. The Status Window SHALL show the number of unspent stat points.

### R5. Stat points

**User story:** As a user, I want to spend points on stats, so that levelling up feels rewarding.

1. Each level gained SHALL grant 3 stat points.
2. Points SHALL be granted once per level. Un-checking a quest and re-checking it SHALL NOT grant points again. The system SHALL track the highest level reached (`S.hiLevel`) to enforce this.
3. Available points SHALL equal `3 × (S.hiLevel − 1) − (FLX + STR + BAL allocated)`.
4. WHEN points are available, the Status Window SHALL show a `+` button next to each of FLX, STR and BAL. WHEN none are available, the buttons SHALL be disabled.
5. WHEN a `+` button is pressed, the system SHALL add 1 to that stat's allocation, reduce available points by 1 and save to `localStorage`.
6. Spent points SHALL NOT be refunded if the mana total later falls.
7. Allocations and `S.hiLevel` SHALL persist across reloads in the existing `shadowGarden.v1` key.
8. For saves that exist before this feature, the system SHALL set `S.hiLevel` to the current level at first load, so existing progress grants its points without a level-up pop-up.
9. Each `+` button SHALL be at least 44×44 px and have an accessible name such as "Spend a point on Strength".
10. "Erase all progress" SHALL reset allocations, `S.hiLevel`, `S.notifDay` and the penalty state.

### R6. LEVEL UP pop-up

**User story:** As a user, I want a clear celebration when I level up.

1. WHEN level rises above `S.hiLevel`, the system SHALL show a `LEVEL UP` pop-up with the new level and the points gained.
2. The pop-up SHALL include a brief full-screen flash and an expanding ring animation, built with CSS only.
3. WHEN several levels are gained at once, the system SHALL show a single pop-up for the highest level and the total points gained.
4. WHEN Sound is on, the system SHALL play a short rising chime. This SHALL honour R2.3 for blocked audio.
5. WHEN `prefers-reduced-motion: reduce` is set, the flash and ring SHALL NOT animate. The pop-up SHALL be static.
6. Lite effects SHALL remove glow and flash effects but SHALL keep the pop-up text and the ring as a plain outline.
7. The pop-up SHALL queue behind other overlays (see R2.8), including the existing rank-up modal, and SHALL be dismissible by button and Escape.

### R7. Penalty Zone

**User story:** As a user who missed yesterday, I want the interface to show a penalty state until I do a short catch-up quest.

1. WHEN a new game day starts and the previous day was not cleared (`S.day > 1` and `S.lastClearDay < S.day − 1`), the system SHALL set a pending penalty. The penalty SHALL survive reloads.
2. WHILE a penalty is pending, the app SHALL use a red Penalty Zone theme in place of the cyan and purple palette. The Penalty Zone SHALL use the System window look from R1 whether Shadow Mode is otherwise on or off.
3. WHILE a penalty is pending, the Home view SHALL show a catch-up quest window with two items: **20 squats** (a checkbox the user ticks after doing them) and **30 s plank** (a 30-second countdown the user starts).
4. WHEN the plank countdown ends, the system SHALL mark the plank done and, if Sound is on, play the existing end-of-timer beep.
5. WHEN both items are done, the system SHALL clear the penalty, restore the normal theme, and show a toast. Clearing SHALL NOT grant mana.
6. A pending penalty SHALL NOT block access to any tab or feature.
7. IF a second day is missed while a penalty is pending, the penalty SHALL stay as a single pending penalty. Penalties SHALL NOT stack.
8. The plank countdown SHALL pause or stop when the page is hidden, and SHALL NOT keep the screen awake after it ends.
9. A penalty SHALL NOT be set on the first day, or when the previous day was cleared.

## Non-functional requirements

- **N1. Single file.** All changes are inside `index.html`. No new files, libraries, fonts, images or audio files.
- **N2. Original content.** No franchise names, logos or quotes. Reuse generic terms only: "System", "Daily Quest", "Level Up", "Penalty Zone".
- **N3. Performance.** No continuous animation besides the countdown tick. No `setInterval` runs while its view is hidden. Lite effects stays cheap.
- **N4. Accessibility.** Focus-visible styles, dialog roles, 44 px targets and reduced-motion support apply to all new UI.
- **N5. Compatibility.** Existing behaviour stays unchanged when none of the new states apply: timers, chat, ranks, awakening overlay, history and settings.
- **N6. Storage.** New state goes into the existing `S` object and `shadowGarden.v1` key, with safe defaults for older saves. Writes go through `save()`/`saveNow()`, which already wrap `localStorage` in try/catch.

## Steering constraints

| Steering rule | How this feature complies |
|---|---|
| `tech.md`: one self-contained `index.html`, no build step, no external images | N1. No new external requests. |
| `tech.md`: progress in `shadowGarden.v1` via `save()`, storage calls in try/catch | N6. No direct `localStorage` calls are added. |
| `tech.md`: `render()` redraws only the visible tab | The Status Window is drawn by `renderAscent()`, the quest window by `renderHome()`. Hidden tabs are never rebuilt. |
| `tech.md`: timers run only while needed | The midnight clock and the plank countdown each use one interval that exists only while its view is visible or running (R3.4, R7.8, N3). |
| `tech.md`: `html.mode-mob` / `html.mode-shadow` hold the colour tokens; mode copy uses `.m` / `.s` spans | Glass, brackets and quest window use the existing variables. Shadow-only copy sits in `.s` spans. The pop-ups are the one exception (R2.9): they carry their own System styling. |
| `tech.md`: Lite effects, `prefers-reduced-motion`, 44 px targets, visible focus | R1.4, R2.5, R6.5, R6.6, N4. |
| `product.md`: shadow copy in square brackets, e.g. "[Daily Quest]" | Pop-up and window headings use `[ NOTIFICATION ]`, `[ DAILY QUEST ]`, `[ PENALTY ZONE ]`. |
| `product.md`: Mob Mode stays understated | Mob Mode cards are unchanged (R1.6). The only Mob Mode additions are the Daily Quest notification and the Status Window numbers. |
| `structure.md`: script order DATA → STATE → LOGIC → RENDER → FX → EVENTS → CHAT | Placement is listed in `design.md`, section 0. |
| `structure.md`: update the main spec when behaviour changes | A revision note and tasks are added to `shadow-garden-secret-protocol`. |

