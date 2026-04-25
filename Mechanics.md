🇫🇷 [Français](Mécaniques) | 🇬🇧 **English**

# Mechanics

This page covers the detailed rules for players who want to understand exactly how each system works.

---

## Damage formula

Based on the Gen 5+ Pokemon formula, adapted to the tactical context:

```
Damage = ((2 × Level / 5 + 2) × Power × (Atk / Def) / 50 + 2)
         × STAB × Effectiveness × Random
```

| Modifier | Value | Condition |
|---|---|---|
| **STAB** | ×1.5 | Move type matches the user's type |
| **Effectiveness** | ×0, ×0.25, ×0.5, ×1, ×2, ×4 | 18×18 type chart |
| **Burn** | ×0.5 on Attack | If the user is burned (physical moves only) |
| **Random** | ×0.85--1.00 | ±15% variance on every hit |

The game always shows a **min--max damage range** before you confirm an attack.

### Additional modifiers

| Modifier | Value | Condition |
|---|---|---|
| **High ground advantage** | +10% per level | Attacker is higher than the target |
| **Low ground disadvantage** | -10% per level | Attacker is lower than the target |
| **Height cap** | +50% / -30% | Maximum applicable |
| **Back strike** | +15% | Attack lands on the defender's back |
| **Front strike** | -15% | Attack comes from the front |
| **Terrain bonus** | +15% | Move type matches the attacker's terrain |

---

## Charge Time (CT) system

CT is the default turn system, inspired by Final Fantasy Tactics Advance and FFX.

### How it works

Think of it as a race where all Pokemon advance simultaneously on a 1000-point track. The first to reach 1000 acts. After their action, they are set back — more or less depending on what they did — and the race continues.

- **Pikachu** (Speed 90) advances ~90 points per tick
- **Snorlax** (Speed 30) advances ~45 points per tick

Pikachu will act roughly **twice as often** as Snorlax.

### Action costs (gauge drop after acting)

| Action | CT cost |
|---|---|
| Wait (do nothing) | 350 |
| Move only | 400 |
| Move with PP 20 | 500 |
| Move with PP 16 | 600 |
| Move with PP 12 | 700 |
| Move with PP 8 | 900 |
| Move + Attack | Move cost + attack cost - 150 |

Powerful moves (power ≥ 70) have a higher minimum cost:

| Power | Minimum cost |
|---|---|
| ≥ 70 | 600 |
| ≥ 90 | 700 |
| ≥ 110 | 900 |

### Strategic implications

- **Wait** drains little CT — useful for **doubling** an enemy that just acted
- **Agility** (+2 Speed stages) can shift you from matching an enemy turn-for-turn to acting twice for their once
- Speed-lowering moves like Icy Wind are far more punishing than in fixed-turn mode
- Not moving when you attack costs less CT — get into position in advance

### The timeline

The **CT timeline** on the left of the screen shows a **predictive sequence of the next 24 turns**. When you aim an attack, the timeline recalculates to show where you will act after using that move. The active Pokemon is highlighted with a colored border.

---

## Height and elevation

### Vertical movement

The isometric grid supports tiles at different heights.

- **Climb up to 0.5 levels**: everyone can step up a half-tile (Hop animation)
- **Climb more than 0.5**: impossible without a ramp
- **Descend**: always free (Hop for large drops, Walk on ramps)
- **Flying type**: never blocked by height, no extra cost

### Fall damage

When a Pokemon is knocked to a lower tile (knockback, dash):

| Fall height | Damage |
|---|---|
| 1 level or less | No damage |
| 2 levels | 33% of max HP |
| 3 levels | 66% of max HP |
| 4 levels or more | Instant KO |

- **Flying type**: immune to fall damage
- **Endure**: does NOT protect against fall damage

### Height modifiers in combat

| Situation | Effect on damage |
|---|---|
| Attacker 1 level higher | +10% |
| Attacker 2 levels higher | +20% |
| Attacker 3+ levels higher | +30 to +50% (cap) |
| Attacker lower than target | -10% to -30% (floor) |

Some moves completely ignore height: **Earthquake**, **Magnitude** (ground moves), and **sound-based moves**.

---

## Line of sight (LoS)

Ranged attacks need a clear line of sight. An obstacle tall enough between attacker and target will block the attack.

### Behavior by attack type

