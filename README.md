# Shadow Garden: Secret Protocol

*Kiroween · Costume Contest category*

By day it's a forgettable "Background Mob" stretching checklist. Clear every daily quest and the UI goes through a **Shadow Awakening**: it sheds its costume and becomes a dark-fantasy RPG system interface with ranks, stats, streaks and a Guild.

**Live demo:** _add your GitHub Pages / Netlify URL here_ · **Video (< 3 min):** _add link_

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

## Demo script (for judges)
1. Settings → **Complete all quests** → watch the Awakening.
2. Press **New Day** several times, completing all quests each day. Ranks unlock on days 1, 2, 4 and 7.
3. Routines → start a hold timer. It switches sides by itself.

## How Kiro was used
_Write this from your own Kiro sessions, with screenshots:_
- **Specs:** `.kiro/specs/shadow-garden-secret-protocol/` (requirements → design → tasks). Which tasks did you run through Kiro's spec workflow?
- **Steering:** `.kiro/steering/` (product, tech, structure). What did they change in Kiro's output?
- **Agent hooks:** _e.g. a hook that updates tasks.md or checks file size when index.html is saved._
- **MCP:** _e.g. a browser/Playwright MCP to screenshot both themes._
- **Vibe coding:** _which features came from conversation with Kiro._

## License
MIT. See `LICENSE`.
