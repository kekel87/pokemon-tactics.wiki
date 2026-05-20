🇫🇷 [Français](Changelog-FR) | 🇬🇧 **English**

# Changelog

Player-focused version history. For technical details, see the GitHub Releases.

---

## v2026.5.1 — May 20, 2026 — Full Gen 1 Roster + Team Builder

### Roster

- **81 playable Pokemon** — all Gen 1 final evolutions (Venusaur/Florizarre, Charizard/Dracaufeu, Blastoise/Tortank...) plus the three legendary birds (Articuno/Artikodin, Zapdos/Électhor, Moltres/Sulfura), Mewtwo, Mew, and all other final-stage Gen 1 species. Ditto (Métamorph) is **not yet playable**.
- **Gender system**: Pokemon are now ♂, ♀, or genderless according to their official gender ratios. Shown with colored symbols in the info panel.

### Team Builder

- **Full Team Builder UI**: from the main menu, create and save teams with up to 6 Pokemon each
- For each slot: pick the **species**, **ability**, **held item**, **nature**, **4 moves**, and distribute **Stat Points** (SP)
- **OP Set presets** (1–3 per Pokemon) apply a full competitive set in one click
- **Pokemon Showdown import/export**: paste a Showdown team to import, or copy your team to share it
- Auto-save to browser localStorage with a 1-second "Saved" indicator
- At team selection: choose a saved team or generate a random one; at placement, sub-pick which Pokemon to deploy

### Abilities (Talents)

- **52 abilities** implemented — every Pokemon has one passive ability that activates automatically
- Highlights: Intimidate (Intimidation), Levitate (Lévitation), Multiscale (Multiécaille), Natural Cure (Soin Naturel), Guts (Cran), Trace (Calque), Pressure (Pression), Compound Eyes (Œil Composé), Magic Guard (Garde Magique), Cute Charm (Joli Sourire) with gender check, Flash Fire (Torche), Water Absorb (Absorb'Eau), Volt Absorb (Absorb'Volt), Moxie (Macho), No Guard (Aucun Garde), and more

### Natures

- **25 natures** with ±10% stat modifiers (HP is never affected). Set in the Team Builder.

### Held Items

- **22 held items**: Choice Band (Ceinture Choix), Choice Scarf (Foulard Choix), Choice Specs (Lentilles Choix), Leftovers (Restes), Life Orb (Orbe Vie), Focus Sash (Ceinture Focale), Expert Belt (Ceinture Expert), Rocky Helmet (Casque Gonflé), Weakness Policy (Police Faiblesse), Scope Lens (Lentilles Portée), Sitrus Berry (Baie Sitrus), White Herb (Herbe Blanche), Black Sludge (Boue Noire), Flame Orb (Orbe Flamme), Salac Berry (Baie Salace), Normal Gem (Gemme Normale), Heat Rock (Roc Chaleur), Leek (Poireau), Thick Club (Os Épais), Light Ball (Ballon Lumineux), Heavy-Duty Boots (Bottes Glissantes), Eviolite

### Stat Points (SP)

- EVs replaced by **Stat Points** in the UI: 1 SP = 8 EVs, total cap 66, per-stat cap 32. IVs fixed at 31.
- Four preset builds per Pokemon: Physical Sweeper, Special Sweeper, Physical Tank, Special Tank

### Weather

- **Full weather system**: Sun (Soleil), Rain (Pluie), Sandstorm (Tempête de Sable), Snow (Neige)
- Move power modifiers: Fire/Water ×1.5 or ×0.5 depending on weather
- Accuracy overrides: Thunder/Hurricane 100% in Rain, Blizzard 100% in Snow
- Defense bonuses: Rock +50% Sp. Def in Sand, Ice +50% Defense in Snow
- Sandstorm deals 1/16 HP per turn to non-Rock/Ground/Steel types
- Solar Beam charges for one turn — fires immediately in Sun, power halved in Rain/Sand/Snow
- Weather Ball changes type and doubles power under active weather
- **Weather War**: when two Pokemon set weather on the same turn, the slower one's weather wins
- Heat Rock extends Sun duration from 5 to 8 turns
- Chlorophyll / Swift Swim / Sand Veil abilities activate under matching weather

### Bug fixes

- Camera no longer drifts off-screen in 12v1 or rapid-turn scenarios
- Map selection preview was showing a black screen — fixed
- Hyper Fang accuracy was inconsistent across test runs — fixed
- 10 Pokemon (Pidgey line, Rattata line, Spearow, Fearow, Paras, Parasect, Weedle, Kakuna) were missing level-up and TM moves — fixed in data pipeline
- Kangaskhan (Kangourex) gender ratio corrected to female-only

