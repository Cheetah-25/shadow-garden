---
inclusion: always
---
# Structure

- `index.html`: the whole app. Inside `<script>`, the order is: DATA (EX, RANKS, P poses, BADGE) → STATE (defaults/load/save) → LOGIC (setSeg, award, checkClear, timers) → RENDER (renderTop/Home/Routines/Ascent/History/Chat) → FX (awaken, toast) → EVENTS → CHAT.
- `.kiro/specs/shadow-garden-secret-protocol/`: requirements.md, design.md, tasks.md. Update them whenever behavior changes.
- `.kiro/steering/`: these files.
- `README.md` and `LICENSE` (MIT) live at the repo root.
