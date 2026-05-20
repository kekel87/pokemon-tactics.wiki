🇫🇷 [Français](Feuille-de-route) | 🇬🇧 **English**

# Roadmap

What is playable now, what is in progress, and what is coming to Pokemon Tactics.

---

## What you can play right now

The full battle system is up and running:

- **81 playable Pokemon** — all Gen 1 final evolutions + legendaries (Ditto not yet implemented)
- **Team Builder**: pick 6 Pokemon, assign ability, nature, held item, 4 moves, Stat Points (SP). Import/export Showdown format
- **8 thematic maps** with varied terrain (tall grass, lava, ice, deep water, swamp...)
- **Map selection screen** with a live isometric preview
- **Charge Time system**: dynamic turns where faster Pokemon act more often
- **Predictive CT timeline** (next 24 turns, FFX-style)
- **Height and elevation**: multi-level terrain with attack bonuses, penalties, and fall damage
- **3D line of sight**: obstacles and walls block ranged attacks
- **9 terrain types** with distinct effects (ice slides, lethal lava landings...)
- **Facing**: +15% damage from behind, -15% from the front
- **Move undo** before attacking
- **147 moves** covering 9 targeting patterns (single, cone, line, cross, zone, slash, dash, blast, self)
- **Full 18-type chart** with STAB, immunities, and double weaknesses
- **Status conditions**: burn, poison, badly poisoned, paralysis, freeze, sleep, confusion, seeded, trapped
- **Stat stages** (-6 to +6)
- **Defensive moves**: Protect, Counter, Mirror Coat, Endure, and more
- **Friendly fire** on all AoE moves
- **52 abilities** (Intimidate, Levitate, Multiscale, Natural Cure, Pressure, Guts, Trace, Compound Eyes...)
- **25 natures** with ±10% stat modifiers
- **22 held items** (Choice Band, Leftovers, Life Orb, Focus Sash, Rocky Helmet, Salac Berry...)
- **Stat Points** (1 SP = 8 EVs, 66 total / 32 per stat cap)
- **Weather system**: Sun, Rain, Sandstorm, Snow with move BP/accuracy/defense modifiers
- **Pokemon genders** (♂/♀/genderless) with gender-aware abilities (Cute Charm)
- **AI** with 3 difficulty levels, hazard avoidance, and intelligent pathfinding
- **Local hot-seat multiplayer** for 2 to 12 players (human or AI per team)
- **Damage preview** before confirming attacks
- **Battle animations** (contact, ranged, charge)
- **Battle log**
- **Zoom and camera pan**

---

## Phase 4 — In progress

The current focus is completing Phase 4 (full Pokemon gameplay depth):

- Advanced mechanics: Field effects (Grassy / Electric / Psychic / Misty Terrain), Light Screen / Reflect, Trick Room, two-turn charge moves (Dig, Fly), Substitute, control moves (Disable, Encore, Taunt)
- More moves, abilities, and items to cover the full Gen 1 learnset

---

## What's coming next

### Phase 5 — Babylon.js renderer (deferred after Phase 7)

A full visual overhaul replacing the current Phaser 4 isometric renderer with Babylon.js 2D-HD (sprites on 3D extruded terrain, style Tactics Ogre PSP / Triangle Strategy). Deferred until after online multiplayer is shipped.

### Phase 7 — Online multiplayer

- **Online battles** via WebSocket
- **Improved victory screen** with match recap (turns, KOs, MVP)
- **Speed controls** to skip or fast-forward animations
- **Interactive tutorial** for new players
- **Controller support**

### Phase 8 — Balance

- **Advanced AI** for sharper tactical decisions
- **Headless simulation mode** for automated balance testing
- **Balance passes** based on data and player feedback

### Phase X — Social features

- **Replay sharing** via URL with a built-in viewer
- **Daily challenge** (same battle seed for everyone)
- **End-of-match screenshot**

### Quality of life

- **Scaled sprites** based on Pokemon size
- **Sound effects and music**
- **Visual effects** (particles, shadows, lighting)
- **Camera rotation** (4 angles)
- **Auto-save**
- **Tooltips** for type matchups on hover

---

## Long-term ideas

- **Mega Evolutions** (Phase 9 — pending PMDCollab sprite availability)
- **Generations 2–9** (874 remaining Pokemon, planned after Gen 1 is fully polished)
- **Story / Adventure mode**
- **Alternative victory conditions** (capture the flag, king of the hill, etc.)
- **Draft and ban phase** for competitive play
- **3D Pokemon models** (post-Babylon renderer)
