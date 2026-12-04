# Design: Mana Armory

All changes are in `index.html`. This spec is built after `system-window-ui`. Existing names reused: `S`, `defaults()`, `award()`, `checkClear()`, `checkRanks()`, `shadow()`, `applyMode()`, `render()`, `renderAscent()`, `toast()`, `RCOL`, `GRADE`, `sendChat()`, `msgNode()`, `renderPeers()`, the `.lite` class and the existing armed-button pattern from `#eraseBtn`.

## 0. Placement and checks against the real `index.html`

| Section (`structure.md` order) | Added here |
|---|---|
| DATA | `COS` table and the four SVG preview builders, before `KEY`. |
| STATE | New fields in `defaults()`, nested-field merge in the loader, additions to `fixState()` (created by `system-window-ui`). |
| LOGIC | `wallet()`, `award()` change, `buy()`, `equip()`, `chatCol()`. |
| RENDER | `renderArmory()` (called by `renderAscent()`), `applyCostume()` (called by `applyMode()`), `syncOverlay()`. |
| EVENTS | Delegated handler on `#armory`. |
| CHAT | `col` in `sendChat`, `msgNode`, `renderPeers`, presence. |
| HTML / CSS | `<section id="armory">`, `<div id="fx">`, `.arm`/`#fx` rules at the end of `<style>`. |

Facts about the real file that shape this design:

- The state loader runs before `isDone`, `EX`-derived helpers and `shadow()` are defined. Anything that needs them (seeding `credited` from done exercises, validating `owned`) therefore runs in `fixState()` and not in the loader. The loader only merges plain data. Using a helper there would throw a TDZ error, and the loader's `catch` would reset the player's save to defaults.
- `award()` is the only place that changes `S.mana` for an exercise. `checkClear()` adds the clear bonus to `S.mana` directly. Nothing else subtracts mana.
- `S.mana` is read by `checkRanks`, `renderTop` (rank bar, MNA stat), `renderAscent`, `checkLevel` (from `system-window-ui`), and nowhere else. All of these want **lifetime** mana, so `S.mana` keeps its meaning and no renames are needed.
- `applyMode()` runs from `render()`, from `awaken()` (at the moment the UI switches) and from `endOv()`, so one hook covers every mode change.
- `html` has `transition` rules on colours; the `<html>` element itself does not, but `body`, `.app`, `.card` and others do. Costume variables therefore fade through those elements.
- `.lite *` strips `box-shadow`, `text-shadow` and `filter` only. Overlays need their own `.lite` rule.
- Presence is sent as `CH.room.presence({grade, typing})` at init and `{grade}` from `syncPresenceGrade()`. A new `col` key uses the same call.

## 1. Data model

New fields, added to `defaults()`. The loader's `{...S,...o}` merge already tolerates missing keys.

| Field | Type | Meaning |
|---|---|---|
| `spent` | number | Total mana spent in the Armory |
| `owned` | string[] | Owned costume ids. Always contains `'abyssal'` |
| `costume` | string | Equipped costume id |
| `credited` | `{[exId]: day}` | Day on which each exercise last paid mana |

`S.mana` keeps its name and meaning (lifetime). Nothing is renamed, so rank code, chat code and old saves keep working. The wallet is derived:

```js
const wallet = () => Math.max(0, S.mana - S.spent);
```

Because the wallet is derived, "existing saves: wallet = lifetime" holds automatically (`spent` defaults to 0), and the wallet can never exceed lifetime mana.

Defaults: `spent:0`, `owned:['abyssal']`, `costume:'abyssal'`, `credited:null`. `null` means "not yet seeded".

### Load-time fix-up (inside `fixState()`)

```js
S.owned = [...new Set(['abyssal', ...(Array.isArray(S.owned) ? S.owned : []).filter(id => COS[id])])];
S.spent = Math.min(S.mana, Math.max(0, +S.spent || 0));
if (!COS[S.costume] || !S.owned.includes(S.costume)) S.costume = 'abyssal';
if (!S.credited || typeof S.credited !== 'object') {            // old save: mid-day exercises already paid
  S.credited = {}; EX.forEach(e => { if (isDone(e)) S.credited[e.id] = S.day; });
}
```

`fixState()` runs before the first `render()` and after "Erase all progress". `startDay()` also resets `S.credited = {}` (it already clears `S.done`).

## 2. Mana accounting change (R1)

