🇫🇷 [Français](Mécaniques) | 🇬🇧 **English**

# Mechanics

This page covers the detailed rules for players who want to understand exactly how each system works.

---

## Damage formula

Based on the Gen 5+ Pokemon formula, adapted to the tactical context. All Pokemon are level 50 with 31 IVs. Natures apply ±10% to two stats (HP exempt). Stat Points can further tune stats up to 32 SP per stat.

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
| **Reflect** | ×0.5 | Target is within r3 of an allied Reflect caster (Physical moves only) |
| **Light Screen** | ×0.5 | Target is within r3 of an allied Light Screen caster (Special moves only) |
| **Critical hit** | Ignores screens | Criticals always deal full damage regardless of active screens |

---

## Attack tooltip (v2026.8.2)

Hovering a move in the attack submenu — before you have even picked a target — shows a **contextual tooltip**: Power and Accuracy are recomputed for everything that depends only on the **caster**, and any figure that changes is struck through and replaced by its effective value (green when it helps, red/orange when it hurts).

What it covers:

- **Weather**: the [Weather](#weather) table's type modifiers (Sun boosting Fire / halving Water, and so on), Solar Beam's skipped charge turn and power penalty outside of Sun.
- **Field terrain under the caster**: the ×1.3 type-match bonus from the [Field Terrains](#field-terrains) table — e.g. an Electric-type move while its user stands in Electric Terrain.
- **Charge** (Chargeur): the doubled power on the turn after charging up.
- **Helping Hand** (Coup d'Main): the boost from an ally's assist earlier this turn.
- **Move morphs**: Weather Ball (Ball'Météo) and Terrain Pulse (Champlification) show the type and power they will actually have right now, not their base Normal-type numbers.

**Burn is shown separately, never folded into Power.** Burn halves the user's **Attack stat**, not the move's Power — printing "Power 100 → 50 (Burn)" would blur two different quantities. Instead the tooltip adds its own line, "Burn: physical damage ÷2", next to the numbers. It still matters for your choice: burn can flip the ranking between a physical and a special move.

Modifiers that depend on the **target** — type effectiveness, evasion, screens, defense, facing, height, and terrain-reactive bonuses that need the target's position (Rising Voltage, Misty Explosion, Expanding Force) — still only appear once you lock a target, in the [Combat preview](#combat-preview-v202681) below.

---

## Combat preview (v2026.8.1)

Locking a target on an offensive move opens a **combat preview** panel with everything you need to decide whether to commit to the attack:

- **Damage**: the min--max range, plus its equivalent in % of the target's max HP.
- **KO verdict**: whether the hit **KOs**, **can KO** (the top of the range clears the target's current HP but the bottom doesn't), or only **leaves it around X%** health — shown as a ghost segment on the target's HP bar (solid up to the guaranteed minimum loss, faded up to the maximum roll).
- **1 HP survival guards**: if the target is at full HP and holds **Focus Sash** (Ceinture Force), has the **Sturdy** (Fermeté) ability, or has used **Endure** (Ténacité) this action cycle, the verdict is qualified ("...unless Focus Sash") — but only if that safety net is **already known to you** (see Hidden enemy information below; an unscouted item or ability stays a silent risk). **Focus Band** (Bandeau) is deliberately excluded from this qualifier: its survival is a probability roll, not a guarantee.
- **Effective accuracy and crit chance**: the real hit chance after every accuracy/evasion stage, ability, item, weather effect, and locked-on status, plus the real critical-hit chance (rounded to a whole percent), with "guaranteed" / "impossible" labels for edge cases.
- **Secondary effect chance**: if the move can inflict a status, stat drop, flinch, etc. on hit, its trigger chance is shown alongside it.
- **Modifier chips**: type effectiveness, back attack, height advantage/disadvantage, and terrain type bonus each appear as a small chip whenever they apply.
- **Friendly-fire warning**: an ally (or the user itself) caught in the blast is flagged with its team color.
- **Target cycling**: for moves hitting several Pokemon at once, hover another target in the affected area (or press `Tab` / `Shift+Tab`) to move the panel's focus between them; a `n/N` counter tracks your position.

The panel only appears while **Damage Preview** is turned on. It's no longer a global setting — it's chosen from the team screen, right next to Auto placement, on a per-battle basis, and the game remembers your last choice for the next fight.

---

## Hidden enemy information (v2026.8.1)

The battlefield is never hidden: every tile, every Pokemon's position, height, and terrain are visible to both players at all times. What *is* withheld is **knowledge of what an enemy Pokemon is actually running**:

- **HP** is shown as a **percentage only** (e.g. `73%`), never the absolute `current / max` numbers an ally displays.
- **Held item** and **ability** are shown as **`???`** with a placeholder icon until they give themselves away in play.
- **Substitute** HP is shown as a plain badge without its remaining HP figure.
- The combat preview above expresses enemy damage in **% of max HP** rather than absolute HP for the same reason: showing both would let you back out the true max HP by subtraction.

**Revealing is permanent and driven by play, not guesswork.** Any item or ability that visibly acts — Leftovers healing at end of turn, Intimidate lowering Attack on entry, Static paralyzing on contact, a berry being eaten, an item flung, stolen, or swapped — unmasks it in the panel for the rest of the fight. Scouting moves (Fouille / Prédiction / Anticipation) reveal it early too. This resets when the Pokemon faints — a fresh one coming in is unscouted again.

This is a **display-layer** choice, not a hidden game state: the combat log keeps its exact numbers throughout, and a careful player tracking it can still reconstruct exact HP over time. Your own team's Pokemon are always shown in full. There is no setting to turn this off in a real match — it's a game rule, like not being able to check an opponent's team sheet in the actual games.

---

## Inspect mode

Press **L3** (gamepad) or **I** (keyboard, remappable) to read the info panels at your own pace: arrows step from one Pokemon to the next, and Confirm or Cancel leaves the mode. It works in every menu and while waiting for the other side. Abilities, held items and effects have tooltips you can open by hover, tap or L3.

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

### Downhill targeting range (v2026.7.3)

Standing above your target extends your reach: ranged attacks (single-target moves with range > 1, Blast, Line, Cone) gain **+1 tile of range for every 2 levels of elevation** the attacker stands above the aimed tile, up to a cap of **+2 tiles**. Shooting uphill grants no bonus — the disadvantage is already covered by the damage penalty above. Melee moves (range 1) and Dash attacks are unaffected.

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
| Water | ×¾ movement | None | Water type, Flying |
| Deep water | Impassable | Lethal on landing | Water type, Flying |
| Magma | Normal | Burn on entry + HP damage per turn if staying | Fire type, Flying |
| Lava | Impassable | Lethal on landing | Fire type, Flying |
| Ice | Normal | Slide after knockback | Ice type, Flying |
| Sand | ×¾ movement | None | Ground type, Flying |
| Snow | ×¾ movement | None | Ice type, Flying |
| Swamp | ×½ movement | Poison at end of turn if staying | Poison type, Flying |

### Detailed effects

**Movement factor**: water, sand, snow and swamp do not cost extra tiles step by step. Instead, if your path enters at least one such tile (and you are not immune), your **total movement for that turn** is multiplied once — ×¾ for water, sand and snow, ×½ for swamp — rounded down, with a minimum of 1 tile. If the path crosses several of these terrains, the worst (smallest) factor applies. Starting a move *on* such a tile costs nothing extra; the penalty is paid when you enter one.

| Movement | ×¾ (water, sand, snow) | ×½ (swamp) |
|----------|------------------------|------------|
| 2 | 1 | 1 |
| 3 | 2 | 1 |
| 4 | 3 | 2 |
| 5 | 3 | 2 |

A Pokemon is never stuck in place by the swamp: it can always move at least 1 tile. Type immunities are unchanged (listed in the table above).

**Ice slide**: after a knockback, a Pokemon landing on ice keeps sliding in the same direction until it hits an obstacle or the map edge. Colliding with another Pokemon deals damage to both.

**Lethal landing**: landing on lava or deep water is fatal unless immune. The game shows "Melted!" for lava and "Drowned!" for deep water.

**Type/terrain bonus**: +15% damage if the move's type matches the attacker's current terrain. For example, a Fire move used from a Magma tile deals +15% — even if the attacker is Fire-type and therefore immune to the tile's burn/damage effect, the bonus still applies. The only attackers excluded are **airborne** ones (Flying-type, or anyone currently airborne through a move like Fly): they never touch the tile, so it can't empower them.

### Flying type and terrain

Flying-type Pokemon **are never affected by terrain** — they soar over everything, except obstacles where they cannot stop (Ghost types can pass through obstacles but also cannot stop inside them).

---

## Field Terrains

Field terrains are zones painted on the battlefield by specific moves. Unlike weather, a terrain zone is a fixed region — it does not follow the caster after being cast.

### Properties

- **Shape**: diamond (Manhattan distance ≤ 3 from the cast tile), centered on the target tile at cast time.
- **Duration**: 5 turns by default. Extends to **8 turns** if the caster holds a **Terrain Extender (Champ'Duit)**.
- **Counter**: an on-field turn counter is displayed inside the zone.
- Only one terrain can be active per zone — a new terrain cast in the same area replaces the previous one.

### Terrain types

| Terrain | Move | Type boost | Other effects |
|---------|------|-----------|---------------|
| **Grassy** (Champ Herbu) | Grassy Terrain | Grass ×1.3 | Heals 1/16 max HP per turn for grounded Pokemon in the zone |
| **Electric** (Champ Électrifié) | Electric Terrain | Electric ×1.3 | Grounded Pokemon in the zone cannot fall asleep |
| **Misty** (Champ Brumeux) | Misty Terrain | — | Grounded Pokemon in the zone are immune to status conditions and confusion; Dragon moves halved in power |
| **Psychic** (Champ Psychique) | Psychic Terrain | Psychic ×1.3 | Grounded Pokemon in the zone cannot be hit by priority/dash moves |

"Grounded" means the Pokemon is not Flying-type and not currently using a move that makes it airborne.

### Terrain-reactive moves

These moves change behavior when the appropriate terrain is active under the user.

| Move | Terrain required | Effect when active |
|------|----------------|--------------------|
| **Grassy Glide** | Grassy | Gains priority (+1) |
| **Rising Voltage** | Electric | Power doubled |
| **Expanding Force** | Psychic | Power boosted, hits all opponents in range |
| **Misty Explosion** | Misty | Power boosted (self-KO move) |
| **Terrain Pulse** | Any terrain | Power doubled, changes type to match the terrain |
| **Nature Power** | Any terrain | Becomes the terrain's matching move |

### Support and healer role

The terrain system introduces a dedicated **support / healer** archetype. A Pokemon that casts Grassy Terrain and equips Terrain Extender can sustain the zone for 8 turns, healing nearby allies every turn while boosting their Grass-type attacks — without acting again.

---

## Reaction-based moves

These moves deal double (or variable) damage when a specific condition is met relative to the action clock — typically whether the user was hit since their last turn.

| Move | Condition for bonus | Normal power | Bonus power |
|------|---------------------|-------------|-------------|
| **Avalanche** | User was hit this action cycle | 60 | 120 |
| **Revenge** (Vendetta) | User was hit this action cycle | 60 | 120 |
| **Assurance** | Target was already hit this action cycle | 60 | 120 |
| **Snore** (Ronflement) | User is asleep | — | 50 (sleep-only) |
| **Last Resort** (Dernier Recours) | All other moves used at least once | 140 | — |
| **Echoed Voice** (Écho) | Move used on consecutive turns | 40 | +40 per chain |
| **Round** (Chant Canon) | Ally used Round on a previous turn this round | 60 | 120 |
| **Rage Fist** (Poing de Colère) | Accumulated hits received | 50 | +50 per hit |
| **Retaliate** (Vengeance) | An ally fainted last turn | 70 | 140 |
| **Stomping Tantrum** (Trépignement) | Last move failed or missed | 75 | 150 |
| **Burning Jealousy** (Feu Envieux) | Target raised a stat this turn | 70 | Burns on hit |
| **Alluring Voice** (Voix Envoûtante) | Target raised a stat this turn | 80 | Confuses on hit |
| **Charge** (Chargeur) | — | — | Next Electric move ×2 |

**Beat Up** (Baston) deals one hit per conscious ally in the team, each using that ally's base Attack.

---

## Healing moves

| Move | Effect |
|------|--------|
| **Soft-Boiled** (E-Coque) | Restores 50% of the user's max HP |
| **Slack Off** (Paresse) | Restores 50% of the user's max HP |
| **Wish** (Vœu) | At end of next turn, restores 50% of the user's max HP to whoever occupies the tile |
| **Life Dew** (Fontaine de Vie) | Restores 25% HP to the user and adjacent allies |
| **Heal Pulse** (Vibra Soin) | Restores 50% HP to one target within r2 (can target allies) |
| **Aromatherapy** (Aromathérapie) | Cures the user and all allies of any major status condition |
| **Ingrain** (Racines) | User takes root: +1/16 HP per turn, but cannot move voluntarily |
| **Aqua Ring** (Anneau Hydro) | User gains a water veil: +1/16 HP per turn |
| **Strength Sap** (Vole-Force) | Restores HP equal to the target's Attack stat, then lowers target's Attack by 1 |
| **Dream Eater** (Dévorêve) | Deals damage to a sleeping target; user recovers 50% of damage dealt |
| **Pollen Puff** (Boule Pollen) | Heals an ally for 50% HP; deals damage to an enemy |

---

## Dash attacks

Priority moves from the mainline games (Quick Attack, Mach Punch...) become **Dash attacks** in Pokemon Tactics.

The Pokemon charges in a straight line and hits the first enemy encountered. It counts as both a move and an attack in one action.

- **Passes through allies** (like normal movement), blocked by enemies and obstacles
- **Empty dash**: if no enemy is in the path, the Pokemon moves to the targeted tile without striking
- Does **not** consume the Move action — the Pokemon can still move after a Dash

---

## Barriers (Reflect / Light Screen)

Reflect (Protection) and Light Screen (Mur Lumière) create a **mobile aura** centered on the caster. Unlike in the main games where screens are team-wide for a fixed duration, here the aura travels with the caster.

### How it works

- The caster and any **ally within r3 Manhattan distance** of the caster benefit from the damage reduction.
- The protected zone updates every time the caster moves — step outside r3 and you lose the protection until you return.
- The caster is **always** protected regardless of position (they are the source).
- The aura lasts **5 turns** by default, or **8 turns** if the caster is holding a **Light Clay** (Argile Lumière).
- One caster can hold both Reflect and Light Screen at the same time (two separate auras).
- If two allied casters have Reflect active and a Pokemon is inside both auras, the bonus still caps at ×0.5 (no stacking to ×0.25).

### Reductions

| Screen | Category affected | Multiplier |
|--------|------------------|-----------|
| **Reflect** | Physical | ×0.5 |
| **Light Screen** | Special | ×0.5 |

Criticals **always pierce screens** (no reduction).

### Brick Break (Casse-Brique)

Brick Break (Casse-Brique) is the counter to screens.

- Hits the **caster** of an aura: deals **×2 damage** and immediately destroys all that caster's active auras.
- Hits a **protected ally** (not the caster): deals normal damage, reduced by Reflect ×0.5 if applicable. No aura is broken.
- The caster's aura is broken even if they are knocked out by the hit.

To dismantle a screen, you must reach and hit its caster — not just any Pokemon in the protected zone.

---

## Charge moves

Some moves require two turns to execute.

- **Turn 1 (charge):** the Pokemon locks itself into the move (cannot choose a different action on turn 2). A ⚡ indicator appears on their HP bar. Some moves have an effect on turn 1 (e.g., Skull Bash raises the caster's Defense).
- **Turn 2 (release):** the attack fires automatically.

| Move (FR) | Type | Power | Pattern | Turn 1 effect | Turn 2 notes |
|-----------|------|-------|---------|--------------|--------------|
| **Skull Bash** (Tête de Masse) | Normal | 130 | Single r1 | Defense +1 (self) | — |
| **Sky Attack** (Tranche-Ciel) | Flying | 140 | Single r2 | — | High crit ratio, 30% Flinch |
| **Razor Wind** (Tranche-Vent) | Normal | 80 | Cone r3 | — | High crit ratio |
| **Solar Beam** (Lance-Soleil) | Grass | 120 | Single r5 | — | Skip charge in Sun; ×0.5 under Rain/Sand/Snow |

**Solar Beam** skips the charge turn when **Sun** is active and fires immediately.

---

## Hit-and-run moves

U-turn (Demi-Tour), Volt Switch (Échange Volt), and Flip Turn (Demi-Tour Aqua) follow a 2-phase targeting sequence.

1. **Phase 1 — pick target:** select an enemy to hit (normal single-target rules apply).
2. **Phase 2 — pick retreat tile:** choose any free tile within r4 of your current position (highlighted in cyan). This is a teleport-style jump — height, terrain, and line of sight are bypassed, but terrain effects on landing still apply.

If the attack misses or is blocked by Protect, the retreat does not trigger. If no free retreat tile is available, the Pokemon stays in place.

| Move (FR) | Type | Category | Power | Hit range | Notes |
|-----------|------|----------|-------|-----------|-------|
| **U-turn** (Demi-Tour) | Bug | Physical | 70 | r1 (contact) | — |
| **Volt Switch** (Échange Volt) | Electric | Special | 70 | r1–2 (no contact) | — |
| **Flip Turn** (Demi-Tour Aqua) | Water | Physical | 60 | r1 (contact) | — |

---

## Flinch

Flinch is a volatile status that can be applied by certain moves (e.g., Sky Attack). It lasts exactly one turn.

- A flinched Pokemon **cannot Move, use a move, or undo movement** on that turn.
- It **can** still choose a facing direction at the end of the turn.
- The status is automatically cleared at the start of the affected Pokemon's next turn.

---

## Substitute

**Substitute** (Clonage) lets a Pokemon spend HP to create a decoy that takes hits in its place.

- The user spends **1/4 of its max HP** to create a substitute with that many HP.
- While the substitute is alive, it absorbs all incoming damage, status conditions, and stat drops from opponent moves.
- The substitute is destroyed when its HP reach 0; leftover damage does not carry over to the user.
- The user itself cannot be hit by status or stat-lowering moves while the decoy is active.

### Exceptions — moves that bypass Substitute

- **Sound-based moves** (Growl, Roar, Sing, Hyper Voice...) pass through the substitute and hit the user directly.
- **Direct status moves** used by **allies** (e.g., Baton Pass, Heal Bell) still work normally.

---

## Volatile control effects

These moves do not deal damage but restrict what the target can do on future turns.

| Move | Effect | Duration |
|------|--------|----------|
| **Taunt** (Provoc) | Target can only use moves that deal damage. Status, setup, and support moves fail. | 3 turns |
| **Encore** | Target must keep using the same move it just used. Cannot switch moves. | 3 turns |
| **Disable** (Entrave) | One of the target's moves (the last one used) becomes unusable. | 4 turns |

- Taunt blocks non-damaging moves (moves with no base power and no direct damage effect).
- Encore and Disable both target the **last move used** by the victim.
- If a Pokemon has no usable move left (all PP depleted or blocked), it uses **Struggle** (Lutte) instead.

---

## Conditional-power moves

These moves have a base power that changes depending on the current state of the battle.

| Move (FR) | Type | Category | Base condition | Power range |
|-----------|------|----------|---------------|-------------|
| **Facade** (Façade) | Normal | Physical | 70 normally; **140** if the user has a major status | 70–140 |
| **Payback** (Représailles) | Dark | Physical | 50 normally; **100** if the user acts after the target this turn | 50–100 |
| **Venoshock** (Choc Venin) | Poison | Special | 65 normally; **130** if the target is poisoned or badly poisoned | 65–130 |
| **Acrobatics** (Acrobatie) | Flying | Physical | 55 normally; **110** if the user holds no item | 55–110 |
| **Stored Power** (Force Ajoutée) | Psychic | Special | 20 + 20 per positive stat stage on the user | 20–860 |
| **Electro Ball** (Boule Élek) | Electric | Special | Higher when user's Speed greatly exceeds the target's Speed | 40–150 |
| **Gyro Ball** (Gyroballe) | Steel | Physical | Higher when user's Speed is much lower than the target's Speed | up to 150 |
| **Brine** (Saumure) | Water | Special | 65 normally; **130** when target is at 50% HP or below | 65–130 |
| **Wring Out** (Essorage) | Normal | Special | Scales with the target's current HP — higher HP means more damage | 1–120 |
| **Water Spout** (Giclédo) | Water | Special | Scales with the user's current HP — full power at full HP | 1–150 |

---

## Weight-based moves

Power scales with the **weight difference** (in kg) between attacker and target.

| Move (FR) | Type | Category | Direction | Max power |
|-----------|------|----------|-----------|-----------|
| **Low Kick** (Balayage) | Fighting | Physical | Heavier targets take more damage | 120 |
| **Grass Knot** (Nœud Herbe) | Grass | Special | Heavier targets take more damage | 120 |
| **Heavy Slam** (Tacle Lourd) | Steel | Physical | Heavier attacker vs lighter target = more damage | 120 |
| **Heat Crash** (Tacle Feu) | Fire | Physical | Heavier attacker vs lighter target = more damage | 120 |

For **Low Kick** and **Grass Knot**: the heavier the target, the higher the power (up to 120 for targets over 200 kg).

For **Heavy Slam** and **Heat Crash**: the larger the attacker's weight relative to the target, the higher the power (up to 120 when the attacker weighs 5× or more than the target).

---

## Stat-swap damage moves

These moves use an unusual stat for the damage calculation.

| Move (FR) | Type | Category | Damage stat used |
|-----------|------|----------|-----------------|
| **Body Press** (Bodypress) | Fighting | Physical | User's **Defense** instead of Attack |
| **Foul Play** (Tricherie) | Dark | Physical | Target's **Attack** instead of the user's Attack |

- **Body Press** rewards bulky physical walls — a Pokemon with high Defense hits hard even without Attack investment.
- **Foul Play** is devastating against highly boosted physical attackers — the stronger the opponent, the harder they get hit.

---

## Signature moves — type override

**Freeze-Dry** (Lyophilisation) is an Ice-type special move with one unique property: it is **super-effective against Water-type targets regardless of their secondary type**. This overrides the normal type chart (Water normally resists Ice).

- Super-effective (×2) against pure Water, Water/Flying, Water/Ground, Water/Fire, etc.
- Type effectiveness for non-Water types follows the standard chart.

---

## Defensive moves

| Move | Effect | Note |
|------|--------|------|
| **Protect** | Blocks attacks from the front and sides | Back stays exposed |
| **Detect** | Same as Protect | Different roster distribution |
| **Wide Guard** | Blocks area attacks on the user and allies within 2 tiles | Directional like Protect; a wall breaks the cover (see below) |
| **Quick Guard** | Blocks the next incoming attack (all directions) | Consumed on first hit |
| **Counter** | Returns contact damage ×2 | Contact only |
| **Mirror Coat** | Returns ranged damage ×2 | Ranged only |
| **Metal Burst** | Returns any damage ×1.5 | Universal |
| **Endure** | Cannot drop below 1 HP | Does not block fall damage or status |

Defensive moves last until the user's next turn. Using one twice in a row does not reduce its effectiveness (unlike the mainline games), but Protect, Detect and Wide Guard still leave the back exposed.

**Wide Guard in detail**: it covers the user and every ally within 2 tiles *at the moment the attack lands* (walking into the zone protects, walking out does not). Like Protect, it is directional: an area attack coming from behind a protected Pokemon still hits it. The cover does not go through terrain either: an ally who is behind a wall from the user (anything that would block a line of sight) is not protected.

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

---

## Abilities

Every Pokemon has one passive ability. A summary of notable effects:

| Ability | Effect |
|---------|--------|
| **Intimidate** (Intimidation) | On entry: −1 Attack to adjacent enemies (radius 1). Blocked by Own Tempo (Tempo Perso), Inner Focus (Attention), Oblivious (Benêt), Scrappy (Querelleur), Clear Body (Corps Sain), Hyper Cutter, Mist (Brume) and the Clear Amulet (Talisman Sain). Triggers Defiant (Acharné) / Competitive (Battant) when the drop lands |
| **Levitate** (Lévitation) | Immune to Ground moves and terrain hazards |
| **Guts** (Cran) | ×1.5 physical damage while carrying a major status |
| **Multiscale** (Multiécaille) | Incoming damage halved at full HP |
| **Natural Cure** (Soin Naturel) | Major status cleared at end of turn |
| **Pressure** (Pression) | Opposing actions targeting this Pokemon cost +50 CT |
| **Magic Guard** (Garde Magique) | No indirect damage (burn, poison, recoil, Life Orb…) |
| **Compound Eyes** (Œil Composé) | ×1.3 accuracy on all moves |
| **Chlorophyll** (Chlorophylle) | ×2 CT gain in Sun (acts twice as often) |
| **Swift Swim** (Nage Rapide) | ×2 CT gain in Rain |
| **Cloud Nine** (Ciel Gris) | Suppresses all weather effects while active |
| **Cute Charm** (Joli Sourire) | Contact attacks have 30% chance to infatuate (opposite gender, non-genderless) |
| **Synchronize** (Synchro) | Reflects Burn / Paralysis / Poison back to the source |
| **Trace** (Calque) | Copies the ability of the nearest enemy on battle start |
| **No Guard** (Aucun Garde) | All moves sent and received have 100% accuracy |
| **Shield Dust** (Suintement) | Blocks secondary effects of enemy moves |
| **Sand Veil** (Voile Sable) | +20% evasion in Sandstorm (×0.8 on opposing accuracy) |

95 abilities are implemented. Each Pokemon carries exactly one. See the [expanded abilities section](#abilities-expanded) below for the full list of additions in v2026.6.4.

---

## Natures

Natures apply a ±10% modifier to two stats (HP is never affected). 25 natures total, 5 are neutral.

Examples:
- **Adamant** (Rigide): +10% Attack, −10% Sp. Attack
- **Timid** (Timide): +10% Speed, −10% Attack
- **Bold** (Audacieux): +10% Defense, −10% Attack
- **Modest** (Modeste): +10% Sp. Attack, −10% Attack
- **Jolly** (Jovial): +10% Speed, −10% Sp. Attack

Set in the Team Builder. Shown in the info panel next to the stat it boosts.

---

## Stat Points (SP)

SP replace EVs in the UI. The conversion is: **1 SP = 8 EVs**.

| Limit | Value |
|-------|-------|
| Max SP total per Pokemon | 66 (= 528 EVs) |
| Max SP per stat | 32 (= 256 EVs, capped at 252) |
| IV value | 31 (fixed for all Pokemon) |

A Pokemon with 32 SP in Speed and 32 SP in Attack has used 64 out of 66 total SP. Distribute the remaining 2 wherever you like.

---

## Held items

Each Pokemon can hold one item (**106 available**). Selected and equipped in the Team Builder. See the [expanded held items section](#held-items-expanded) below for the full item families added in v2026.6.4 and v2026.7.1.

| Item | Effect |
|------|--------|
| **Choice Band** (Ceinture Choix) | ×1.5 Attack; locks the user to one move |
| **Choice Scarf** (Foulard Choix) | ×1.5 CT gain (acts more often); locks the user to one move |
| **Choice Specs** (Lentilles Choix) | ×1.5 Sp. Attack; locks the user to one move |
| **Life Orb** (Orbe Vie) | ×1.3 damage on all moves; user loses 1/10 max HP after each attack |
| **Leftovers** (Restes) | Restores 1/16 max HP at end of every turn |
| **Focus Sash** (Ceinture Force) | Survive any one-hit KO from full HP (1 HP left); consumed |
| **Expert Belt** (Ceinture Expert) | ×1.2 damage on super-effective moves |
| **Rocky Helmet** (Casque Gonflé) | Contact attacker loses 1/6 max HP |
| **Weakness Policy** (Police Faiblesse) | +2 Attack and Sp. Attack when hit super-effectively; consumed |
| **Scope Lens** (Lentilles Portée) | +1 critical hit stage |
| **Sitrus Berry** (Baie Sitrus) | Restore 1/4 max HP when HP drops to 50% or below; consumed |
| **White Herb** (Herbe Blanche) | Restores the first stat lowered in battle; consumed |
| **Black Sludge** (Boue Noire) | +1/16 HP per turn for Poison types; −1/8 HP for others |
| **Flame Orb** (Orbe Flamme) | Inflicts Burn on the holder at end of first turn |
| **Salac Berry** (Baie Salace) | +1 Speed when HP drops to 25% or below; consumed |
| **Normal Gem** (Gemme Normale) | ×1.3 on the next Normal move; consumed |
| **Heat Rock** (Roche Chaude) | Extends Sun duration from 5 to 8 turns |
| **Leek** (Poireau) | +2 critical hit stages — **Farfetch'd (Canarticho) only** |
| **Thick Club** (Os Épais) | ×2 Attack — **Marowak (Ossatueur) only** |
| **Light Ball** (Ballon Lumineux) | ×2 damage — **Pikachu only** |
| **Heavy-Duty Boots** (Bottes Glissantes) | Immune to terrain entry effects |
| **Eviolite** | ×1.5 Defense and Sp. Defense — any Pokemon species that can still evolve |
| **Terrain Extender** (Champ'Duit) | Field terrain set by the holder lasts 8 turns instead of 5 |

---

## Ground traps

Ground traps are placed one tile at a time. They are permanent until removed and trigger automatically when an enemy steps onto a trapped tile (not an ally). Multiple trap types stack independently.

### Trap types

| Move | Effect on entry | Layers |
|------|----------------|--------|
| **Spikes** (Picots) | 1/8 max HP (layer 1), 1/6 (layer 2), 1/4 (layer 3) | Up to 3 |
| **Stealth Rock** (Pièges de Roc) | Damage scaled to Rock type effectiveness vs. the entering Pokemon (×0.5 to ×2) | 1 |
| **Toxic Spikes** (Pics Toxik) | Poison (1 layer) or badly poisoned (2 layers) | Up to 2 |
| **Sticky Web** (Toile Gluante) | −1 Speed stage | 1 |

### Trap removal

- **Rapid Spin** (Tour Rapide) — clears all traps on tiles adjacent to the user (radius 1).
- **Defog** (Anti-Brume) — clears all traps in a wider area centered on the target tile.

Flying-type Pokemon are immune to all ground traps.

---

## Distorsion (Trick Room)

Distorsion creates a **static diamond zone** (Manhattan radius 3) for **5 turns of the caster's clock**. A ghost timer keeps ticking even if the caster faints.

### Effect inside the zone

Action order is **reversed** within the zone: instead of acting in descending Speed order, Pokemon act in *ascending* Speed order — the slowest Pokemon acts first. The CT gain of a Pokemon inside the zone is recalculated as `max(1, 160 − baseSpeed)` per tick, effectively flipping their position in the timeline.

### Tactical notes

- Pokemon on the edge of the zone can step in or out to control whether they benefit from the reversal.
- Slow, high-bulk Pokemon gain a major advantage inside the zone.
- The effect ends when the zone's timer expires, not when the caster acts again.

---

## Delayed and countdown moves

These moves do not deal damage immediately — their effect triggers after a set number of turns.

### Prescience (Future Sight)

- **Target**: a tile within range 4 (ground target).
- **Delay**: 2 turns of the caster's clock.
- **On landing**: AoE hit on the targeted tile and all tiles within radius 1.
- The **offense stats** (Sp. Attack, relevant boosts) are locked in at cast time. The **defense stats** of the target are recalculated fresh at landing.

### Requiem (Perish Song)

- **Effect**: attaches a 3-turn countdown to every Pokemon within the caster's **mobile aura** (radius 2). The aura follows the caster.
- Any Pokemon whose countdown reaches **0** is immediately KO'd — allies, enemies, and the caster alike.
- A badge in the info panel shows each affected Pokemon's remaining turns.
- Leaving the aura does not cancel the countdown once applied.

### Coup d'Main (Helping Hand)

- Grants an adjacent ally a **×1.5 boost** on their very next offensive move.
- The boost is a one-time volatile that is consumed when the ally attacks.
- Shown as a badge in the info panel.

### Instant HP-swap moves

| Move | Effect |
|------|--------|
| **Balance (Pain Split)** | Averages HP between caster and target instantly |
| **Effort (Endeavor)** | Sets the target's HP to the caster's HP — only if the target has more HP |

Both are blocked by Protect.

---

## Control moves

These moves restrict what one or more targets can do in future turns without dealing damage directly.

### Possessif (Imprison)

The caster locks their known moves for enemies. While the caster is active:
- **Enemies cannot use any move that the caster also knows.**
- The restriction is checked move-by-move: if an enemy knows one of the caster's moves, that specific move is blocked.
- The effect ends immediately if the caster faints.

### Dissonance Psy (Psychic Noise)

- **Type / Category**: Psychic / Special — Power 75 — Cone pattern.
- **Sound move**: bypasses Substitute.
- On hit: applies a **2-turn Heal Block** to each target.
  - While blocked, targets cannot use healing moves (Soft-Boiled, Wish, etc.).
  - Incoming heals (Heal Pulse, Pollen Puff) are also blocked.
  - Drain damage still applies normally, but the HP recovery is suppressed.
  - Gradual healing (Ingrain, Aqua Ring, Leftovers) is suspended during the block.

### Dépit (Spite)

- Applies a **one-time CT penalty of 350** to the target's next action.
- The penalty is paid when the target's next turn begins — their move costs 350 more CT than normal.
- Blocked by Substitute.

---

## Held items (expanded)

The full item catalogue now contains **92 items**. Key item families beyond the base set:

### Type-boosting items (18)

Each elemental plate or incense grants **×1.2** to the matching move type.

### Anti-type Berries (18)

One Berry per type. When the holder is hit by a **super-effective move** of that type, the damage is halved. Consumed on activation.

### Pinch Berries (4)

Raise a stat by **+1 stage** when the holder's HP drops to 25% or below.

| Berry | Stat |
|-------|------|
| **Salac Berry** (Baie Salace) | Speed |
| **Petaya Berry** | Sp. Atk |
| **Liechi Berry** | Attack |
| **Apicot Berry** | Sp. Def |

### Reaction items (4)

Raise a stat by **+1** when the holder is hit by a move of the triggering type. Consumed on activation.

| Item | Trigger type | Stat raised |
|------|-------------|------------|
| **Absorb Bulb** (Bulbe) | Water | Sp. Attack |
| **Cell Battery** (Pile) | Electric | Attack |
| **Snowball** (Boule de Neige) | Ice | Attack |
| **Luminous Moss** (Lichen Lumineux) | Water | Sp. Defense |

### Weather rocks (3)

Extend the associated weather from **5 to 8 turns** when set by the holder.

| Item | Weather |
|------|---------|
| **Damp Rock** (Roche Humide) | Rain |
| **Smooth Rock** (Roche Lisse) | Sandstorm |
| **Icy Rock** (Roche Glace) | Snow |

Heat Rock (already in the base set) extends Sun, including the Sun set by the Drought (Sécheresse) ability. Together the four rocks cover all weather types.

A rock only works if its holder can use it: inside a Magic Room (Zone Magique), it no longer lengthens the weather. The same goes for Light Clay (Lumargile) and Terrain Extender (Champ'Duit): a Pokemon standing in a Magic Room when it sets up a screen or a terrain gets 5 turns, not 8.

### Terrain seeds (4)

Raise a stat by **+1** at the end of the turn the holder enters the matching terrain. Consumed on activation.

| Item | Terrain | Stat |
|------|---------|------|
| **Electric Seed** (Graine Électrik) | Electric | Defense |
| **Grassy Seed** (Graine Herbe) | Grassy | Defense |
| **Psychic Seed** (Graine Psychique) | Psychic | Sp. Defense |
| **Misty Seed** (Graine Brume) | Misty | Sp. Defense |

### Accuracy and evasion items

| Item | Effect |
|------|--------|
| **Wide Lens** (Loupe) | +10% accuracy on all the holder's moves |
| **Zoom Lens** (Lentille Zoom) | +20% accuracy when the holder acts after the target |
| **Bright Powder** (Poudre Claire) | ×0.9 accuracy on all attacks targeting the holder |
| **Lax Incense** (Encens Doux) | ×0.9 accuracy on all attacks targeting the holder |

### Flinch items

| Item | Effect |
|------|--------|
| **King's Rock** (Roche Royale) | +10% flinch chance added to any offensive move without a built-in flinch |
| **Razor Fang** (Croc Rasoir) | Same as King's Rock (different flavor) |

The flinch bonus does **not** stack with moves that already have a flinch chance.

### New in v2026.7.1 (12 items)

| Item | Effect |
|------|--------|
| **Assault Vest** (Veste de Combat) | ×1.5 Sp. Defense; locks the holder out of status moves |
| **Big Root** (Grosse Racine) | +30% HP restored by the holder's drain moves |
| **Mental Herb** (Herbe Mental) | Cures Taunt / Encore / Disable / Attract / Heal Block the instant they're applied; single use |
| **Air Balloon** (Ballon) | Grants Flying-like immunity to Ground moves, terrain, and hazards; pops on the first hit taken |
| **Safety Goggles** (Lunettes Filtre) | Immune to powder moves and Sandstorm damage |
| **Protective Pads** (Pare-Effet) | The holder's contact moves ignore the target's contact-triggered effects (Rough Skin, Static, etc.) |
| **Clear Amulet** (Talisman Sain) | Blocks any stat drop inflicted by an opponent (self-inflicted drops still apply) |
| **Punching Glove** (Gant de Boxe) | ×1.1 damage on Punch-type moves; those moves lose their contact flag |
| **Throat Spray** (Spray Gorge) | +1 Sp. Attack after the holder uses a sound-based move; single use |
| **Metronome** (Métronome) | +10% damage per consecutive use of the same move, up to +100% at the 10th use; resets if the move changes |
| **Eject Button** (Bouton Fuite) | Teleports the holder back to its spawn zone after taking a hit it survives; single use |
| **Red Card** (Carton Rouge) | Teleports the attacker back to its spawn zone after it hits the holder; single use |

Sticky Hold (Glu, see abilities below) blocks all of these when the item is targeted for removal/theft/swap.

---

## Abilities (expanded)

**104 abilities** are now in the game. The table below lists notable additions from v2026.6.4 alongside the existing entries.

### Tier A abilities (new)

| Ability | Effect |
|---------|--------|
| **Hustle** (Téméraire) | ×1.5 Attack, ×0.8 accuracy on physical moves |
| **Rivalry** (Rivalité) | ×1.25 damage vs same-gender targets; ×0.75 vs opposite gender |
| **Tinted Lens** (Lentiteintée) | Not-very-effective moves deal normal damage (×1 instead of ×0.5 or ×0.25) |
| **Regenerator** (Régé-Force) | Restores 1/3 max HP at end of the turn the holder is replaced or faints |
| **Sniper** | Critical hits deal ×2.25 instead of ×1.5 |
| **Anger Point** (Colérique) | Raises Attack to +6 when the holder is critically hit |
| **Defiant** (Acharné) | +2 Attack when any of the holder's stats is lowered by an opponent |
| **Competitive** (Battant) | +2 Sp. Attack when any of the holder's stats is lowered by an opponent |
| **Oblivious** (Inconscient) | Immune to Attract and Taunt |
| **Scrappy** (Querelleur) | Normal and Fighting moves hit Ghost types normally |
| **Skill Link** (Multi-Coups) | Multi-hit moves always hit the maximum number of times |

### Tier B abilities (new)

| Ability | Effect |
|---------|--------|
| **Immunity** (Vaccin) | Cannot be poisoned |
| **Sand Spit** (Baigne Sable) | Summons Sandstorm when the holder is hit |
| **Snow Cloak** (Rideau Neige) | +20% evasion in Snow |
| **Rattled** (Phobique) | +1 Speed when hit by a Bug, Ghost, or Dark move |
| **Shed Skin** (Mue) | 30% chance to cure any major status condition at end of turn |
| **Hydration** | Cures any major status condition at end of turn if Rain is active |
| **Water Compaction** (Cuvette) | +2 Defense when hit by a Water move |
| **Ice Body** (Corps Gel) | Restores 1/16 max HP per turn in Snow |
| **Filter** (Écaille Spéciale) | Super-effective moves deal ×0.75 damage instead of full |
| **Drought** (Sécheresse) | Summons Sun when entering battle |

### Tier C abilities (new)

| Ability | Effect |
|---------|--------|
| **Overgrow** (Engrais) | ×1.5 to Grass moves when HP ≤ 1/3 |
| **Blaze** (Brasier) | ×1.5 to Fire moves when HP ≤ 1/3 |
| **Torrent** | ×1.5 to Water moves when HP ≤ 1/3 |
| **Swarm** (Essaim) | ×1.5 to Bug moves when HP ≤ 1/3 |
| **Solar Power** (Force Soleil) | ×1.5 Sp. Attack in Sun; loses 1/8 HP per turn in Sun |
| **Sand Force** (Force Sable) | ×1.3 to Rock, Ground, Steel moves in Sand |
| **Dry Skin** (Peau Sèche) | Restores 1/4 HP when hit by Water; takes ×1.25 from Fire; loses 1/8 HP in Sun, gains 1/8 in Rain |
| **Leaf Guard** (Feuille Garde) | Immune to status conditions in Sun |
| **Overcoat** (Envelocape) | Immune to weather damage and powder moves |
| **Iron Barbs** (Armurouillée) | Contact attackers lose 1/8 max HP |
| **Tangled Feet** (Pieds Confus) | +20% evasion while confused |
| **Swift Foot** (Pied Véloce) | ×1.3 accuracy (same as Compound Eyes) |
| **Soundproof** (Anti-Bruit) | Immune to sound-based moves |
| **Download** (Télécharge) | On battle start: +1 Sp. Attack if opponents' Sp. Defense is lower than their Defense (else +1 Attack) |
| **Wonder Skin** (Peau Miracle) | Status moves that target the holder have 50% accuracy |
| **Analytic** (Analyste) | ×1.3 damage when the holder acts after the target |
| **Stench** (Puanteur) | Contact moves have a 10% chance to flinch |
| **Poison Touch** (Suintement) | Contact moves have a 30% chance to poison the target |
| **Final Gambit** (Boom Final) | KO's the user; deals damage equal to the user's current HP to the target |
| **Infiltrator** | Moves bypass Reflect, Light Screen, and Substitute |

### New in v2026.7.1 (9 abilities)

| Ability | Effect |
|---------|--------|
| **Sheer Force** (Sans Limite) | Cancels the holder's secondary move effects for ×1.3 more power |
| **Serene Grace** (Sérénité) | Doubles the chance of the holder's secondary effects (capped at 100%) |
| **Mold Breaker** (Brise Moule) | Ignores the target's breakable defensive abilities |
| **Gluttony** (Gloutonnerie) | Eats pinch Berries at 50% HP instead of 25% |
| **Unnerve** (Tension) | Nearby enemies cannot eat their held Berries while the holder is active |
| **Damp** (Moiteur) | Blocks self-destruct moves (Explosion, Self-Destruct) and Final Gambit's recoil, from anywhere on the field |
| **Healer** (Cœur Soin) | 30% chance at end of turn to cure a major status condition on each ally within radius 2 |
| **Friend Guard** (Garde-Ami) | Allies within radius 2 take ×0.75 damage; stacks with Reflect/Light Screen (down to ×0.375 combined) |
| **Sticky Hold** (Glu) | The holder's item cannot be removed, stolen, swapped, or knocked off |

---

## Johto additions (Gen 2)

- **Prankster** (Farceur): the holder's status moves cost 25% less CT, so it acts again sooner. A status move boosted this way fails on a Dark-type enemy.
- **Quick Claw** (Vive Griffe): when the holder ends its turn, there are 3 chances in 16 that the turn's CT cost is halved. The item shows when it triggers.
- **Oran Berry** (Baie Oran): eaten at half HP or below, restores 10 HP.
- **Magic Bounce** (Miroir Magik): an enemy status move aimed at the holder, such as Thunder Wave (Cage-Éclair) or Confuse Ray (Onde Folie), bounces back at its caster. Traps laid on the ground are not bounced.
- **Plus**: special moves deal ×1.5 while an ally with Plus or Minus (Moins) stands within 2 tiles.
- **Telepathy** (Télépathe): the holder takes no damage from its allies' moves.
- **Frustration** and **Return** (Retour): fixed power 102.
- **Aeroblast** (Aéroblast) hits a single target up to 4 tiles away. **Eruption** (Éruption) hits every Pokemon within 2 tiles of the user, allies included, and is stronger the more HP the user has left.

## Weather

Weather is set by a move (Sunny Day, Rain Dance, Sandstorm, Snowscape) and lasts 5 turns (8 with Heat Rock). The slowest setter wins the **Weather War** — if two Pokemon set weather on the same turn, the slower one's weather takes effect.

### Effects table

| Weather | Triggered by | BP modifiers | Accuracy overrides | Other effects |
|---------|-------------|--------------|-------------------|---------------|
| **Sun** (Soleil) | Sunny Day / Zénith | Fire ×1.5, Water ×0.5 | — | No Freeze, Synthesis heals 2/3 HP, Solar Beam fires instantly (no charge) |
| **Rain** (Pluie) | Rain Dance / Danse-Pluie | Water ×1.5, Fire ×0.5 | Thunder / Hurricane: 100% accuracy | — |
| **Sandstorm** (Sable) | Sandstorm / Tempête de Sable | — | — | Rock +50% Sp. Def; 1/16 max HP damage per turn to non-Rock/Ground/Steel |
| **Snow** (Neige) | Snowscape / Poudreneige | — | Blizzard: 100% accuracy | Ice +50% Defense |

### Weather interactions

- **Solar Beam** charges for one turn normally; under Sun it fires on the same turn (no charge). Under Rain, Sand, or Snow its power is halved.
- **Weather Ball** changes type to match the active weather and doubles in power.
- **Synthesis** (Soin) heals 50% normally, 2/3 under Sun, 25% under other weather.
- **Cloud Nine** (Ciel Gris) suppresses all weather effects as long as the holder is active.
- **Chlorophyll** / **Swift Swim** / **Sand Veil** activate on the turn start and are announced in the battle log.

---

## One-Hit KO moves (v2026.7.1)

Four signature moves that KO the target outright on a successful hit — reimagined as tactical shapes rather than a single target.

| Move | Type | Shape | Accuracy |
|------|------|-------|----------|
| **Abîme** (Fissure) | Ground | Straight line, 3 tiles | 30% |
| **Guillotine** | Normal, contact | Single target | 30% |
| **Empal'Korne** (Horn Drill) | Normal, contact | Piercing line, 2 tiles | 30% |
| **Glaciation** (Sheer Cold) | Ice | Cone, 2 tiles | 30% if the user is Ice-type, 20% otherwise |

- The accuracy roll is **flat** — it ignores accuracy/evasion stages, accuracy-boosting abilities and items, Gravity, and weather. Locked-on targets are always hit.
- Hitting multiple targets (line/cone shapes) rolls the accuracy check **independently for each target** — a single cast can KO zero, one, or several Pokemon.
- **Counters**: **Sturdy** (Fermeté) grants total immunity (bypassed by Mold Breaker). **Focus Sash** (Ceinture Force) and **Endure** (Ténacité) leave the target at 1 HP. **Protect** / **Detect** (Protection / Détection) block it entirely. **Substitute** (Clonage) absorbs the hit. Standard type immunities apply (Ghost vs. Normal, Flying/Levitate vs. Ground), plus a special rule: **Ice-type Pokemon are immune to Glaciation**.

---

## Sacrifice & self-KO moves (v2026.7.1)

Moves where the user faints on purpose in exchange for a powerful effect.

| Move | Effect |
|------|--------|
| **Explosion** | Self-KO + large AoE damage centered on the user |
| **Explo-Brume** (Misty Explosion) | Same as Explosion, Fairy-type |
| **Souvenir** (Memento) | Self-KO + lowers the target's Attack and Sp. Attack by 2 stages |
| **Tout ou Rien** (Final Gambit) | Deals fixed damage equal to the user's current HP (Fighting-type, full type effectiveness applies); the user only faints if the hit actually connects |
| **Vœu Soin** (Healing Wish) | The game's **first revive move**. Targets any tile within range 3: a fainted ally is revived at 50% max HP, a living one is healed to 100% HP; either way, status conditions are cleared and the user faints |
| **Lien du Destin** (Destiny Bond) | Self-only volatile: if the user is KO'd before its next turn, whoever landed the finishing blow faints too |
| **Rancune** (Grudge) | Self-only volatile: if the user is KO'd by a move before its next turn, that move is permanently locked out for the attacker for the rest of the battle |

Explosion and Misty Explosion are blocked by **Damp** (Moiteur). The other self-KO moves in this family are **not** blocked by Damp — the user faints regardless once its effect resolves.

---

## Draws (v2026.8.2)

A battle normally ends the moment only one team still has a living Pokemon. It can also end in a **draw** — no winner declared — when every remaining team is wiped out within the same resolution.

- **Typical trigger**: a self-KO move — **Explosion**, **Explo-Brume** (Misty Explosion), or **Destruction** (Self-Destruct) — that finishes off the last standing opponent while the blast also brings its own user to 0 HP.
- **Also covers Lien du Destin** (Destiny Bond): if its user is KO'd before its next turn, whoever landed the finishing blow faints too. If that empties every remaining side, the battle is a draw rather than a win for the Pokemon that scored the last hit.
- **A verdict can only get worse within a resolution, never better**: if the engine first sees a winner (one side wiped out, others still standing) and a later KO in the *same* resolution then wipes out every other side too, the result downgrades to a draw. It never flips the other way, and the game never shows a winner and then corrects itself — once a result is shown, it is final.
- The end screen shows **"Draw"** with the message *"Double KO — nobody wins!"*, and the battle log records *"Double KO — it's a draw!"*.

---

## Held-item moves (v2026.7.1)

Twelve moves that steal, remove, swap, throw, or eat the target's held item.

| Move | Effect |
|------|--------|
| **Sabotage** (Knock Off) | ×1.5 damage if the target holds a removable item, then removes it |
| **Larcin** (Thief) | Damage + steals the target's item, only if the user is holding nothing |
| **Implore** (Covet) | Same as Larcin (different flavor) |
| **Tour de Magie** (Trick) | Swaps items with the target unconditionally (fails only if both sides are empty-handed) |
| **Passe-Passe** (Switcheroo) | Same as Trick |
| **Dégommage** (Fling) | Throws the user's held item at the target for damage (power depends on the item); some items add a secondary effect (Flame Orb burns, Toxic Orb badly poisons, King's Rock / Razor Fang flinch, a thrown Berry is eaten by the target) |
| **Picore** (Pluck) | Damage; if the target holds a Berry, the user eats it (and gets its effect) |
| **Piqûre** (Bug Bite) | Same as Pluck |
| **Calcination** (Incinerate) | Damage; destroys the target's Berry or Gem with no effect triggered |
| **Gaz Corrosif** (Corrosive Gas) | Removes the target's item entirely, no damage |
| **Recyclage** (Recycle) | Restores the user's own item after it was consumed |
| **Éructation** (Belch) | High-power move, usable only after the user has eaten a Berry this battle |

**Substitute** (Clonage) blocks the item-manipulation part of all these moves (damage still lands on the decoy normally). **Sticky Hold** (Glu) blocks any removal, theft, or swap targeting its holder.

---

## Move-copying moves (v2026.7.1)

| Move | Effect |
|------|--------|
| **Métronome** (Metronome) | Uses a random move from the entire implemented move pool |
| **Blabla Dodo** (Sleep Talk) | Uses a random move from the user's own moveset; usable only while asleep |
| **Mimique** (Mirror Move) | Repeats the target's last used move |
| **Photocopie** (Copycat) | Repeats the last move used by anyone on the field |
| **Copie** (Mimic) | Permanently replaces its own slot with the target's last used move |
| **Gribouille** (Sketch) | Same as Mimic |

For random picks (Metronome, Sleep Talk), the game reveals the **shape** of the rolled move on the grid before you aim — but hides its name until it resolves.

---

## Type-changing moves (v2026.7.1)

| Move | Effect |
|------|--------|
| **Conversion** | User becomes the type of the first move in its own moveset |
| **Conversion 2** | User becomes a type that resists the target's last used move |
| **Copie-Type** (Reflect Type) | User copies the target's current type(s) |
| **Détrempage** (Soak) | Target becomes pure Water-type |
| **Flamme Ultime** (Burn Up) | Fire-type damage move; on hit, the user loses its Fire typing for the rest of the battle (fails entirely if the user isn't Fire-type) |

These mutate a Pokemon's type **mid-battle** — badges in the info panel always reflect the current, effective type.

---

## Ability-manipulation moves (v2026.7.1)

| Move | Effect |
|------|--------|
| **Soucigraine** (Worry Seed) | Overwrites the target's ability with Insomnia and wakes it up |
| **Suc Digestif** (Gastro Acid) | Suppresses the target's ability for the rest of the battle |
| **Imitation** (Role Play) | The user copies the target's current ability |
| **Échange** (Skill Swap) | The user and target trade abilities |

If a target loses Levitate mid-battle this way while hovering over lava, deep water, or a trap, the consequences (drowning, burning, getting trapped) apply **immediately**.

---

## Stat-manipulation moves (v2026.7.1)

Moves that reset, copy, invert, or trade **stat stages** rather than raising or lowering them directly.

| Move | Effect |
|------|--------|
| **Buée Noire** (Haze) | Resets the stat stages of every Pokemon (allies, enemies, and the user) within radius 3 |
| **Boost** (Psych Up) | User copies the target's current stat stages |
| **Bain de Smog** (Clear Smog) | Poison-type damage move; resets the target's stat stages after the hit |
| **Renversement** (Topsy-Turvy) | Inverts all of the target's stat stages (a +2 becomes a −2) |
| **Permugarde** (Guard Swap) | User and target trade Defense and Sp. Defense stages |
| **Permuforce** (Power Swap) | User and target trade Attack and Sp. Attack stages |
| **Permuvitesse** (Speed Swap) | User and target trade their **raw Speed stat** (not just stages) |
| **Permucœur** (Heart Swap) | User and target trade all 7 stat stages |

Most of these are blocked by **Substitute** (Clonage) when used against an enemy target. Haze ignores Substitute (it's a field-wide reset, not a targeted debuff).

---

## Field-wide moves (v2026.7.1)

Large-scale effects, distinct from the smaller Field Terrain zones described above.

| Move | Effect |
|------|--------|
| **Gravité** (Gravity) | Radius-3 zone: Flying-type and levitating Pokemon inside are grounded (lose their Ground immunity), accuracy is boosted ×5/3 against defenders in the zone, and aerial moves (Fly, Bounce) are blocked for casters inside |
| **Zone Étrange** (Wonder Room) | Radius-3 zone: swaps Defense and Sp. Defense for any Pokemon inside during damage calculation |
| **Zone Magique** (Magic Room) | Radius-3 zone: neutralizes held item effects for any Pokemon inside (the item stays equipped, just inert). An Air Balloon (Ballon) holder inside touches the ground, but its balloon does not pop |
| **Vent Arrière** (Tailwind) | A single global directional wind (N/S/E/W) — not a zone. Any Pokemon on either team facing with the wind gains ×1.5 CT (acts more often) |

Gravity, Wonder Room, and Magic Room are posed like Field Terrains (re-casting on the same spot replaces it, elsewhere it coexists) and last 5 turns of the caster's clock with a ghost timer. Tailwind is unique and global — re-casting it replaces the direction and resets its duration.

Grounding by Gravity or Magic Room is judged tile by tile along a move: a hazard or a lava tile inside the zone counts, one outside it is flown over. Lava and deep water inside the zone are no longer offered as destinations. A grounded Flying-type also loses its type immunity to terrain and benefits from Grassy Terrain (Champ Herbu). Casting either zone on a Pokemon it grounds above lava or a hazard applies the effect at once.

As of v2026.7.3, Zone Magique correctly neutralizes five more held-item effects for anyone standing inside it: **Cape Obscure** (Covert Cloak, secondary-effect immunity), **Carapace Mue** (Shed Shell, trap immunity), **Accro Griffe** (Grip Claw, max trap duration), **Bande Étreinte** (Binding Band, doubled trap damage), and **Pierrallégée** (Float Stone, weight halving).

---

## Phazing moves (v2026.7.1)

This game has no bench, so canonical "switch the target out" moves eject them back to their own **spawn zone** instead.

| Move | Effect |
|------|--------|
| **Cyclone** (Whirlwind) | Ejects every enemy adjacent to the user, 0 damage |
| **Hurlement** (Roar) | Sound-based cone attack; ejects every enemy hit, 0 damage — pierces Substitute |
| **Projection** (Circle Throw) | Fighting-type contact damage, then ejects the target |
| **Anti-Air** (Smack Down) | See Utility-damage moves below — grounds a Flying target rather than ejecting it |

The ejected Pokemon keeps its stat stages and volatile statuses — this is a **repositioning**, not a full switch reset. If no safe tile is available in the target's spawn zone, the move fizzles for that target.

---

## Lock-in & multi-turn moves (v2026.7.1)

Moves that force the user to repeat the same attack for 2-3 turns.

| Move | Type | Lock-in |
|------|------|---------|
| **Mania** (Thrash) | Normal | 2-3 turns → self-Confusion |
| **Danse Fleurs** (Petal Dance) | Grass | 2-3 turns → self-Confusion |
| **Colère** (Outrage) | Dragon | 2-3 turns → self-Confusion |
| **Grand Courroux** (Raging Fury) | Fire | 2-3 turns → self-Confusion |
| **Brouhaha** (Uproar) | Normal, sound | 3 turns, no Confusion; a mobile radius-3 aura prevents (and wakes up) sleeping Pokemon nearby |
| **Ball'Glace** (Ice Ball) | Ice | Snowball clone of Rollout — no lock-in, power and range increase with consecutive casts |

On this tactical grid, only the **move choice** is locked — you can still move and re-target freely each turn during the lock-in, and the player picks a new target every turn just like Taunt or Encore.

---

## Priority & timing moves (v2026.7.1)

This game has no move priority system — turn order runs entirely on Charge Time. This family reinterprets priority-flavored canon moves through other mechanics.

| Move | Mechanic |
|------|----------|
| **Bluff** (Fake Out) | Usable only on the user's very first action of the battle; guaranteed flinch |
| **Escarmouche** (First Impression) | Usable only on the user's very first action of the battle; high power |
| **Coup Bas** (Sucker Punch) | Only lands if the target's most recent action was an attack — otherwise it whiffs (CT is still spent) |
| **Mitra-Poing** (Focus Punch) | Charges for a turn; any direct hit taken during the charge cancels the attack |
| **Bec-Canon** (Beak Blast) | Charges for a turn; the user burns anyone who makes contact with it during the charge, without canceling the attack (no Gen 1 learner yet) |
| **Carapiège** (Shell Trap) | Charges for a turn; only fires if the user takes a **physical** hit during the charge, hitting everyone (allies included) in a radius-1 zone (no Gen 1 learner yet) |

---

## Crit-focused moves (v2026.7.1)

| Move | Effect |
|------|--------|
| **Puissance** (Focus Energy) | +2 persistent crit stages on the user |
| **Affilage** (Laser Focus) | Guarantees a critical hit on the user's very next offensive move |
| **Cri Draconique** (Dragon Cheer) | +1 crit stage for an ally (+2 if that ally is Dragon-type) |
| **Yama Arashi** (Storm Throw) | Fighting-type damage move that always crits |
| **Dark Lariat** (Darkest Lariat) | Dark-type damage move that ignores the target's Defense and Sp. Defense stat boosts |

Effects that force a critical hit are still blocked by **Battle Armor** / **Shell Armor** (Coque Armure / Muscle Coque) on the target.

---

## Utility-damage moves (v2026.7.1)

| Move | Effect |
|------|--------|
| **Faux-Chage** (False Swipe) | Normal-type damage move that can never knock out — always leaves at least 1 HP |
| **Croc Fatal** (Super Fang) | Deals damage equal to half the target's **current** HP; can KO |
| **Ruse** (Feint) | Hits even through Protect / Detect |
| **Anti-Air** (Smack Down) | Rock-type damage move; permanently grounds a Flying-type or levitating target (removes Ground immunity, cancels an in-progress Fly/Bounce charge) |
| **Poursuite** (Pursuit) | Deals double damage when it lands on a target's exposed back (stacks with the universal back-attack bonus, for ×2.3 total) |
| **Corps Perdu** (Vital Throw) | Never misses |

---

## Buff & status moves (v2026.7.1)

| Move | Effect |
|------|--------|
| **Malédiction** (Curse) | If the user is Ghost-type: sacrifices 50% of its own max HP to inflict an unlimited 25%-per-turn damage-over-time curse on a target within range 3. Otherwise: self-buff, −1 Speed / +1 Attack / +1 Defense |
| **Bâillement** (Yawn) | The target falls asleep at the **start of its following turn**, giving it one last action first |
| **Cognobidon** (Belly Drum) | Sacrifices 50% of the user's max HP to max out its Attack (+6 stages) instantly |
| **Acupression** (Acupressure) | +2 stages to one randomly chosen combat stat (Attack, Defense, Sp. Attack, Sp. Defense, or Speed) — targetable on the user or an ally |
| **Attraction** (Attract) | Infatuates a target of the opposite gender |
| **Vol Magnétik** (Magnet Rise) | Full levitation for 5 turns — immune to Ground moves, floats over lava, deep water, and ground traps. Canceled early by Gravity or by being grounded (Smack Down); if it expires over hazardous terrain, the terrain effect applies immediately |

---

## Grid-targeting moves (v2026.7.1)

Reinterpretations of canonical "redirect the opponent's attention" moves for the tactical grid.

| Move | Effect |
|------|--------|
| **Par Ici** (Follow Me) | Every enemy within a radius-4 diamond around the user turns to face the user, exposing their back to the user's allies |
| **Poudre Fureur** (Rage Powder) | Same as Follow Me, plus it's a powder move (blocked by Grass-type targets, Overcoat, and Safety Goggles) |
| **Après Vous** (After You) | An ally within range 3 is promoted to act **immediately next** in the turn order |
| **Interversion** (Ally Switch) | The user and an ally within range 3 swap positions; terrain effects (lava, deep water, traps) re-trigger at both arrival tiles |

---

## Transform & Imposter (v2026.7.2)

**Morphing** (Transform) turns the user into a full copy of the target: same species, same base stats, same current stat stages, the target's four moves (each with 5 PP), the same ability, and the same typing. The copy lasts **until the end of the battle** — it does not wear off after a set number of turns.

- HP is not copied: the user keeps its own current and max HP.
- Held items, status conditions, and volatile effects on the user are untouched by transforming.
- Copying a Pokemon that is behind a Substitute, or that is already transformed, fails silently.

**Imposteur** (Imposter) is the ability version: the instant its holder enters battle, it automatically Transforms into the nearest living enemy on the grid — no move slot required. It will not trigger a second time once already transformed, and it refuses to copy a target whose own ability is Imposter (to avoid an infinite mirror loop).

**Métamorph** (Ditto) is the sole carrier of Imposter in the current roster: base 48 in every stat, Normal type, and a single move — Morphing — until it copies an opponent.

---

## Ring-outs (v2026.7.2)

Some maps let you win a fight by simply shoving an enemy off the battlefield instead of chipping through its HP.

**The Wall** (Le Mur) is a 16×16 pyramidal ice arena built around this idea: a raised ice plateau (height ≈4) dominates the center, with sheer cliffs on most sides and only two ramps (at the map's east and west edges) offering safe passage up or down.

A knockback move — **Draco-Queue** (Dragon Tail), **Coud'Krâne** (Skull Bash), or **Draco-Charge** (Dragon Rush) — used near the plateau's edge can turn a normal hit into a KO in two ways:

- **Fall from height**: knocking a target off the plateau applies the standard fall-damage table (see [Height and elevation](#height-and-elevation)) — a drop of 4 levels or more (the plateau's full height) is an instant KO.
- **Ice slide chain reaction**: since the plateau and its surroundings are covered in ice, a target that lands on ice after a knockback keeps sliding in the same direction (see [Terrain](#terrain)) until it hits an obstacle, collides with another Pokemon, or reaches the map edge — often extending a modest 1-tile shove into a long slide that carries it off a ledge.

**Immunities**: Ice-type and Flying-type Pokemon never slide on ice and are immune to fall damage, making them the safest picks for aggressive play near the edges of The Wall.

---

## Powder move immunity (v2026.7.3)

Grass-type Pokemon shrug off every **powder move** — Poudre Dodo (Sleep Powder), Para-Spore (Stun Spore), Poudre Toxik (Poison Powder), Spore, and the rest of the family have no effect on them at all, matching the games' canon rule. This stacks with the existing item/ability immunities: Lunettes Filtre (Safety Goggles) and Envelocape (Overcoat) already blocked powder moves regardless of type.

---

## Defense Curl power scaling (v2026.7.3)

**Boul'Armure** (Defense Curl) now doubles the power of **Roulade** (Rollout) and **Ball'Glace** (Ice Ball) for the rest of the battle once used. This stacks multiplicatively with the moves' own rolling-snowball scaling (power doubles every consecutive successful hit, from 30 up to 480) — so a Boul'Armure user can push a fully-snowballed Roulade or Ball'Glace up to **960 power**.

---

## Resuming a battle in progress (v2026.8.1)

If your browser tab reloads or the game gets dropped from memory mid-fight (common on mobile when the screen locks), a **Resume battle** entry appears on the main menu the next time you open the game.

Nothing about the battle's state is saved directly — no HP, no positions, no gauges. Instead, the game saves the **sequence of actions** taken so far, together with the random seed the battle started with, and on resume **replays every action from scratch** on a freshly created battle. Because it's the exact same rules re-running the exact same inputs, everything comes back identical: HP, Charge Time gauges, hazards on the ground, status counters, held-item and ability reveals (see the Hidden enemy information section above), multi-turn lock-ins — down to the last detail.

A few notes:

- The combat log is rebuilt in full on resume, so you can scroll back through everything that happened before the interruption.
- A save is only offered if it can actually be replayed: if the game has been updated since it was written, or the fight already ended, the entry doesn't appear and the old save is discarded rather than risking a broken replay.
- A Pokemon whose gender was left unset in the Team Builder is now drawn from the battle's own random seed rather than a fresh dice roll, so its gender (which matters for **Attract**/Attraction) can no longer change if you resume the same fight later.

---

## Play online (v2026.9.1)

You can battle other players from your own browser, no account and no game server required: the two (or more) browsers connect directly to each other. Available for duels or free-for-all, from 2 to 12 players.

- **Create or join with a 5-character code.** Whoever creates the game claims the host seat and gets a short code to share however you like (Discord, text, etc.); everyone else types it in to claim the next open seat.
- **There's no separate lobby screen.** The waiting room *is* the team screen: the shared code is displayed there, everyone builds and locks in their team, and marks themselves "Ready" before the host can start the battle.
- **Placement is simultaneous and hidden.** Instead of placing Pokemon one at a time in turn order, every player places their whole team at once, unseen by anyone else, within a 90-second window. Whatever is left unplaced when the window closes is placed automatically, so a slow connection never costs you the match.
- **Getting knocked out doesn't end your game.** If your last Pokemon faints in a battle with more than two teams, you get a choice: keep watching the rest of the fight with a free camera, or head back to the main menu. If you keep watching, you can still open the battle menu at any time. It no longer warns that your turn timer is running, since you no longer have a turn.
- **The game rides out a bad connection.** If you get disconnected, the other players wait for you to reconnect and rejoin exactly where the fight left off. If the host is the one who leaves, another seat quietly takes over hosting — nobody has to restart the game.

## Random map (v2026.9.1)

Setting the map to **Random** on the team screen means nobody knows the battlefield until the fight actually begins — not even the player who set it. In an online game, this applies to everyone at the table: the map is drawn once, the moment the battle starts, and everybody sees the same result.

## AI targeting in free-for-all (v2026.9.1)

With three or more teams on the field, the AI no longer treats every rival equally: targets belonging to the team with the most health remaining (as a fraction of their max, not raw numbers) get a small bonus to how attractive they look, while targets on the weakest team get a small penalty. Every other team is unaffected.

It's a soft nudge, not a pile-on: the bias only breaks ties between otherwise similar targets. A guaranteed KO or a solid type advantage on a different target still wins outright, and when all teams are roughly equally healthy, nobody in particular gets singled out.

## AI difficulty (v2026.9.2)

Every computer-controlled seat has its own **AI difficulty**, set on the team selection screen, in solo play and online alike. Default is **Medium**. In an online game, only the **host** can change the AI seats' difficulty.

| Difficulty | What it aims for |
|---|---|
| **Easy** | A child should be able to beat it. |
| **Medium** | Someone who knows their types, positioning, abilities and items should be able to beat it. |
| **Hard** | Real tactical and strategic challenge. |

The difference isn't randomness — it's what the AI actually pays attention to. Easy estimates its own damage with a rough formula that assumes an average opponent, ignoring type effectiveness, abilities, items and stat stages, so it can send a Ground move at a Flying-type in plain sight. Medium reads real damage and finishes off a weakened target instead of piling on setup moves. Hard additionally weighs how risky a tile is before moving there, sets up ring-outs, and already knows an unrevealed opponent's held item and ability.

## Sound and music (v2026.10.4)

Battles have sound, and the settings panel gives each kind of sound its own volume:

- **Overall volume**, which sits above all the others.
- **Effects**: attack hits, moves and cries.
- **Battle music**.
- **Menu music**.
- **Interface**: button and menu sounds.

Every volume has its own mute, so you can silence one kind of sound and find the others untouched. The **Cry at turn start** setting chooses whose Pokemon cry when their turn begins: none, only yours, or all.

In the menus, you can pick which **menu music theme** plays from a list of themes. For battle music, the host of a game picks it on the team screen: Random, Medley, or a specific track.

## Attack visual effects (v2026.10.4)

Attacks are drawn with visual effects chosen by **move family** (and type), so a move looks like what it does. The hit lands exactly on impact, with a brief pause for weight.

## Battle speed (v2026.10.4)

The **Battle speed** setting in the settings panel has two values: **Normal** and **Instant**, which plays animations and the pauses between events much faster.

The battle menu is also available in AI vs AI battles.

## Random team reveal (v2026.9.3)

A side set to **Random** doesn't have its team drawn when you set it — the team is drawn the moment the battle actually starts. Until then, there's simply no team to show, on the team screen or anywhere else.

This applies to **every side**, including AI-controlled ones, and the same way whether you're playing solo, hot-seat, or online.

## Replaying a battle (v2026.11.1)

Any finished battle can be shared and watched again. The replay is played back from the recorded actions, so the fight always unfolds exactly as it did.

- **Sharing.** On the victory screen, the **Replay** section lets you **copy a code** (a block of text starting with `PTR2.`) or **download a file**. Send either to a friend however you like. There is no shareable link: the game is embedded on itch.io, which does not pass a link's parameters on to it.
- **Watching.** From the main menu, choose **Watch a replay**, paste the code or load the file, and start. The playback bar lets you jump back to the start, step to the previous or next action, play and pause, and pick a speed: ×0.5, ×1, ×2 or ×4.
- **Nothing is hidden.** A replay reveals every Pokemon's held item, ability and moves, and the game warns you before you share it.
- **Local and online.** Both can be replayed. Forfeits, absences and departures are replayed at the same moment as in the fight, so in a game with three players or more the replay carries on after the forfeit, up to the real winner. A 1v1 game that was interrupted because the two players' games no longer agreed has no replay.
- **Codes survive updates.** A code keeps working after a game update, as long as the update does not change how that battle plays out. Before playback the game checks that every action leads to the same result as in the original fight; if an update changed it (damage, an ability, a species' stats), the code is refused with a message rather than replayed wrongly. Codes starting with `PTR1.` (before this change) can no longer be replayed.
- **Pasting.** A code pasted with quotes around it, between backticks or inside a code block (as Discord does) is accepted.
