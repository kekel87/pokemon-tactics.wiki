🇫🇷 [Français](Comment-jouer) | 🇬🇧 **English**

# How to Play

## Overview

Pokemon Tactics is a turn-based tactical combat game played on an isometric grid. Each Pokemon gets one **Move + Action** per turn — move and attack in any order you like. The goal is to knock out every opposing Pokemon.

---

## Match flow

### 1. Map selection

When starting a match, you are shown a map selection screen with a **live isometric preview** of each map as you hover over it. Choose from 9 thematic maps, each with its own terrain character. See the [Maps](Maps) page for details.

### 2. Team Builder (optional, before starting a match)

From the main menu, open the **Team Builder** to create and save teams:

- Pick 6 Pokemon from the 249 available (full Gen 1 roster and Gen 2 except Unown (Zarbi) and Smeargle (Queulorior): pre-evolutions, final evolutions, legendaries, and Ditto)
- For each slot: choose an **ability**, a **held item**, a **nature**, **4 moves**, and set **Stat Points** (SP)
- Use **OP Set presets** (1–3 per Pokemon) or configure everything manually
- Import/export teams in **Pokemon Showdown format**
- Teams are saved automatically to your browser (localStorage)

### 3. Team selection

After choosing a map, select your saved team or generate a random one:

- Choose a saved team from the list, or use the **Random** option for a quick start
- At the placement phase, pick which Pokemon from your team of 6 to deploy (up to the format limit)
- Toggle each team between **Human** and **AI** control
- Set the number of teams (2 to 12) with the format picker
- Choose your turn system: **Charge Time** (recommended) or **Fixed Turns**
- Choose **Auto placement** or **Manual placement**
- Click **Start Battle** when all teams are ready

### 4. Placement phase

In manual placement, you place your Pokemon on spawn zones one by one in alternating order (Player 1, Player 2, Player 2, Player 1...). Choose a facing direction for each Pokemon after placing it.

### 5. Battle

Turns are individual — each Pokemon acts when its turn comes, based on its Speed stat (faster Pokemon act more often). On your turn you can:

1. **Move** — Walk to any tile within your movement range
2. **Attack** — Use one of your 4 moves on a valid target
3. **Wait** — End your turn without attacking
4. **End Turn** — Choose a facing direction and pass

You can move then attack, or attack then move. Once you have done both (or skipped one), your turn ends.

**Undo movement**: after moving, you can cancel your movement as long as you have not yet attacked. The "Undo Move" button replaces "Move" in the action menu.

### 6. Victory

The last team standing wins. Knocked-out Pokemon stay on the grid as obstacles — you can pass through them but cannot stop on them.

