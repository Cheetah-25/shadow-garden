# Design Document — Shadow Garden: Secret Protocol

## Overview

One self-contained `index.html`. All behavior comes from a single state object. Rendering is plain DOM string templates, plus targeted updates for the running timer. The theme is driven by one class on `<html>`: `mode-mob` or `mode-shadow`. Each piece of copy exists in two variants (`.m` = mob, `.s` = shadow). CSS shows the variant that matches the mode, so the same layout reads as either "boring stretch notes" or "secret system window".

```
┌───────────────── index.html ─────────────────┐
│ <style>   theme tokens · layout · animations │
│ <body>    header · system panel · modules ·  │
│           rank ladder · overlay · toasts     │
│ <script>  DATA → STATE → LOGIC → RENDER      │
└──────────────────────────────────────────────┘
```

## Architecture

| Layer | Responsibility |
|---|---|
| `DATA` | Static catalog: `MODULES`, `EXERCISES`, `RANKS`, `POSES` (SVG stroke data), `STATS` |
| `STATE` | `load()` / `save()` with try/catch around `localStorage`; `defaults()` |
| `LOGIC` | `setSeg`, `toggleQuest`, `award`, `checkClear`, `newDay`, `syncCalendar`, `rankFor`, timer engine |
| `RENDER` | `renderAll`, `renderPanel`, `renderModules`, `renderLadder`, `paintTimer` (hot path) |
| `FX` | `awaken()` overlay, `toast()`, `rankUp()`, `beep()` (WebAudio) |

## Data Model

```js
Exercise = {
  id: 'a1', mod: 'A', name, sk /* Sanskrit */, note,
  stat: 'flex' | 'str' | 'bal',
  xp: Number,
  kind: 'hold' | 'breath' | 'reps',
  amount: Number,            // seconds, breaths, or reps per segment
  segs: ['L','R'] | ['1','2','3'] | ['•'],
  pose: 'janu' | ...         // key into POSES
}

State = {
  v: 1,
  day: 1,                    // virtual training-day counter
  lastDate: 'YYYY-MM-DD',    // local calendar date last seen
  done: { [exId]: boolean[] },   // per-segment completion for today
  xp: { flex, str, bal },    // lifetime stat XP
  mana: Number,              // lifetime Shadow Mana (total XP)
  streak, best, lastClearDay,
  awakenedDay: Number|null,  // day on which awakening fired
  bonusDay: Number|null,     // day the clear bonus was paid
  unlocked: ['mob', ...],    // permanently unlocked rank ids
  preview: Boolean,
  pace: 6                    // seconds per breath
}
```

XP is applied as a delta whenever a quest's *checked* status flips. This makes uncheck/re-check symmetric and stops XP farming within a day.

### XP Table

| Module | Per quest | Quests | Day subtotal |
|---|---|---|---|
| A Flexibility | 30 | 4 | 120 |
| B Middle Split | 15 | 9 | 135 |
| C Calisthenics | 25 | 4 | 100 |
| Daily clear bonus | 100 + 10 × streak | — | ≈110–170 |

A perfect day is worth about 465 + 10·n Mana. Rank thresholds (400 / 900 / 1800 / 3200) give a rank-up on days 1, 2, 4 and 7 of a perfect streak. A full demo takes 7 "New Day" presses plus "Complete all".

### Ranks

| id | Name | Mana | Badge motif |
|---|---|---|---|
| mob | Mob Character | 0 | Blank face in a plain circle |
| initiate | Shadow Garden Initiate | 400 | Hooded cloak |
| numbers | Numbers | 900 | Hood with a numbered diamond sigil |
| seven | Seven Shadows | 1800 | Seven-pointed star |
| sovereign | Shadow Sovereign | 3200 | Crown over a slit eye and blade |

## Timer Engine

- One `active` object: `{ id, seg, total, left, kind, running }`. Only one timer exists at a time.
- A `setInterval` at 100 ms subtracts real elapsed time (`performance.now()` delta), so it stays accurate when the tab is throttled.
- **Hold:** `total = amount` seconds. The display shows `mm:ss` and an SVG ring whose `stroke-dashoffset` shows progress.
- **Breath:** `total = amount × pace`. Breath index = `floor(elapsed / pace) + 1`. The phase is *inhale* for the first half of each breath and *exhale* for the second. The ring scales between 0.82 and 1.0 with the phase.
- When the timer finishes: `setSeg(id, seg, true)` → `beep()`. The quest auto-checks when every segment is done.
- Clicking the timer button cycles idle → running → paused → running. A small ↺ button resets it.
- `paintTimer()` updates only the active button's text and ring, not the whole list.

