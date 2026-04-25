🇫🇷 [Français](Comment-jouer) | 🇬🇧 **English**

# How to Play

## Overview

Pokemon Tactics is a turn-based tactical combat game played on an isometric grid. Each Pokemon gets one **Move + Action** per turn — move and attack in any order you like. The goal is to knock out every opposing Pokemon.

---

## Match flow

### 1. Map selection

When starting a match, you are shown a map selection screen with a **live isometric preview** of each map as you hover over it. Choose from 8 thematic maps, each with its own terrain character. See the [Maps](Maps) page for details.

### 2. Team selection

After choosing a map, build your team from a roster of 20 Pokemon:

- Click portraits to add a Pokemon to your team (up to 6 per team in a 2-player match)
- Use the **Auto** button to randomize your team or **Clear** to start over
- Toggle each team between **Human** and **AI** control
- Set the number of teams (2 to 12) with the counter button
- Choose your turn system: **Charge Time** (recommended) or **Fixed Turns**
- Choose **Auto placement** or **Manual placement**
- Click **Start Battle** when all teams are ready

### 3. Placement phase

In manual placement, you place your Pokemon on spawn zones one by one in alternating order (Player 1, Player 2, Player 2, Player 1...). Choose a facing direction for each Pokemon after placing it.

### 4. Battle

Turns are individual — each Pokemon acts when its turn comes, based on its Speed stat (faster Pokemon act more often). On your turn you can:

1. **Move** — Walk to any tile within your movement range
2. **Attack** — Use one of your 4 moves on a valid target
3. **Wait** — End your turn without attacking
4. **End Turn** — Choose a facing direction and pass

You can move then attack, or attack then move. Once you have done both (or skipped one), your turn ends.

**Undo movement**: after moving, you can cancel your movement as long as you have not yet attacked. The "Undo Move" button replaces "Move" in the action menu.

### 5. Victory

The last team standing wins. Knocked-out Pokemon stay on the grid as obstacles — you can pass through them but cannot stop on them.

---

## Core mechanics

### Move + Action system (FFTA-style)

Each turn gives exactly one move and one action. You choose the order. This is the same system as Final Fantasy Tactics Advance.

### Turn system — Charge Time

By default the game uses **Charge Time**: every Pokemon continuously builds CT points. The first to reach 1000 CT acts. After their action, their gauge drops back based on what they did.

- Fast Pokemon act more often than slow ones
- Powerful attacks drain the gauge further (you wait longer before your next turn)
- Boosting Speed with Agility is a real strategy in CT mode

See the [Mechanics](Mechanics) page for full CT details.

### Movement range

Movement range is derived from a Pokemon's base Speed stat:

| Movement | Base Speed | Examples |
|----------|-----------|---------|
| 2 tiles | 20 or less | Geodude (Racaillou), Jigglypuff (Rondoudou) |
| 3 tiles | 21--45 | Machop (Machoc), Bulbasaur (Bulbizarre) |
| 4 tiles | 46--85 | Eevee (Évoli), Growlithe (Caninos), Gastly (Fantominus) |
| 5 tiles | 86--170 | Pikachu, Kangaskhan (Kangourex), Meowth (Miaouss) |

Speed buffs (Agility) can push movement up to 6 or 7 tiles.

### Friendly fire

All area-of-effect moves hit **everyone** in the zone, including your own team. Position carefully!

### Type effectiveness

The full 18-type chart from the mainline games applies. STAB (Same-Type Attack Bonus) gives a ×1.5 multiplier when a Pokemon uses a move matching one of its types.

### Facing and positioning

Each Pokemon has a **facing direction**. Facing affects incoming damage:

| Zone | Modifier |
|------|---------|
| Back | +15% damage received |
| Side | Normal damage |
| Front | -15% damage received |

Turning your back to an enemy is dangerous. At the end of each turn you always choose which direction your Pokemon faces.

### Height and elevation

The grid is 3D — tiles can be at different heights. Height affects combat:

- **High ground advantage**: +10% damage per height level above the target (capped at +50%)
- **Low ground disadvantage**: -10% per level (floored at -30%)
- **Fall damage**: being knocked down causes damage (33% HP / 66% HP / KO depending on the drop)
- **Line of sight**: obstacles and walls block ranged attacks

See [Mechanics](Mechanics) for the full rules.