| Attack type | Behavior |
|---|---|
| Single target (ranged) | Blocked if an obstacle cuts the direct line |
| Cone / Cross | Each tile in the area checked individually |
| Line | Stops at the first obstacle |
| Zone | Each tile filtered individually |
| Blast (projectile + explosion) | Explodes on the first obstacle hit |
| Slash / Melee | No LoS check |
| Self | Never blocked |

### Exceptions (ignores LoS)

- **Sound moves** (Growl, Roar, Sing...): sound travels through walls
- **Ground moves** (Earthquake, Magnitude): spread through the ground

### Tip: bypassing Protect with a Blast

Aim at a tile **behind** a Pokemon using Protect to get around its protection — the explosion lands behind them, outside the protected zone.

---

## Facing and positioning

Each Pokemon faces one of 4 cardinal directions. Facing updates automatically when a Pokemon moves or attacks. At the end of every turn you always choose the direction your Pokemon faces.

### Strike zones

| Zone | Condition | Modifier |
|---|---|---|
| **Front** | Attack comes from the front | -15% damage |
| **Side** | Attack comes from the side | Normal damage |
| **Back** | Attack lands from behind | +15% damage |

This modifier applies only to damage. It does not affect evasion or status resistance.

---

## Terrain

### Effects table

| Terrain | Movement | Special effect | Immunities |
|---------|----------|----------------|-----------|
| Normal | Normal | None | -- |
| Tall grass | Normal | +1 virtual evasion for the defender | -- |
| Obstacle | Impassable | Blocks LoS | Flying passes through; Ghost passes through without stopping |
| Water | -1 tile | None | Water type, Flying |
| Deep water | Impassable | Lethal on landing | Water type, Flying |
| Magma | Normal | Burn on entry + HP damage per turn if staying | Fire type, Flying |
| Lava | Impassable | Lethal on landing | Fire type, Flying |
| Ice | Normal | Slide after knockback | Ice type, Flying |
| Sand | -1 tile | None | Ground type, Flying |
| Snow | -1 tile | None | Ice type, Flying |
| Swamp | -2 tiles | Poison at end of turn if staying | Poison type, Flying |

### Detailed effects

**Ice slide**: after a knockback, a Pokemon landing on ice keeps sliding in the same direction until it hits an obstacle or the map edge. Colliding with another Pokemon deals damage to both.

**Lethal landing**: landing on lava or deep water is fatal unless immune. The game shows "Melted!" for lava and "Drowned!" for deep water.

**Type/terrain bonus**: +15% damage if the move's type matches the attacker's current terrain. For example, a Fire move used from a Magma tile deals +15%.

### Flying type and terrain

Flying-type Pokemon **are never affected by terrain** — they soar over everything, except obstacles where they cannot stop (Ghost types can pass through obstacles but also cannot stop inside them).

---

## Dash attacks

Priority moves from the mainline games (Quick Attack, Mach Punch...) become **Dash attacks** in Pokemon Tactics.

The Pokemon charges in a straight line and hits the first enemy encountered. It counts as both a move and an attack in one action.

- **Passes through allies** (like normal movement), blocked by enemies and obstacles
- **Empty dash**: if no enemy is in the path, the Pokemon moves to the targeted tile without striking
- Does **not** consume the Move action — the Pokemon can still move after a Dash

---

## Defensive moves

| Move | Effect | Note |
|------|--------|------|
| **Protect** | Blocks attacks from the front and sides | Back stays exposed |
| **Detect** | Same as Protect | Different roster distribution |
| **Wide Guard** | Blocks AoE within 2 tiles | Also protects nearby allies |
| **Quick Guard** | Blocks the next incoming attack (all directions) | Consumed on first hit |
| **Counter** | Returns contact damage ×2 | Contact only |
| **Mirror Coat** | Returns ranged damage ×2 | Ranged only |
| **Metal Burst** | Returns any damage ×1.5 | Universal |
| **Endure** | Cannot drop below 1 HP | Does not block fall damage or status |

Defensive moves last until the user's next turn. Using one twice in a row does not reduce its effectiveness (unlike the mainline games), but Protect/Detect still leave the back exposed.

---

## Confusion on the grid

The Confusion status is adapted for grid combat:

| Situation | Behavior when confusion triggers |
|-----------|----------------------------------|
| Single-target / Dash attack | Target redirected to a random ally in range |
| Directional attack (Cone, Line, Slash) | Random direction |
| Self-centered AoE | Executes normally (friendly fire handles it) |
| Personal buff | Works normally |
| No ally in range | Turn wasted |