## Theme System

- CSS custom properties on `:root.mode-mob` and `:root.mode-shadow`: `--bg, --panel, --ink, --mute, --line, --acc, --acc2, --glow, --font-d, --font-b`.
- `transition: background-color .9s, color .9s, border-color .9s, box-shadow .9s` on the body, panels, rows and buttons.
- Shadow-only decoration (rune grid background, corner brackets on system windows, glow, pulsing mana) uses `opacity` transitions, so it fades in.
- Dual copy: `<span class="m">Today's stretches</span><span class="s">Daily Quest: Secret Training</span>`.
- Fonts: Mob uses the system UI stack. Shadow uses **Cinzel** (display) and **Chakra Petch** (system numerals and labels) from Google Fonts, falling back to Georgia and system-ui.

## Awakening Sequence (`awaken(isPreview)`)

1. A full-screen overlay fades in to black (0–400 ms).
2. A crimson slash line sweeps across. Then "I AM…" appears, followed by "ATOMIC." with a purple shockwave ring (400–1900 ms).
3. The `mode-shadow` class is applied underneath while the overlay is still opaque.
4. "SHADOW AWAKENING — Rank: X" shows, then the overlay fades out (≈ 3 s total). The overlay can be clicked to skip.
5. Under reduced motion, the overlay shows a single static frame for 1.2 s.

## Rank-Up Flow

`award()` → `checkRanks()` compares `rankFor(mana)` against `unlocked`. Each newly reached rank is pushed and queued. Queued ranks are announced in a modal with the badge after any awakening overlay finishes.

## Day Logic

```
startDay():  done = {}; stop timer
             if lastClearDay < day - 1: streak = 0
newDay():    day += 1; startDay(); if !preview → mob mode
syncCalendar() on load: diff = daysBetween(lastDate, today)
             if diff > 0: day += diff; startDay()
clear():     if bonusDay != day:
               streak = (lastClearDay == day-1) ? streak+1 : 1
               best = max(best, streak); lastClearDay = day
               award mana 100 + 10*streak; bonusDay = day
             if awakenedDay != day: awakenedDay = day; awaken()
```

## Layout

- ≤ 1000 px: one column — header → controls → system panel → modules → ladder → footer.
- > 1000 px: `grid-template-columns: 360px minmax(0,1fr)`. The system panel and ladder are sticky on the left, modules on the right.
- Quest row: `[checkbox] [SVG pose 56px] [name / sanskrit / target / pips] [timer button + reset]`. Below 520 px the timer wraps under the text.

## SVG Icons

Poses are arrays of polylines plus a head circle in a 64×64 viewBox. They render with `stroke="currentColor"`, round caps and a ground line, so they take on the theme color. Rank badges are hand-built SVG groups. Nothing loads from outside.

## Error Handling

- `localStorage` read/write is wrapped in `try/catch`. Corrupt JSON falls back to `defaults()`, merged by key so older saves gain new fields.
- `AudioContext` is created on first user click. If that fails, the timer stays silent.
- No `alert`, `confirm` or `prompt`. Destructive erase uses a two-tap confirm button.

## Testing Strategy

- Manual demo script: Complete all → awakening → New Day ×6 with Complete all → verify ranks unlock on days 1, 2, 4 and 7 and the streak reaches 7.
- Edge cases: uncheck after awakening (stays shadow, XP removed), New Day without clearing (streak → 0), reload mid-timer (timer resets, segments kept), corrupted storage, 360 px width, keyboard-only use, reduced motion.

## Revision 2: Mobile RPG HUD Interface

The layout now copies the structure of a mobile fitness-RPG HUD. Both themes use it; Mob Mode shows it in plain gray and Shadow Mode in the glowing HUD skin.