Today `award(ex, sign)` adds or subtracts `ex.xp` from `S.xp[stat]`, `S.mana` and `S.dayXp`. Only the **mana** part changes. Stat XP and `dayXp` stay as they are.

```js
function award(ex, sign, quiet){
  const a = ex.xp * sign;
  S.xp[ex.stat] = Math.max(0, S.xp[ex.stat] + a);
  S.dayXp = Math.max(0, S.dayXp + a);
  let paid = false;
  if (sign > 0 && S.credited[ex.id] !== S.day) { S.credited[ex.id] = S.day; S.mana += ex.xp; paid = true; }
  if (!quiet) toast(sign > 0 ? (paid ? `+${ex.xp} …` : 'Already credited today') : `−${ex.xp} …`, sign < 0);
  checkRanks();
}
```

- Ticking pays lifetime mana (and so the wallet) once per exercise per day.
- Un-ticking never lowers mana. Re-ticking pays nothing, so there is no farming loop.
- Spending can't be undone by un-ticking, because mana is not reduced.
- The daily clear bonus code in `checkClear()` already adds to `S.mana` guarded by `S.bonusDay`, so it stays correct.
- The toast for un-ticking says "−N Strength" for stat XP only, so wording stays accurate. Mana toasts are worded "EXP" already.

**Behaviour change to flag:** un-ticking used to remove mana. It no longer does. This is required by "never decreases".

**Rank safety.** Because mana can no longer fall, no rank can be lost, and `S.unlocked` never needs pruning.

**Interaction with `system-window-ui`.** Level (`levelOf(S.mana)`) and the Mana bar use lifetime mana, so spending does not lower the level. The stat-point rule `hiLevel` is then redundant but harmless.

## 3. Costume table (constant)

```js
const COS = {
  abyssal: { n:'Abyssal Purple', cost:0,    d:'The original System glow. Deep violet over midnight.', acc:'#b26bff', ovl:null,
    v:{'--cy':'#38bdf8','--acc':'#8b5cf6','--glow':'rgba(139,92,246,.45)','--line':'rgba(56,189,248,.3)','--cA':'#b26bff','--cB':'#22d3ee','--cC':'#ff8a1f','--cD':'#ff3d6e','--t1':'178,107,255','--t2':'34,211,238','--t3':'255,138,31','--t4':'255,61,110'} },
  crimson: { n:'Crimson Moon', cost:300,   d:'A red moon over cinders. Embers rise from the dark.', acc:'#ff4d5e', ovl:'ember',
    v:{'--cy':'#ff6b6b','--acc':'#e11d48','--glow':'rgba(225,29,72,.5)','--line':'rgba(255,107,107,.35)', … } },
  frost:   { n:'Frost Monarch', cost:600,  d:'Pale ice and cold light. A frozen crown at the edges.', acc:'#7dd3fc', ovl:'frost',
    v:{'--cy':'#7dd3fc','--acc':'#38bdf8','--glow':'rgba(125,211,252,.5)','--line':'rgba(186,230,253,.4)', … } },
  golden:  { n:'Golden Eclipse', cost:1000, req:'sovereign', d:'A gold ring around a black sun. For rulers only.', acc:'#f5b301', ovl:null,
    v:{'--cy':'#fbbf24','--acc':'#f59e0b','--glow':'rgba(245,179,1,.5)','--line':'rgba(251,191,36,.4)', … } }
};
```

All variable sets use the same keys so switching costumes never leaves stale values. `--t1` to `--t4` are RGB triplets for the shadow body gradient. `system-window-ui` task 2 already moves the four hard-coded gradient stops to these variables, with the Abyssal values as defaults on `html.mode-shadow`. Each costume sets all four. Other hard-coded colours (`.ov-*` Awakening overlay, rank badge colours, the `.start` gradient) are left alone on purpose.

The exact hex values are chosen at implementation time. Every costume must keep the text colour (`--ink`) and background (`--app`, `--card`) unchanged so contrast is not at risk. Costumes only change accent variables.

## 4. Applying a costume (R3)

```js
function applyCostume(){
  const h = document.documentElement, on = shadow() && !(S.pen && S.pen.on);
  const c = COS[S.costume];
  for (const k of Object.keys(COS.abyssal.v)) on ? h.style.setProperty(k, c.v[k]) : h.style.removeProperty(k);
  h.dataset.costume = on ? S.costume : '';
  syncOverlay(on ? c.ovl : null);
}
```

