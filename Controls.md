🇫🇷 [Français](Contrôles) | 🇬🇧 **English**

# Controls

Pokemon Tactics is fully playable on **touch, keyboard, and gamepad** — pick whichever you like, or switch mid-battle. The on-screen button and key prompts automatically update to match whichever device you last touched.

---

## Touch

| Gesture | Action |
|---------|--------|
| **Tap a tile** | Select a Pokemon, move, or confirm a target (also feeds the hover state, so info panels and the damage preview show up on a single tap) |
| **Press and drag** | Pan the camera |
| **Pinch** | Zoom, stepping through the same 3 zoom levels as the mouse wheel and the keyboard |
| **Tap the compass** (top-left corner) | Rotate the camera 90° (always the same direction) |
| **Cancel button** (on-screen) | Back out of movement, the attack submenu, targeting, or the facing picker |

**Aiming a directional move** (cone, line, dash, slash...) opens already showing the shape in your Pokemon's current facing. Tapping a *different* direction previews it; tapping the *same* direction again launches the attack — so a single tap is enough whenever the default already works for you.

Cancel used to only be reachable with a keyboard (`Escape`) or a gamepad (`B`) — five of the six cancellable phases had no way out on a phone. The on-screen Cancel button now covers all of them.

---

## Keyboard (default bindings)

| Action | Primary | Secondary |
|--------|---------|-----------|
| Move cursor | Arrow keys | `W` `A` `S` `D` |
| Confirm / end turn (from the action menu) | `Space` | `Enter` |
| Cancel | `Escape` | — |
| Cycle AoE preview target (next / previous) | `Tab` | `Shift` + `Tab` |
| Rotate camera left / right | `Q` | `E` |
| Zoom in / out | `R` | `F` |
| Zoom to level 1 / 2 / 3 | `1` `2` `3` | — |
| Pan camera (4 directions) | Numpad `8` `2` `4` `6` | `Shift` + arrow keys (laptops without a numpad) |
| Scroll turn order up / down | `Page Up` / `Page Down` | — |
| Scroll battle log up / down | `Shift` + `Page Up` / `Page Down` | — |
| Toggle battle log | `J` | — |
| Open battle menu | *(unassigned by default — `Escape` already opens it once nothing else is left to cancel)* | — |

`Escape` is fixed and can't be reassigned — it's always the way out of a key-capture in progress. Every other action here can be rebound; see [Remapping](#remapping--controls-screen) below.

---

## Gamepad (default bindings, standard mapping)

| Action | Button |
|--------|--------|
| Move cursor | D-pad or left stick |
| Confirm | `A` |
| Cancel | `B` |
| Cycle AoE preview target (next / previous) | `X` / `Y` |
| Rotate camera left / right | `LB` / `RB` |
| Zoom in / out | `RT` / `LT` |
| Pan camera | Right stick (invert its direction in **Settings**) |
| Scroll turn order left / right | Hold `R3` (right stick click) + D-pad left / right |
| Scroll battle log up / down | Hold `R3` + D-pad up / down |
| Toggle battle log | `Select` |
| Open battle menu | `Start` |

`B` is fixed, same reason as `Escape`. The cursor and camera pan are analog inputs (D-pad/stick and stick), so they're announced rather than remappable; absolute zoom levels (`1`/`2`/`3` on keyboard) have no gamepad equivalent — use the zoom triggers instead.

---

## Remapping — Controls screen

Open it from **Main Menu → Settings → Controls**, or from the **in-battle menu** at any point during a fight.

- **Two keyboard slots and one gamepad slot per action.** Click a cell, then press the key or button you want — capture is live, and you can cancel it at any time.
- **Automatic conflict swapping**: assigning a key already used by another action moves that action's binding aside instead of leaving two actions on the same key.
- **Reset per section**, or **reset everything** back to defaults.
- **Non-remappable rows stay visible, never hidden** — an axis, a stick, or a held-button gesture is announced instead of offered for capture, so the screen also doubles as a full reference of everything the game accepts.
- **Non-standard gamepads** (for example a Switch Pro controller on Firefox, which the browser doesn't map to the standard layout) work once you assign their buttons here yourself.
- Your bindings persist across sessions (saved in your browser).

---

## In-battle menu

Open it with `Start`, `Escape` (when nothing else is left to cancel), or the on-screen `☰` button.

| Entry | What it does |
|-------|---------------|
| **Resume** | Close the menu, back to the fight |
| **Settings** | Language, damage preview toggle, fullscreen, and a shortcut into **Controls** |
| **Controls** | The remapping screen above, without leaving the battle |
| **Restart** | Replay the same battle from placement (behind a confirmation) |
| **Forfeit** | End the battle for good and return to the main menu (behind a confirmation) |
| **Quit** | Return to the main menu, keeping the battle **resumable** from the main menu's "Resume battle" entry |

This is **not a pause** — the battle keeps running behind the menu (the AI still plays its turns). During the **placement phase** (before the battle itself starts), there's no resumable save yet, so "Quit" is the one destructive exit and asks for confirmation instead.

---

## Discoverability

- A **camera legend** sits next to the compass, spelling out the rotate and zoom keys for whichever device you're using.
- Every battle-screen button and every scrollable list (turn order, battle log) shows its key or button **underneath** it.
- All of these prompts switch automatically between mouse, keyboard, touch, and gamepad glyphs to match whatever you last used — no manual toggle needed.
