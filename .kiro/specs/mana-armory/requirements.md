# Requirements: Mana Armory

## Introduction

Mana currently does two jobs: it sets rank and it would be the natural thing to spend. This feature separates them. **Lifetime mana** keeps driving rank and level and never decreases. **Spendable mana** (the wallet) is what the player spends in a new **Shadow Armory** on the Ascent tab to unlock UI costumes. An equipped costume recolours Shadow Mode and its colour becomes the player's chat badge colour.

All work stays in `index.html`: vanilla JS, inline CSS and SVG, no external assets. All names, text and art are original.

This spec builds on the existing `shadow-garden-secret-protocol` spec and on `system-window-ui`, which is implemented first. Where they interact, the notes say so. It follows the repo steering files (`product.md`, `tech.md`, `structure.md`); see "Steering constraints" at the end.

## Glossary

- **Lifetime mana**: the existing `S.mana`. It only ever increases. It drives rank (`checkRanks`) and, with `system-window-ui`, level.
- **Spent mana**: new `S.spent`, the total mana spent in the Armory.
- **Wallet**: `S.mana − S.spent`. It is derived, never stored, so it cannot drift from lifetime mana.
- **Costume**: a named set of CSS variables plus an optional overlay, applied to `<html>` in Shadow Mode.
- **Equipped costume**: `S.costume`, the id of the costume currently applied.
- **S-Rank**: the `sovereign` rank (`S.unlocked.includes('sovereign')`).

## Requirements

### R1. Lifetime mana and wallet

**User story:** As a player, I want spending mana to leave my rank untouched, so that I can buy costumes without losing progress.

1. Lifetime mana (`S.mana`) SHALL NOT decrease from any action, including un-ticking an exercise, spending in the Armory, or New Day.
2. Wallet SHALL equal `S.mana − S.spent` and SHALL never be negative.
3. WHEN an existing save has no `S.spent`, the system SHALL treat it as `0`, so the wallet equals lifetime mana.
4. Rank, rank progress, the rank list and the rank-up modal SHALL use lifetime mana only.
5. Mana from an exercise SHALL be credited at most once per exercise per game day. Un-ticking and re-ticking the same exercise on the same day SHALL NOT change lifetime mana or the wallet. This replaces the current rule where un-ticking subtracts mana.
6. WHEN an existing save loads mid-day, exercises already done SHALL count as credited for that day.
7. The streak and daily clear bonus SHALL add to lifetime mana, and so to the wallet, once per day as they do now.
8. The UI SHALL show lifetime mana and the wallet as separate, labelled values wherever mana is shown as a number (Armory header, Status Window if present). The header "MNA" stat SHALL show lifetime mana.
9. "Erase all progress" SHALL reset `S.spent`, owned costumes and the equipped costume.

### R2. Shadow Armory section

**User story:** As a player, I want a shop for costumes, so that I have something to spend mana on.

1. The Ascent tab SHALL show a "Shadow Armory" section between the stats card and the rank ladder.
2. The section SHALL show the wallet balance and a list of exactly four costumes:

   | Costume | Cost | Condition | Extra |
   |---|---|---|---|
   | Abyssal Purple | free | default, always owned | none |
   | Crimson Moon | 300 | none | ember particle overlay |
   | Frost Monarch | 600 | none | frost vignette overlay |
   | Golden Eclipse | 1000 | S-Rank required | none |

3. Each costume SHALL show its name, cost, a short original description and an original inline SVG preview drawn in that costume's own colours.
4. Each costume SHALL show one state: **Owned** with an Equip button, **Equipped**, **Buy** with its cost, or **Locked** with the reason.
5. WHEN the wallet is below a costume's cost, its Buy button SHALL be disabled and SHALL show how much mana is missing.
6. WHEN S-Rank is not reached, Golden Eclipse SHALL be disabled and SHALL say "Requires S-Rank". Reaching S-Rank alone SHALL NOT unlock it. The player must still pay.
7. The section SHALL be readable and usable in Mob Mode, with plain styling. Previews use costume colours in both modes. The heading and shop copy use the `.m` / `.s` pattern: plain words in Mob Mode ("Themes"), System words in Shadow Mode ("Shadow Armory"). Costume names are the same in both modes.

### R3. Buying and equipping

**User story:** As a player, I want to confirm purchases, so that I don't spend mana by accident.