- **Phone column:** max 480 px, centred on desktop, with a fixed bottom tab bar: Lift · Routines · Ascent · History · Settings. In Mob Mode the tabs read Today · List · Progress · Log · Settings.
- **Rank header:** a grade letter (E / C / B / A / S, one per rank), the rank title, a mana progress bar, and a chevron that expands the full ladder.
- **Stat row:** five icon stats — FLX, STR, BAL (levels), MNA (Shadow Mana) and STK (streak).
- **Quest card carousel:** a scroll-snap carousel with pager dots and arrow-key support. Cards: Daily Protocol, Flexibility Surge (A), Split Ascension (B), Iron Discipline (C). Each card shows a status icon (green check when cleared), a system message, a green progress bar, CURRENT / TARGET, and REWARD (EXP in gold, MANA in red).
- **Plan row:** a Current Plan card that opens Routines, and a Quest Log button with a badge counting the quests left.
- **START WORKOUT:** an indigo button that jumps to the next unfinished quest. It says CONTINUE once some quests are done and turns green with PROTOCOL CLEARED when all are done.
- **Routines tab:** module chips plus the exercise cards with timers. The next unfinished quest is highlighted.
- **Ascent tab:** a status window with stat bars, and the rank ladder with grades and badges.
- **History tab:** streak, best streak and cleared-day count, plus a per-day log. New state fields: `log[]`, `dayXp`, `tab`, `mod`, `sound`.
- **Shadow palette:** obsidian `#0a0a0f`, cyan HUD lines `#38bdf8`, purple `#8b5cf6`, crimson `#ef4444`, success green `#22c55e`, gold EXP `#f5b301`. Type is JetBrains Mono, with Cinzel for the rank grade.

## Revision 3: Colour System

- Each module has its own color, set through `--mc` on cards, chips, rows, timer rings, pose figures and pager dots. A = violet (`--cA`), B = cyan (`--cB`), C = orange (`--cC`), and the Daily Protocol = crimson-pink (`--cD`). Shadow Mode uses neon values; Mob Mode uses pastel versions of the same colors.
- Each stat has its own color: FLX violet, STR amber, BAL green, MNA blue, STK red. Stats show as tinted tiles, and the Ascent bars use the same colors.
- Each rank has its own color in the ladder and rank-up modal: Mob slate, Initiate green, Numbers cyan, Seven Shadows violet, Sovereign gold.
- START WORKOUT uses an indigo → purple → pink gradient, and a green gradient when the day is cleared. The rank letter uses gradient text, and the rank bar uses a cyan → violet → pink → gold gradient.
- Each tab has its own accent color: Lift pink, Routines cyan, Ascent violet, History orange, Settings gold.
- Green always means "done", whatever the module color.

## Revision 4: Guild Chat

- **Capabilities:** `db` with rule `{path:"chat", read:"view", write:"interact"}`, `user` with `scopes:["profile"]` (names resolved through `profiles(ids)`), and `room` (presence only: `{grade, typing}`).
- **Data:** `chat/<base36 time>-<rand>` = `{by, text, t, grade, rank}`. The thread subscribes to `orderBy('t','desc').limit(120)` with `onSnapshot`, with a 10 s "still connecting" note.
- **Permissions in the UI:** `user.can('data.write') === false`, or a write rejected with `invalid_argument`, makes the chat read-only. `canEdit()` shows the Delete button on every message plus Clear chat. Note that the store's rules cannot limit deleting to the author; the UI only offers Delete on your own messages.
- **Unread:** `S.chatSeen` (newest timestamp seen) is kept locally. The badge counts others' messages newer than it. A toast appears only for messages that arrive after the first load.
- **Safety:** all chat text and names go in with `textContent`. Grade and rank values are checked against known values before they are used for color.
- **Without the platform** (`window.claude` missing, e.g. a local file): the chat shows an explanation and everything else works offline as before.

## Revision 5: Performance & Workout Flow

- `render()` now redraws only the visible tab (`renderView`) plus the top bar and tab bar.
- The quest carousel is built once and its cards are updated in place, so the swipe position is never reset.
- The chat list is keyed by message id: new messages are inserted, deleted ones removed, existing nodes reused. Names update in place (`refreshNames`). Your own unconfirmed messages show "Sending…".
- The timer interval exists only while a timer runs. A screen wake lock is held while timing, and the phone vibrates when a hold ends.
- Auto-continue (Settings, on by default): a 5 s "switch sides" countdown between left and right, a 10 s rest between sets, and a scroll to the next unfinished exercise when one is done.
- Pose silhouettes are defined once as `<symbol>`s and reused with `<use>`.
- Saving waits 300 ms and is flushed on `pagehide` or when the page is hidden.
- The Lite effects toggle removes glows, filters and pulses. It starts on when `navigator.deviceMemory ≤ 2`. The tab bar's blur was replaced with an opaque background.
- Not done, on purpose: storing chat messages in one record per day. The store is last-writer-wins, so two people posting at the same moment would overwrite each other's messages.

