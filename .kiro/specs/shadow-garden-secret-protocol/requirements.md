# Requirements Document — Shadow Garden: Secret Protocol

## Introduction

Shadow Garden: Secret Protocol is a responsive single-page web app (HTML, CSS, vanilla JavaScript, no build step, no external images) built for the **Kiroween Costume Contest** track. It is a daily flexibility and calisthenics tracker in costume. By day it looks like a forgettable "Background Mob" stretching checklist. When the user finishes every daily quest, the app performs a "Shadow Awakening": the whole UI transforms into a gothic dark-fantasy RPG system interface (obsidian `#0a0a0f`, abyssal purple `#8b5cf6`, crimson `#ef4444`). The theme draws on *The Eminence in Shadow* and *Solo Leveling*.

All progress (XP, stats, streaks, unlocked ranks, today's checklist, settings) persists in browser `localStorage`.

## Glossary

- **Quest / Exercise**: One training item in a module. Every quest has one or more **segments** (a side, a set, or a single hold).
- **Hold Timer**: A countdown in seconds attached to a timed quest.
- **Breath Timer**: A paced breath counter (inhale/exhale) attached to a breath-counted quest.
- **Shadow Mana**: Total XP earned.
- **Mob Mode**: The default plain, light theme.
- **Shadow Sovereign Mode**: The unlocked dark theme.
- **Day**: A training day. It advances when the calendar date changes or when the user presses "New Day".

---

## Requirement 1 — Dual-Identity Theme System

**User Story:** As a user, I want the app to look like a boring fitness note by default and turn into a secret shadow interface when I finish my training, so the costume reveal feels earned.

### Acceptance Criteria
1. WHEN the app loads and today's quests are not all complete and preview is off, THE SYSTEM SHALL render **Mob Mode**: light gray/white background, neutral system font, no glow, plain copy (e.g. "garden notes", "Today's stretches").
2. WHEN every quest of the current day is checked, THE SYSTEM SHALL play a full-screen **Shadow Awakening** sequence and then switch to **Shadow Sovereign Mode**.
3. WHILE in Shadow Sovereign Mode, THE SYSTEM SHALL use background `#0a0a0f`, purple `#8b5cf6` and crimson `#ef4444` glowing borders, gothic display type, RPG "system window" panels, and themed copy (e.g. "SHADOW GARDEN: SECRET PROTOCOL").
4. THE SYSTEM SHALL animate the change between modes with CSS transitions on background, text color, border and shadow (≥ 600 ms). The animation SHALL be turned off under `prefers-reduced-motion`.
5. THE SYSTEM SHALL provide a **Preview Awakening** toggle that switches to Shadow Mode without completing quests, plays the awakening sequence, and can be turned off again.
6. WHEN the day resets, THE SYSTEM SHALL return to Mob Mode unless Preview is on.
7. THE SYSTEM SHALL keep the awakened state for the rest of the day even if a quest is later unchecked.

## Requirement 2 — Module A: Shadow Flexibility & Mobility

**User Story:** As a user, I want guided athletic stretches with hold timers right beside each one.

### Acceptance Criteria
1. THE SYSTEM SHALL list these quests, each with a name, Sanskrit name, target description, SVG silhouette and stat:
   1. Seated Half-Straddle Reach (Janu Sirsasana): 45 s per side (L/R). Flexibility.
   2. King Pigeon Backbend (Eka Pada Rajakapotasana): 30 s per side. Flexibility.
   3. Standing Dancer Pose (Natarajasana): 30 s per side. Balance.
   4. Full Wheel Bridge (Urdhva Dhanurasana): 3 sets × 20 s. Flexibility.
2. Each quest SHALL have a clickable countdown timer next to it. Clicking it SHALL start, pause and resume the timer for the next unfinished segment.
3. WHEN a timer reaches zero, THE SYSTEM SHALL mark that segment done, play a short tone (if audio is allowed), and leave the next segment ready.
4. WHEN all segments of a quest are done, THE SYSTEM SHALL check the quest automatically.

## Requirement 3 — Module B: Middle Split Mastery Progression

**User Story:** As a user, I want a 9-step routine from upright split to pancake split, with a visible progress bar.

### Acceptance Criteria
1. THE SYSTEM SHALL list the 9 steps in order, each with a **breath timer**:
   1. Active Yogi Squat — 15 breaths
   2. Side Stretch / Cossack Reach — 8 breaths each side
   3. Rainbow / Skandasana Upright — 8 breaths each side
   4. Rainbow with Forward Fold — 8 breaths each side
   5. Head-to-Knee Seated Fold — 8 breaths each side
   6. Frog Pose — 15 breaths
   7. Active Pyramid Fold — 8 breaths each side
   8. Goddess Pose Hold — 15 breaths
   9. Wall Straddle Stretch — 15 breaths
2. The breath timer SHALL show the breath count (e.g. `6/15`) and an inhale/exhale cue with an expanding/contracting ring, paced at a user-selectable rate (4, 6 or 8 s per breath; default 6 s).
3. THE SYSTEM SHALL show a progress bar labelled toward "Full Pancake Middle Split", filled by completed steps / 9, with a marker for each step.

## Requirement 4 — Module C: Mob-to-Master Calisthenics

**User Story:** As a user, I want basic strength work tracked by sets.

### Acceptance Criteria
1. THE SYSTEM SHALL list:
   1. Push-ups — 3 × 15 reps (Strength)
   2. Bodyweight Squats — 3 × 20 reps (Strength)
   3. Hollow Body / Plank Hold — 3 × 45 s, with a hold timer (Balance)
   4. Inverted Rows or Pull-ups — 3 × 8 reps (Strength)
2. Rep-based quests SHALL show one tappable pip per set. Tapping a pip SHALL toggle that set.
3. Timed sets SHALL use the hold timer from Requirement 2.2.

## Requirement 5 — Checklist Behaviour

### Acceptance Criteria
1. Every quest SHALL have a checkbox. Checking it SHALL mark all its segments done; unchecking SHALL clear them.
2. Only one timer SHALL run at a time. Starting another SHALL pause the running one.
3. Each quest's timer SHALL have a reset control.
4. All controls SHALL be keyboard-reachable, have visible focus, and have ≥ 44 px touch targets.

## Requirement 6 — RPG Stats Panel

**User Story:** As a user, I want my training to raise RPG stats.

### Acceptance Criteria
1. THE SYSTEM SHALL track **Flexibility**, **Strength**, **Balance** XP and **Shadow Mana** (total XP).
2. WHEN a quest is checked, THE SYSTEM SHALL add its XP to its stat and to Shadow Mana and show a floating "+XP" toast. WHEN it is unchecked the same day, THE SYSTEM SHALL subtract it. *(Superseded for Shadow Mana by Revision 7 of the design: Shadow Mana never decreases. See `.kiro/specs/mana-armory/requirements.md` R1.)*
3. Each stat SHALL show a level (every 150 XP) and a progress bar to the next level.
4. WHEN all daily quests are complete, THE SYSTEM SHALL award a one-time daily clear bonus of `100 + 10 × streak` Shadow Mana.

## Requirement 7 — Shadow Ranks

### Acceptance Criteria
1. THE SYSTEM SHALL have five ranks unlocked by Shadow Mana: Mob Character (0), Shadow Garden Initiate (400), Numbers (900), Seven Shadows (1800), Shadow Sovereign (3200).
2. Each rank SHALL have a custom inline SVG badge.
3. WHEN Shadow Mana crosses a threshold, THE SYSTEM SHALL permanently add the rank to the unlocked list and show a rank-up announcement.
4. THE SYSTEM SHALL show the current rank, progress to the next rank, and a rank ladder with locked ranks dimmed.

## Requirement 8 — Streaks & Day Reset

### Acceptance Criteria
1. WHEN the user clears all quests on day *n* and the last clear was day *n − 1*, THE SYSTEM SHALL increase the streak by 1. Otherwise the streak SHALL become 1.
2. WHEN a day starts and the last clear was before the previous day, THE SYSTEM SHALL reset the streak to 0.
3. THE SYSTEM SHALL provide a **New Day / Reset Quests** button. It SHALL advance the day counter, clear all quests and timers, and apply rule 8.2, so several days can be demoed in one presentation.
4. WHEN the app opens on a later calendar date than last saved, THE SYSTEM SHALL advance the day automatically by the number of elapsed days.
5. THE SYSTEM SHALL show the current day number, current streak and best streak.

## Requirement 9 — Persistence

### Acceptance Criteria
1. THE SYSTEM SHALL save the full state to `localStorage` key `shadowGarden.v1` after every change.
2. IF `localStorage` is unavailable or the stored JSON is corrupt, THE SYSTEM SHALL run with in-memory defaults and not crash.
3. THE SYSTEM SHALL provide an "Erase all progress" control that needs a second confirming tap.

## Requirement 10 — Responsive, Self-Contained Delivery

### Acceptance Criteria
1. The app SHALL be one `index.html` with inline CSS, JS and SVG. Only Google Fonts load from outside, with system fallbacks.
2. The layout SHALL work from 360 px to wide desktop: one column on phones, a sticky stats sidebar above 1000 px.
3. The app SHALL NOT use `alert`, `confirm` or `prompt`.

## Requirement 11 — Guild Chat (shared between participants)

**User Story:** As a participant, I want to chat with everyone else using the app, so we can cheer each other on and compare progress.

### Acceptance Criteria
1. THE SYSTEM SHALL provide a **Chat / Guild** tab with one shared message thread for everyone who can open the page.
2. Messages SHALL be stored in the page's shared database (collection `chat`). Each message stores only the sender's id, the text (≤ 500 characters), a timestamp, and the sender's rank at sending time. Display names SHALL be looked up from the id each time and never stored.
3. Each message SHALL show the sender's name, rank grade badge and time. The viewer's own messages SHALL appear on the right.
4. THE SYSTEM SHALL show who is online right now with their rank grade, and a "… is typing" indicator, using the live room. Nothing in the room is stored.
5. A sender SHALL be able to delete their own messages. Page editors SHALL be able to delete any message and clear the chat (two-tap confirm).
6. WHEN a new message arrives while the user is on another tab, THE SYSTEM SHALL show a toast and an unread badge on the Chat tab.
7. A "share progress" button SHALL pre-fill the message box with the day, quests done, streak and rank. It SHALL NOT send automatically.
8. IF the viewer cannot post (view-only access), THE SYSTEM SHALL show the chat read-only with an explanation. IF the shared store is unavailable (e.g. the file is opened locally), THE SYSTEM SHALL say the chat works on claude.ai, and the rest of the app SHALL keep working.
9. Message text SHALL be rendered as plain text only, never as HTML.
10. Old messages SHALL be pruned to the newest 400 when an editor opens the page.

## Requirement 16 — Endless Progression & Breakthroughs

**User Story:** As a user, I want progress that never ends, with major breakthroughs celebrated, so there's always a next goal.

### Acceptance Criteria
1. THE SYSTEM SHALL have no final rank. After Shadow Sovereign (3200 mana), every further 2000 lifetime mana SHALL add an Ascension (I, II, III …), shown in the rank header with a progress bar to the next one. The text "Maximum rank" SHALL never appear.
2. THE SYSTEM SHALL celebrate each Breakthrough once, with a full-screen gold pop-up showing a shard burst, a short vibration and a chime. Breakthroughs earned at the same moment SHALL be combined into one pop-up.
3. Breakthroughs SHALL include:
   - the first full clear of each module (A, B and C, where B is "Pancake Path Complete");
   - best-streak milestones at 3, 7, 14, 21, 30, 50, 75 and 100 days, then every 50 days;
   - all-time cleared days at 5, 10, 25, 50, 75 and 100, then every 50;
   - every 5th level;
   - every Ascension.
4. Saves made before this feature SHALL record the Breakthroughs they have already earned silently, with no burst of old pop-ups.
5. The Ascent tab SHALL show a Breakthroughs card: the next streak, cleared-days and level milestones (plus the next Ascension once at S-Rank), followed by the earned ones with the day each was earned.