1. Buying SHALL need two taps. The first tap SHALL change the button to "Confirm −N mana" and announce it with a toast. The second tap within 3.5 seconds SHALL complete the purchase. IF no second tap comes, the button SHALL revert.
2. On the second tap the system SHALL re-check cost, wallet and S-Rank requirement, then add the cost to `S.spent`, add the costume to `S.owned`, save immediately and re-render. IF a check fails, nothing SHALL change and a toast SHALL explain why.
3. A purchase SHALL be permanent. Owned costumes SHALL NOT be re-bought or refunded.
4. Buying SHALL NOT equip automatically.
5. WHEN the player presses Equip, the system SHALL set `S.costume`, save and apply the costume.
6. WHILE Shadow Mode is active, an equipped costume SHALL be applied as CSS custom properties on `document.documentElement`. WHILE Shadow Mode is off, no costume variables SHALL be set and Mob Mode SHALL look exactly as it does today.
7. WHEN Shadow Mode turns on or off (awakening, preview, new day), the costume SHALL be applied or removed with the existing colour transition.
8. WHILE the Penalty Zone from `system-window-ui` is active, costume variables and overlays SHALL NOT be applied, so the red theme wins.
9. Equipping in Mob Mode SHALL be allowed, with a note that the costume shows in Shadow Mode.
10. All buttons SHALL be at least 44 px high, have names that include the costume, and show a focus ring. The equipped costume SHALL be marked with `aria-pressed="true"`.

### R4. Persistence and validation

1. `S.owned` (array of ids), `S.spent` (number) and `S.costume` (id) SHALL be saved in the existing `shadowGarden.v1` key.
2. On load, the system SHALL drop unknown ids from `S.owned`, always include `abyssal`, coerce `S.spent` to a number in `[0, S.mana]`, and reset `S.costume` to `abyssal` if it is unknown or not owned.
3. Missing fields in old saves SHALL fall back to safe defaults with no console errors.

### R5. Chat badge colour

**User story:** As a player, I want my costume colour on my chat badge, so that others see what I equipped.

1. WHEN a chat message is sent, the message document SHALL include `col`, the accent colour of the equipped costume as a `#rrggbb` string.
2. WHEN Abyssal Purple (the default) is equipped, `col` SHALL be omitted, and the badge SHALL keep its current rank colour.
3. WHEN rendering a message, the system SHALL use `col` as the badge and name colour only if it matches `^#[0-9a-fA-F]{6}$`. Otherwise it SHALL fall back to the rank colour. Old messages without `col` SHALL render as before.
4. The online-user chip SHALL use the same colour, sent through presence as `col` and validated the same way.
5. The chat colour SHALL follow the equipped costume in both modes. It SHALL NOT be affected by the Penalty Zone.
6. Changing the equipped costume SHALL update presence.

### R6. Overlays, Lite effects and reduced motion

**User story:** As a player on a slow phone or with motion sensitivity, I want effects that I can turn off.

1. The ember overlay (Crimson Moon) SHALL be a fixed, full-screen layer of small drifting dots made from CSS-animated elements, and SHALL ignore pointer events and sit below dialogs and the tab bar.
2. The frost overlay (Frost Monarch) SHALL be a fixed, full-screen vignette with icy edges, and SHALL ignore pointer events.
3. Overlays SHALL render only while Shadow Mode is on, a costume with an overlay is equipped, and the Penalty Zone is not active.
4. WHEN Lite effects is on, both overlays SHALL NOT render. Costume colours SHALL still apply.
5. WHEN `prefers-reduced-motion: reduce` is set, the ember overlay SHALL NOT render, and the frost vignette SHALL show as a static layer with no shimmer.
6. The overlays SHALL NOT lower text contrast below WCAG AA and SHALL cap particle count at 18.
7. Overlay animations SHALL be paused while the page is hidden.
8. Toggling Lite effects SHALL add or remove overlays immediately.

## Non-functional requirements

- **N1. Single file.** No new files, libraries, fonts, images or audio.
- **N2. Original content.** Costume names, art and copy must not use franchise names, logos or quotes.
- **N3. Compatibility.** Ranks, quests, chat, timers and the Awakening overlay keep working. Mob Mode is visually unchanged.
- **N4. Performance.** Overlay layers use `transform` and `opacity` only, and add no JS animation loop.
- **N5. Safety.** Remote data (`col`) is validated before use. Costume CSS values come from a constant table, never from saves or chat. Chat text and names still go in through `textContent` only.
- **N6. Storage.** New state uses the existing `S` object and `shadowGarden.v1` key through `save()`/`saveNow()`. A purchase uses `saveNow()` so it survives an immediate tab close. No direct `localStorage` calls.

## Steering constraints

| Steering rule | How this feature complies |
|---|---|
| `tech.md`: single `index.html`, no external images | N1. Previews are inline SVG; overlays are CSS. |
| `tech.md`: `render()` redraws only the visible tab | The Armory is drawn inside `renderAscent()`. The overlay layer is only touched by `applyMode()` and a changed-state check. |
| `tech.md`: tokens live on `html.mode-*` | Costumes override those tokens inline on `<html>`, in Shadow Mode only. |
| `tech.md`: `.m` / `.s` copy pattern | R2.7. |
| `tech.md`: chat text via `textContent` | N5. |
| `tech.md`: Lite effects, reduced motion, 44 px targets | R3.10, R6. |
| `product.md`: Mob Mode stays plain | R3.6. Mob Mode shows the Armory list in plain style and no costume colours. |
| `structure.md`: script order and spec upkeep | Placement in `design.md` section 0. A revision note and tasks go in `shadow-garden-secret-protocol`. The older requirement that un-ticking subtracts mana is superseded by R1.5, and the main `requirements.md` gets a pointer. |

