# How to Play

## Overview

Pokemon Tactics is a turn-based tactical combat game on an isometric grid. Each Pokemon gets one **Move + Act** per turn: one movement and one attack (in any order). The goal is to knock out all opposing Pokemon.

---

## Game Flow

### 1. Team Selection

When you start a game, you pick your team from a roster of 20 Pokemon:

- Click portraits to add Pokemon to your team (up to 6 per team in a 2-player game)
- Use the **Auto** button to randomize your team, or **Clear** to start over
- Toggle between **Human** and **AI** control for each team
- Select the number of teams (2 to 12) using the team count button
- Choose **Auto Placement** or **Manual Placement** for the battlefield
- Click **Start Battle** when all teams are ready

### 2. Placement Phase

If you chose manual placement, you place your Pokemon on the spawn zones one at a time in serpentine order (Player 1, Player 2, Player 2, Player 1, ...). Pick a facing direction for each Pokemon after placing it.

### 3. Combat

Turns are individual -- each Pokemon acts on its own turn based on its Speed stat (faster Pokemon act more often). On your turn, you can:

1. **Move** -- Walk to a tile within your movement range
2. **Attack** -- Use one of your 4 moves on a valid target
3. **Wait** -- End your turn without attacking
4. **End Turn** -- Choose a facing direction and pass

You can move then attack, or attack then move. Once both are done (or you choose to skip either), your turn ends.

### 4. Victory

The last team standing wins. Knocked-out Pokemon remain on the grid as obstacles (traversable but you cannot stop on them).

---

## Core Mechanics

### Move + Act System (FFTA-style)

Each turn gives you exactly one movement and one action. You decide the order. This is the same system used in Final Fantasy Tactics Advance.

### Initiative / Turn Order

Each Pokemon has individual initiative based on Speed. Faster Pokemon take turns more frequently. The turn order is displayed in the **Timeline** on the left side of the screen.

### Movement Range

Movement range is derived from the Pokemon's base Speed stat:

| Movement | Base Speed | Examples |
|----------|-----------|----------|
| 2 tiles | 20 or less | Geodude (Racaillou), Jigglypuff (Rondoudou) |
| 3 tiles | 21--45 | Machop (Machoc), Bulbasaur (Bulbizarre) |
| 4 tiles | 46--85 | Eevee (Evoli), Growlithe (Caninos), Gastly (Fantominus) |
| 5 tiles | 86--170 | Pikachu, Kangaskhan (Kangourex), Meowth (Miaouss) |

Speed buffs (like Agility) can push movement up to 6 or even 7 tiles.

### Friendly Fire

All area-of-effect attacks hit **everyone** in the area, including your own team. Position carefully!

### Type Effectiveness

The full 18-type chart from the Pokemon games applies. STAB (Same-Type Attack Bonus) gives a x1.5 damage multiplier when a Pokemon uses a move matching its own type.

### Status Conditions

| Status | Effect |
|--------|--------|
| Burned | Takes damage each turn, physical attack halved |
| Poisoned | Takes damage each turn (1/8 HP) |
| Badly Poisoned | Takes increasing damage each turn (1/16 to 15/16 HP) |
| Paralyzed | May lose turn, Speed reduced |
| Frozen | Cannot act until thawed |
| Asleep | Cannot act for several turns |
| Confused | May attack in a random direction or hit an ally |
| Seeded | Drains HP each turn (Leech Seed) |
| Trapped | Cannot move, takes damage each turn (Wrap) |

### Stat Stages

Moves like Swords Dance or Growl raise or lower stats in stages from -6 to +6, just like in the Pokemon games. Buffed/debuffed stats are shown with colored badges in the info panel.

### Defensive Moves

Protect, Detect, Counter, Mirror Coat, Endure, and similar moves let you react to incoming attacks. Consecutive use reduces success rate.

### KO and Knockback

Knocked-out Pokemon leave their body on the tile -- you can walk through them but not stop there. Some moves (like Dragon Tail) push targets back, which can disrupt enemy formations.

---

## Controls

| Input | Action |
|-------|--------|
| **Left click** (tile) | Select a Pokemon / Move to a tile / Confirm target |
| **Right click** | Cancel / Go back |
| **Mouse wheel** | Zoom in/out (3 levels: close-up, medium, overview) |
| **+/-** keys | Zoom in/out |
| **Space** | End turn (choose facing direction and pass) |
| **C** | Re-center camera on the active Pokemon |
| **Arrow keys** | Pan the camera |

### Attack Flow

1. Click **Attack** in the action menu
2. Choose a move from the submenu (shows PP, category, power, accuracy, and targeting pattern on hover)
3. Aim the attack -- the AoE preview highlights affected tiles
4. Click to lock your target -- a damage preview appears on affected Pokemon
5. Click again to confirm, or right-click to cancel

---

## Interface

| Element | Location | Description |
|---------|----------|-------------|
| **Timeline** | Left side | Shows turn order with Pokemon portraits and status icons |
| **Info Panel** | Bottom-left | Displays selected Pokemon's stats, HP, status, and stat stages |
| **Action Menu** | Bottom-center | Move / Attack / Wait / End Turn buttons |
| **Attack Submenu** | Bottom-center | Shows 4 moves with PP, category icon, and hover tooltip |
| **Battle Log** | Top-right | Scrollable log of all moves used, damage dealt, and status changes |
| **Damage Preview** | On grid | Shows estimated damage range (min--max) on targeted Pokemon before confirming |

---

## Tips

- **Check enemy movement range** by hovering over an opponent -- an orange overlay shows where they can reach next turn.
- **Use AoE wisely** -- Earthquake hits everything around you, including allies.
- **Status moves are powerful** -- Sleep Powder can shut down a key threat for multiple turns.
- **Position matters** -- Blocking chokepoints with tanky Pokemon forces enemies to go around.
- **Buff before attacking** -- Swords Dance doubles your Attack power, making your next hits devastating.