- Called at the end of `applyMode()`, which already runs on every `render()` and on awakening/preview toggles.
- Inline properties on `<html>` beat stylesheet rules, so they override the defaults in `html.mode-shadow` without editing those rules. Removing them in Mob Mode gives the original look byte for byte.
- `html` already has colour transitions (`transition: ... .9s`), so costume switches fade.
- The Penalty Zone check uses `S.pen.on`, added by `system-window-ui`. Inline costume variables would beat the `html.zone-penalty` stylesheet rules, so they are removed while a penalty is pending.
- Values come from `COS` only. Saves and chat data never reach `setProperty`.

## 5. Overlays (R6)

One container `<div id="fx" aria-hidden="true"></div>`, `position:fixed; inset:0; pointer-events:none; z-index:15` (above page content, below `.tabs` at 20, `#toasts` at 40, `.modal` at 45 and `.ov` at 60).

```js
function syncOverlay(kind){
  const box = $('#fx'), lite = !!S.lite;
  const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
  let want = lite ? null : kind;
  if (want === 'ember' && reduce) want = null;     // reduced motion: no particles at all
  if (box.dataset.k === (want || '')) return;       // unchanged → no DOM churn
  box.dataset.k = want || '';  box.textContent = '';
  if (want === 'ember') for (let i = 0; i < 16; i++) box.appendChild(ember(i));
  else if (want === 'frost') box.className = 'frost' + (reduce ? ' still' : '');
}
```

- **Ember:** 16 `<i>` elements (limit 18). Each gets `left`, size, delay, duration and drift as CSS custom properties from a seeded index function (stable, no `Math.random` redraws). CSS: `@keyframes rise{from{transform:translate3d(0,0,0);opacity:0}15%{opacity:.9}to{transform:translate3d(var(--dx),-105vh,0);opacity:0}}`. Elements start at `bottom:-10px`. Uses `transform` and `opacity` only.
- **Frost:** a single element with a layered `radial-gradient` vignette (transparent centre, pale-blue edges) plus a few static crystalline corner shapes built with `conic-gradient`. A slow `opacity` shimmer (`8s`) runs only without `.still`. Reduced motion adds `.still`. The global `prefers-reduced-motion` rule already kills animations, so `.still` mostly keeps behaviour explicit and independent of that rule.
- **Lite:** `syncOverlay` returns null for both. `render()` already runs when Lite toggles (`#liteBtn`), and it calls `applyMode` → `applyCostume`, so the change is immediate. CSS also has `.lite #fx{display:none}` as a backstop.
- **Hidden page:** a `visibilitychange` handler toggles `#fx` class `paused` (`animation-play-state:paused`).
- **Contrast:** embers are small, at most 0.9 opacity, and drift away from text. The frost vignette is transparent through the central ~60% of the screen, where text lives.

## 6. Armory UI (R2, R3)

New function `renderArmory()` returns HTML, called from `renderAscent()` and placed between `#statCard` and the ladder heading. A matching `<section id="armory">` is added to `#v-ascent` after `#statCard`.

```
SHADOW ARMORY    (Mob Mode heading: "Themes")
Wallet ◆ 420    ·  Lifetime ◆ 720  (rank uses lifetime)
┌──────────────────────────────┐
│ [SVG]  Abyssal Purple        │
│        The original System…  │
│        [ Equipped ]          │
├──────────────────────────────┤
│ [SVG]  Crimson Moon   ◆ 300  │
│        …                     │
│        [ Buy ] / [ Equip ]   │
└──────────────────────────────┘
```

- Each costume is a `<li>` in `<ul class="arm">`, using `.card` styling from the existing HUD look.
- **Previews** are four original inline SVGs (viewBox `0 0 96 64`), each a miniature of "a window in that costume": rounded frame in `acc`, corner brackets, a bar, and one emblem. Emblems: Abyssal is a crescent over a rune ring, Crimson is a disc with a small notch and three rising dots, Frost is a six-armed crystal, Golden is a ring with a black core and a thin halo. Colours come from the costume's `v` values, so a preview shows that costume even when another is equipped. No external assets.
- **Button state machine** per costume:

| State | Condition | Button |
|---|---|---|
| Equipped | `S.costume === id` | "Equipped" (`aria-pressed="true"`, disabled-looking, not actionable) |
| Owned | `S.owned.includes(id)` | "Equip" |
| Needs rank | `req` set and `S.unlocked` lacks it | "Requires S-Rank" (disabled) |
| Too poor | `wallet() < cost` | "Need N more" (disabled) |
| Buyable | otherwise | "Buy · N" → armed: "Confirm −N" |