**Draws are possible**: if every remaining team is wiped out in the same resolution (typically a mutual KO from a self-KO move like Explosion), the battle ends in a draw instead of a win. See [Mechanics — Draws](Mechanics#draws-v202682).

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
| 2 tiles | 20 or less | Slowpoke (Ramoloss), Geodude (Racaillou), Jigglypuff (Rondoudou) |
| 3 tiles | 21--45 | Snorlax (Ronflex), Machop (Machoc), Bulbasaur (Bulbizarre) |
| 4 tiles | 46--85 | Eevee (Évoli), Growlithe (Caninos), Gastly (Fantominus) |
| 5 tiles | 86--170 | Pikachu, Charizard (Dracaufeu), Electrode (Électrode) |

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
| Water | Movement ×¾ (rounded down, min. 1 tile) |
| Deep water | Impassable; lethal landing (except Water/Flying types) |
| Magma | Burn on entry; HP damage per turn if you stay |
| Lava | Impassable; lethal landing (except Fire/Flying types) |
| Swamp | Movement ×½ (rounded down, min. 1 tile); Poison at end of turn if you stay |
| Snow | Movement ×¾ (rounded down, min. 1 tile) |
| Sand | Movement ×¾ (rounded down, min. 1 tile) |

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

### Stat Points (SP)

In the Team Builder, you distribute **Stat Points** across your Pokemon's six stats:

- **1 SP = 8 EVs** in the traditional Pokemon formula
- Maximum **66 SP total** per Pokemon, capped at the canonical **510 EVs** total (8 × 66 = 528 raw, clamped down to 510)
- Maximum **32 SP per stat** (= 256 EVs, capped at 252)
- IVs are fixed at 31 for all Pokemon

Four presets are available for quick setup: Physical Sweeper, Special Sweeper, Physical Tank, Special Tank.

### Held items

Each Pokemon can carry one held item. 106 items are available. Items like **Choice Band** (×1.5 Attack, locks the move), **Leftovers** (+1/16 HP per turn), **Focus Sash** (survive a one-hit KO at full HP), and **Life Orb** (×1.3 damage, costs HP) change how Pokemon behave in battle. Some items are Pokemon-specific (Leek for Farfetch'd (Canarticho), Thick Club (Masse Os) for Marowak (Ossatueur)).

### Abilities

Every Pokemon has one passive **ability** that activates automatically:

- **Intimidate** (Intimidation): lowers adjacent enemies' Attack on entry
- **Levitate** (Lévitation): immune to Ground moves and terrain effects
- **Guts** (Cran): ×1.5 physical damage while afflicted with a major status
- **Multiscale** (Multiécaille): halves damage at full HP
- **Natural Cure** (Médic Nature): clears major status at end of turn
- **Pressure** (Pression): drains +50 CT from any action targeting this Pokemon

See the [Mechanics](Mechanics) page for the full ability list.

### Natures

Each Pokemon has a **nature** that adjusts two stats by ±10% (HP is never affected). For example, Adamant boosts Attack and lowers Special Attack. Natures are set in the Team Builder.

### Defensive moves

Protect, Detect, Counter, Mirror Coat, Metal Burst, and Endure let you react to incoming attacks.

**Note**: Protect and Detect are **directional** — they cover the front and sides, but leave the back exposed.

### KO and knockback

Knocked-out Pokemon leave their body on the tile — you can pass through it but cannot stop there. Some moves (like Dragon Tail) push targets back, potentially sending them into dangerous terrain or causing fall damage.

---

## 3D isometric renderer

Since v2026.6.3 the battle runs on a Babylon.js 3D engine:

- **Full-window display** — the game fills your entire browser window and adapts to any screen size (desktop and mobile).
- **3D isometric terrain** — tiles are extruded in three dimensions. Rotating the camera reveals units and tiles that would otherwise be hidden behind elevated terrain.
- **X-ray silhouettes** — your units remain visible as a coloured outline even when standing behind a wall or a raised tile. You always know where your team is.
- **Camera rotation** — press **← / →** to snap the view by 90°. Use all four angles to plan your tactics around terrain relief.

---

## Controls

Pokemon Tactics is fully playable on touch, keyboard, or gamepad, with full key/button remapping. Full reference (defaults for every device, the in-battle menu, and the remapping screen): see the **[Controls](Controls)** page.

Quick start with a mouse and keyboard:

| Input | Action |
|-------|--------|
| **Left click** (tile) | Select a Pokemon / Move / Confirm a target |
| **Right click** or **Escape** | Cancel / Back |
| **Q / E** | Rotate the camera 90° (to see around relief) |
| **Mouse wheel** or **R / F** | Zoom in/out |
| **Click + drag** | Pan the camera |
| **Space / Enter** | End turn (choose facing and pass) |

### How to use a move

1. Click **Attack** in the action menu
2. Choose a move from the submenu (hover to see PP, CT cost, category, power, and targeting pattern)
3. Aim the move — the AoE preview highlights affected tiles
4. Click to lock the target — a [combat preview](#combat-preview) panel opens for the targeted Pokemon
5. Click again to confirm, or right-click to cancel

---

## Interface

| Element | Position | Description |
|---------|----------|-------------|
| **CT Timeline** | Left side | Predictive sequence of the next 48 turns with portraits and status icons |
| **Info panel** | Bottom left | Stats, HP, status, and stat badges for the selected Pokemon |
| **Action menu** | Bottom center | Move / Attack / Wait / End Turn buttons |
| **Move submenu** | Bottom center | 4 moves with PP, CT cost, category icon, and hover tooltip |
| **Battle log** | Top right | Scrollable log of all actions, damage, and status changes |
| **Combat preview panel** | On the grid, next to the target | Full breakdown of the locked-in attack before you confirm — see below |
| **Cursor** | On the grid | Visual variants depending on the current action (move, attack, select) |

---

## Combat preview

Locking a target on an offensive move opens a panel with everything you need to decide whether to commit to the attack:

- The **damage range** (min--max), in HP and as a percentage of the target's max HP
- An explicit **KO verdict**: "will KO", "may KO", or "leaves around X% HP" — shown as a ghost segment on the target's HP bar next to its portrait
- **Effective accuracy**, **crit chance**, and the chance of any **secondary effect** (status, stat drop, flinch...) actually triggering
- **Modifier chips** for type effectiveness, back attacks, height advantage/disadvantage, and terrain bonuses whenever they apply
- A **friendly-fire warning** if an ally (or the user itself) is caught in the blast
- **Chevrons** (or `Tab` / `Shift+Tab`) to cycle the panel between every target hit by an area move

Against an enemy whose stats are hidden, damage is shown as a **percentage only**, matching the hidden-information rule (see [Mechanics](Mechanics#hidden-enemy-information-v202681)). You can turn the whole panel off in **Settings → Damage Preview**.

Full rules and formulas: [Mechanics — Combat preview](Mechanics#combat-preview-v202681).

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
