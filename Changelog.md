🇫🇷 [Français](Changelog-FR) | 🇬🇧 **English**

# Changelog

Player-focused version history. For technical details, see the GitHub Releases.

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
