# Shadow Garden: Secret Protocol

*Kiroween · Costume Contest category*

By day it's a forgettable "Background Mob" stretching checklist. Clear every daily quest and the UI goes through a **Shadow Awakening**: it sheds its costume and becomes a dark-fantasy RPG system interface with ranks, stats, streaks and a Guild.

**Live demo:** https://cheetah-25.github.io/shadow-garden/ · **Video (< 3 min):** _add link_

## Features
- **Dual-identity UI.** Mob Mode (plain, pastel) ↔ Shadow Mode (obsidian `#0a0a0f`, neon purple, crimson, cyan HUD lines), with an animated "I am… ATOMIC." transformation.
- **Three training modules, 17 quests.**
  - Shadow Flexibility & Mobility, with hold timers.
  - Middle Split Mastery: 9 steps from upright split to pancake split, with breath timers that cue inhale and exhale.
  - Mob-to-Master Calisthenics, with set buttons and plank timers.
- **Hands-free flow.** Auto "switch sides" and rest countdowns, a jump to the next exercise, screen wake lock while a timer runs, and vibration plus sound when a hold ends.
- **RPG system.** Flexibility, Strength and Balance levels; Shadow Mana XP; ranks E → C → B → A → S (Mob Character → Shadow Sovereign); streaks; a day-by-day history; a "New Day" button for demos.
- **Guild chat.** Live shared chat with who's online, a typing indicator and a share-progress button. This only works when the app is hosted as a claude.ai artifact.
- **System windows.** In Shadow Mode every card is a translucent navy glass window with a cyan glow, corner brackets and faint scan-lines (blur is off in Lite effects). A typewriter `[ NOTIFICATION ]` announces the Daily Quest on the first open each day, the Daily Protocol card lists each module as `Name [done/target]` with a live countdown to midnight, and a LEVEL UP pop-up flashes when mana crosses a level.
- **Status Window and stat points.** The Ascent tab shows Level (from total mana), Title (rank), Energy and Mana bars and the FLX / STR / BAL stats. Each level gives 3 points to spend with the `+` buttons.
- **Penalty Zone.** Miss a day and the app opens in a red theme until a short catch-up quest (20 squats and a 30 s plank) is done.
- **Mana Armory.** Mana is split into lifetime mana (drives rank and level, never decreases; each exercise pays once per day) and a spendable wallet. The Ascent tab's Shadow Armory sells four original UI costumes with SVG previews: Abyssal Purple (free), Crimson Moon (300, ember overlay), Frost Monarch (600, frost vignette) and Golden Eclipse (1000, needs S-Rank). Buying takes two taps. The equipped costume recolours Shadow Mode only and sets your chat badge colour. Embers and frost respect Lite effects and reduced motion.
- **Self-contained.** Custom inline SVG poses and rank badges, no external images, progress saved in `localStorage`, works offline.

## Run it
Open `index.html` in any modern browser, or serve the folder with any static host. No build step.

## Install it on your phone
The live demo is an installable app (PWA): an icon on your home screen, full-screen launch and offline support.
- **iPhone (Safari):** open the live demo → **Share** → **Add to Home Screen**.
- **Android (Chrome):** open the live demo → **⋮** menu → **Install app** (or **Add to Home screen**).

## Demo script (for judges)
1. Settings → **Complete all quests** → watch the Awakening.
2. Press **New Day** several times, completing all quests each day. Ranks unlock on days 1, 2, 4 and 7.
3. Routines → start a hold timer. It switches sides by itself.
4. Ascent → spend stat points, then buy a costume in the Shadow Armory with mana.
5. Press New Day twice without clearing to see the Penalty Zone.

## How Kiro was used
- **Steering.** `.kiro/steering/` (`product.md`, `tech.md`, `structure.md`) sets the rules: a single dependency-free HTML file, saving through `save()`, rendering only the visible tab, Mob/Shadow copy pairs, and specs kept under `.kiro/specs/`. Kiro read them and moved its new specs into the repo by itself.
- **Specs.** Kiro wrote two new specs, each with `requirements.md`, `design.md` and `tasks.md`:
  - `system-window-ui`: glass System windows, the [NOTIFICATION] Daily Quest pop-up, the quest window with counters, a Status Window with stat points, the LEVEL UP pop-up and the Penalty Zone.
  - `mana-armory`: lifetime mana vs. a spendable wallet, and the Shadow Armory costumes.

  Before building, it checked both specs against the real `index.html` and the original spec, then added Revision 6 and 7 notes and tasks 14 and 15 to `shadow-garden-secret-protocol`.
- **Kiro improved the design.** Kiro made these calls itself:
  - It found that the code loading saved progress runs before the helper functions exist. Calling a helper from there would have wiped saves, so it moved the fix-ups into a new `fixState()`.
  - It made lifetime mana never decrease, and each exercise pay once per day, so un-ticking can't be used to farm or lose mana.
  - It queued the new pop-ups behind the rank-up window.
  - It left the scrolling carousel cards without a blur, which keeps scrolling smooth.
- **Autonomous agent run.** In Autonomous mode Kiro implemented both specs in about 15 minutes. It checked the page in headless Chromium after each step, then committed and pushed each piece separately:
  - `cf6cc12`: specs
  - `8ae0ccf`: system-window-ui
  - `0271df6`: mana-armory
- **Spec-driven history.** The original spec (requirements → design → tasks, revisions 1–7) documents every feature and decision from the first prototype to the Guild chat and the Armory.

## License
MIT. See `LICENSE`.