- If Golden Eclipse needs S-Rank and the wallet is too low, "Requires S-Rank" shows first.
- **Two-tap:** a delegated click handler on `#armory`. On a buy button, if `armId !== id` set `armId = id`, change the label, call `toast('Tap again to buy Crimson Moon for 300 mana')` and start a 3500 ms timer that clears `armId` and re-renders the section. If `armId === id`, run `buy(id)`. Any re-render of other sections does not reset the timer. Equipping or buying another costume clears `armId`.

```js
function buy(id){
  const c = COS[id]; armId = null;
  if (!c || S.owned.includes(id)) return;
  if (c.req && !S.unlocked.includes(c.req)) return toast('Requires S-Rank', true);
  if (wallet() < c.cost) return toast('Not enough mana', true);
  S.spent += c.cost; S.owned.push(id); saveNow(); renderAscent(); renderTop();
  toast(`${c.n} unlocked`);
}
function equip(id){ if (!S.owned.includes(id)) return; S.costume = id; saveNow(); render(); presenceColor(); toast(`${COS[id].n} equipped` + (shadow() ? '' : ' · shows in Shadow Mode')); }
```

- `saveNow()` (not debounced `save()`) is used so a purchase survives an immediate tab close.
- Focus is restored to the same costume button after re-render (same technique as `renderRoutines`).
- Mob Mode: the section uses the plain `.card`, `.btn` styles. Only preview SVGs carry colour.

## 7. Chat badge colour (R5)

- `const HEX = /^#[0-9a-fA-F]{6}$/;`
- `const chatCol = () => (S.costume !== 'abyssal' && HEX.test(COS[S.costume].acc)) ? COS[S.costume].acc : undefined;`
- `sendChat`: the message object becomes `{by, text, t, grade, rank, ...(chatCol() ? {col: chatCol()} : {})}`. Omitting the field for the default costume keeps the current per-rank colouring.
- `msgNode`: `const col = HEX.test(m.col) ? m.col : RCOL[rid]; w.style.setProperty('--rc', col);` The rank id check stays for the fallback.
- Presence: `CH.room.presence({grade, typing, col})` at init, and a `presenceColor()` helper that sends `{col}` whenever the costume changes (same shape as `syncPresenceGrade`). `renderPeers()` uses `HEX.test(p.presence.col) ? p.presence.col : rankColour`.
- The chat colour uses `COS[...].acc` directly, not CSS variables, so Mob Mode, Penalty Zone and Lite all send the same colour.

## 8. Rendering touch points

| Place | Change |
|---|---|
| `defaults()`, loader | new fields and fix-up |
| `startDay()` | `S.credited = {}` |
| `award()` | credit-once mana |
| `renderTop()` | MNA stat keeps lifetime (`S.mana`). Rank drop-down unchanged |
| `renderAscent()` | adds the Armory |
| `applyMode()` | calls `applyCostume()` |
| `render()` | no change beyond the above |
| `sendChat`, `msgNode`, `renderPeers`, `chatInit` | colour |
| HTML | `#armory` section, `#fx` container |
| CSS | `.arm`, `.arm li`, `.arm svg`, `#fx`, `.ember`, `.frost`, lite and reduced-motion rules |
| Erase handler | resets via `defaults()`; add a `fixState()` call (done by `system-window-ui`) |

## 9. Edge cases

| Case | Behaviour |
|---|---|
| Un-tick then re-tick an exercise | No mana change either way |
| Buy, then un-tick quests | Wallet unchanged. Rank and level unchanged |
| Spend all mana | Rank stays. Wallet shows 0 |
| `S.spent` tampered above `S.mana` | Clamped to `S.mana` on load |
| `S.costume` set to an unowned id | Reset to `abyssal` |
| Double-tap on Confirm | Second `buy` finds the costume owned and does nothing |
| Equip while Penalty Zone is active | Saved. Applies once the penalty clears |
| Preview Awakening toggled | Costume applies and removes with the mode |
| Lite on and Crimson Moon equipped | Red palette, no embers |
| Reduced motion and Frost Monarch | Static vignette |
| Chat message from an older client | No `col`, rank colour |
| Hostile `col` value in chat | Fails the regex and falls back |

## 10. Out of scope

No new rank or level rules. No refunds. No costume for Mob Mode. No change to the Awakening overlay colours. No automated tests (manual checks are in the tasks).