## Revision 6: System Window UI

Full spec: `.kiro/specs/system-window-ui/`.

- **System windows.** In Shadow Mode every `.card` and the modal become translucent navy glass with a glowing cyan border, four-corner brackets (`::before`), faint scan-lines (`::after`) and a backdrop blur. The blur is skipped on the scrolling quest carousel and removed by Lite effects. The tab bar keeps its opaque background from Revision 5.
- **Daily Quest notification.** The first open of each game day shows a `[ NOTIFICATION ]` pop-up with typewriter text and a synthesized chime. It respects the Sound setting and `prefers-reduced-motion`, and waits in a pop-up queue behind the Awakening overlay and the rank-up modal. `S.notifDay` records the day it was shown.
- **Quest window.** In Shadow Mode the Daily Protocol card lists `Flexibility [done/target]`, `Splits [...]`, `Strength [...]` and a red penalty warning with a live countdown to midnight. The countdown runs on one interval that exists only while the Home tab is visible in Shadow Mode.
- **Status Window.** The Ascent stats card shows Level (`floor(mana / 150) + 1`), Title (current rank), Energy (today's completed exercises) and Mana (progress in the level) bars, and the FLX, STR, BAL stats.
- **Stat points.** Each level gives 3 points, spent with `+` buttons. `S.hiLevel` records the highest level rewarded, so un-ticking and re-ticking cannot farm points. State: `S.alloc`, `S.hiLevel`.
- **LEVEL UP pop-up.** A flash and an expanding ring, queued like the other pop-ups.
- **Penalty Zone.** If the previous day was missed, `S.pen.on` turns on at day rollover. `shadow()` then returns true and `html.zone-penalty` swaps the palette to red until a catch-up quest (20 squats, 30 s plank) is done. It gives no mana and does not block any tab.
- **Loader safety.** The state loader runs before the helper functions exist, so fix-ups that need helpers run in `fixState()` after they are defined.

## Revision 7: Mana Armory

Full spec: `.kiro/specs/mana-armory/`.

- **Lifetime and wallet.** `S.mana` is now lifetime mana: it only increases, and drives rank and level. A new `S.spent` holds mana spent in the Armory, and the wallet is `S.mana − S.spent`. Old saves have `spent = 0`, so the wallet equals lifetime mana.
- **Credit once.** Each exercise pays mana once per game day (`S.credited`). Un-ticking an exercise no longer subtracts mana, and re-ticking pays nothing. Stat XP and daily XP behave as before. This replaces the old "unchecking subtracts it" rule.
- **Shadow Armory.** A section on the Ascent tab lists four costumes with inline SVG previews: Abyssal Purple (free), Crimson Moon (300, ember overlay), Frost Monarch (600, frost vignette) and Golden Eclipse (1000, needs S-Rank). Buying takes two taps and is permanent. State: `S.spent`, `S.owned`, `S.costume`.
- **Costumes.** An equipped costume sets colour variables on `<html>` in Shadow Mode only. Mob Mode and the Penalty Zone are unaffected.
- **Overlays.** Embers (max 16 CSS-animated dots) and a frost vignette. Lite effects hides both. Reduced motion hides the embers and makes the vignette static.
- **Chat.** Messages and presence carry `col`, the costume accent colour, for the badge. The default costume sends none. The value is validated as `#rrggbb` before use.

## Revision 8: Endless Ascension & Breakthroughs

- `ascOf(m)` = `floor((m − 3200) / 2000)` once m ≥ 3200. `renderTop` shows "Shadow Sovereign · Ascension N" and "x / next mana → Ascension N+1".
- `btCatalog()` builds the list of earned milestones from the current state. Milestones past the fixed list are generated by `msList(base, step, upto)`, so there is no ceiling. `nextMs()` gives the next target for the Ascent card.
- `checkBreak(silent)` runs inside `checkRanks()` (after every award and every day clear). It stores `S.bt[id] = day` and queues one combined `{type:'bt'}` pop-up into the existing `popQ`, behind the awakening overlay, the rank modal and the level pop-up. Escape and a click on the backdrop close it.
- On load, `checkBreak(true)` runs when `S.bt` is missing, so older saves backfill silently.
- All Breakthrough text is set with `textContent`, or escaped on the Ascent card. The shard burst is hidden under Lite effects and disabled under reduced motion.