---

## v2026.4.3 — April 25, 2026 — Terrain & Elevation

### New maps

- **8 thematic maps** to battle on: Simple Arena, Dense Forest, Cramped Cave, Active Volcano, Swamp, Dunes and Ruins, Pontoon Archipelago, and Tundra
- Every map supports all team formats (1v1, 2v2, 3v3, up to 12 teams) with dedicated spawn zones per format
- **Tundra**: an open snowy plain with an ice corridor, scattered boulders, and decorations

### Map selection

- **Map selection screen** with a live isometric preview — hover over a map to see it rendered in real time before you jump in
- Each map shows its description, size, and tags (terrain, difficulty)

### Terrain and elevation mechanics

- **Full terrain system**: 9 terrain types with gameplay effects (tall grass, ice, water, deep water, magma, lava, sand, snow, swamp)
- **Height and elevation**: multi-level tiles with damage bonuses and penalties based on height advantage
- **Fall damage**: being knocked down deals 33% / 66% / instant KO depending on the drop
- **3D line of sight**: obstacles and walls now block ranged attacks as you'd expect
- **Decorations**: trees and boulders rendered at height — obstacles in front of your Pokemon automatically fade out so you can always see your team

### Interface and visuals

- **Dynamic occlusion**: sprites hidden behind a raised obstacle become semi-transparent automatically
- **Cursor variants** that adapt to the current action (move, attack, select)
- **Alt+click** to select a tile underneath an elevated obstacle

### Charge Time (CT) turn system

- **CT system**: each Pokemon builds CT points based on Speed — the first to 1000 acts
- **Predictive CT timeline**: 24 scrollable slots showing the turn order ahead (FFX-style)
- When you aim an attack, the timeline recalculates your next turn based on that move's cost
- Powerful attacks drain your gauge further — a real strategic cost to big hits

### Facing and positioning

- **Facing modifiers**: +15% damage from behind, -15% from the front
- **Move undo**: cancel your movement before attacking (Fire Emblem-style)

### Champions status rules

- Paralysis: 12.5% chance to lose the turn (instead of 25%)
- Freeze: 25% thaw chance per turn, maximum 3 turns
- Sleep: 2--3 turns (3 turns slightly more likely)

### AI improvements

- **Hazard avoidance**: the AI now avoids magma, lava, and swamp unless the Pokemon is immune
- **BFS pathfinding**: the AI uses proper pathfinding to evaluate movement — no more walking toward enemies that are behind impassable walls
- **CT-aware**: the AI factors in CT cost when choosing an attack
- **Traversal immunities**: Flying and Ghost types correctly pass through obstacles

### Bug fixes

- Water tiles were appearing transparent — fixed

---

## v2026.4.2 — April 7, 2026

### What's New

- Team-colored health bars — each team has its own color (blue vs red) instead of generic green/yellow/red
- Improved damage preview — better visibility on all team colors
- New keyboard shortcuts — Space to end turn, C to recenter camera
- Fixed AI vs AI battle — victory screen now displays correctly

### Improvements

- White border on status badges for better readability

---

## v2026.4.1 — April 6, 2026

### First public release

- **20 playable Pokemon** from Generation 1, each with 4 tactical moves (73 moves total)
- **Isometric grid combat** with 9 targeting patterns (single, cone, line, cross, zone, slash, dash, blast, self)
- **Full type chart** (18 types) with STAB, immunities, and super effective damage
- **Status conditions**: burn, poison, badly poisoned, paralysis, freeze, sleep, confusion, seeded, trapped
- **Stat stages** (-6 to +6) with Swords Dance, Calm Mind, Growl, and more
- **Defensive moves**: Protect, Detect, Counter, Mirror Coat, Endure, Wide Guard, Quick Guard, Metal Burst
- **AI opponents** with 3 difficulty levels (easy, medium, hard)
- **Hot-seat multiplayer** for 2 to 12 players (human or AI per team)
- **Team selection** with randomize, manual pick, and AI toggle
- **Manual or automatic placement** on the battlefield
- **Move+Act system** (FFTA-style): one movement + one action per turn
- **Individual initiative** based on Speed stat
- **Friendly fire** on all AoE moves
- Damage preview showing min--max before confirming attacks
- Battle animations by move category (contact, ranged, charge)
- Battle log with colored messages
- Zoom (3 levels) and camera pan controls