### Terrain

Tiles can have different terrain types with specific effects:

| Terrain | Effect |
|---------|--------|
| Tall grass | +1 virtual evasion bonus for the defender |
| Ice | Slide after a knockback |
| Water | -1 movement tile |
| Deep water | Impassable; lethal landing (except Water/Flying types) |
| Magma | Burn on entry; HP damage per turn if you stay |
| Lava | Impassable; lethal landing (except Fire/Flying types) |
| Swamp | -2 movement tiles; Poison at end of turn if you stay |
| Snow | -1 movement tile |
| Sand | -1 movement tile |

Type-immune Pokemon are unaffected by their natural terrain (e.g. Fire types ignore Magma/Lava, Ice types do not slide on Ice).

### Status conditions

| Status | Effect |
|--------|--------|
| Burned | 1/16 max HP per turn; Physical Attack halved |
| Poisoned | 1/8 max HP per turn |
| Badly poisoned | Escalating damage (1/16 up to 15/16 max HP per turn) |
| Paralyzed | 12.5% chance to lose the turn; Speed reduced |
| Frozen | Cannot act; 25% thaw chance per turn (max 3 turns) |
| Asleep | Cannot act for 2--3 turns |
| Confused | 50% chance to miss or hit an ally instead |
| Seeded | 1/8 max HP drained per turn toward the user (Leech Seed) |
| Trapped | Immobilized; 1/8 max HP per turn (Bind) |

### Stat stages

Moves like Swords Dance or Growl modify stats in stages from -6 to +6, exactly like the mainline games. Modified stats are shown with colored badges in the info panel.

### Defensive moves

Protect, Detect, Counter, Mirror Coat, Metal Burst, and Endure let you react to incoming attacks.

**Note**: Protect and Detect are **directional** — they cover the front and sides, but leave the back exposed.

### KO and knockback

Knocked-out Pokemon leave their body on the tile — you can pass through it but cannot stop there. Some moves (like Dragon Tail) push targets back, potentially sending them into dangerous terrain or causing fall damage.

---

## Controls

| Input | Action |
|-------|--------|
| **Left click** (tile) | Select a Pokemon / Move / Confirm a target |
| **Right click** | Cancel / Back |
| **Mouse wheel** | Zoom in/out (3 levels) |
| **+/-** | Zoom in/out |
| **Space** | End turn (choose facing and pass) |
| **C** | Re-center camera on the active Pokemon |
| **Arrow keys** | Pan the camera |
| **Alt + click** | Select a tile underneath (useful on elevated terrain) |

### How to use a move

1. Click **Attack** in the action menu
2. Choose a move from the submenu (hover to see PP, CT cost, category, power, and targeting pattern)
3. Aim the move — the AoE preview highlights affected tiles
4. Click to lock the target — a damage preview appears on affected Pokemon
5. Click again to confirm, or right-click to cancel

---

## Interface

| Element | Position | Description |
|---------|----------|-------------|
| **CT Timeline** | Left side | Predictive sequence of the next 24 turns with portraits and status icons |
| **Info panel** | Bottom left | Stats, HP, status, and stat badges for the selected Pokemon |
| **Action menu** | Bottom center | Move / Attack / Wait / End Turn buttons |
| **Move submenu** | Bottom center | 4 moves with PP, CT cost, category icon, and hover tooltip |
| **Battle log** | Top right | Scrollable log of all actions, damage, and status changes |
| **Damage preview** | On the grid | Estimated min--max damage on targeted Pokemon before confirmation |
| **Cursor** | On the grid | Visual variants depending on the current action (move, attack, select) |

---

## Tips

- **Check enemy movement range** by hovering over an opponent — an orange overlay shows where they can go on their next turn.
- **Use AoE moves carefully** — Earthquake hits everyone around you, including your own team.
- **Status conditions are powerful** — Sleep Powder can neutralize a key threat for several turns.
- **Positioning matters** — Blocking chokepoints with bulky Pokemon forces enemies to take the long way around.
- **Buff before attacking** — Swords Dance doubles your physical Attack.
- **Use the high ground** — Attacking from above gives a meaningful damage bonus.
- **Watch your back** — A Pokemon facing away from an enemy takes 15% extra damage.
- **Think about CT** — Powerful moves make you wait longer before your next turn.
