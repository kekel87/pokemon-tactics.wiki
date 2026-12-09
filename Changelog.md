🇫🇷 [Français](Changelog-FR) | 🇬🇧 **English**

# Changelog

Player-focused version history. For technical details, see the GitHub Releases.

---

## v2026.12.1 — December 9, 2026

### What's New

- Generation 2 (Johto) joins Battle mode: 98 new Pokémon in the picker (Gen 2 tab), each with a full moveset and its base ability. Cross-generation evolutions work (Crobat (Nostenfer), Espeon (Mentali), Umbreon (Noctali), Pichu and more).
- Generation 3 (Hoenn) joins Battle mode: 135 new Pokémon in a new Gen 3 tab, including the starters, legendaries and links with earlier generations (Azurill into Marill, Wynaut (Okéoké) into Wobbuffet (Qulbutoké)).
- 46 new moves and 37 new abilities across the two generations, such as Eruption (Éruption), Head Smash (Fracass’Tête), Sacred Fire (Feu Sacré), Pickpocket, Magic Bounce (Miroir Magik), Heavy Metal and Protean (Protéen).
- 12 new held items, including new berries (Figy (Figuy), Wiki, Mago, Aguav (Gowav), Iapapa (Papaya)), Deep Sea Tooth (Dent Océan), Deep Sea Scale (Écaille Océan), Sea Incense (Encens Mer) and Soul Dew (Rosée Âme).

### Improvements

- The initial download is lighter: the sprite package is 40.7 MB, down from 60.4 MB, even with 233 more Pokémon.

---

## v2026.11.2 — November 8, 2026

### What's New

- Replay codes now keep working after game updates, so a replay you saved or shared still plays back in newer versions.

### Bug Fixes

- Magic Room (Zone Magique) now also switches off Light Clay (Lumargile) and Terrain Extender (Champ'Duit), and Air Balloon (Ballon) is neutralized under it too, with flying judged tile by tile.
- Loading a replay that cannot be played now brings you back to the menu with a clear message.

---

## v2026.11.1 — November 4, 2026

### What's New

- **Share a replay of your battle.** When a fight ends, copy its replay code or download it as a file and send it to friends. They paste the code (or load the file) from the main menu to watch the battle play out again, with a playback bar: back to the start, previous and next action, play and pause, and a speed from ×0.5 to ×4. It works for local and online battles alike, and games that ended by a player giving up are replayed too.

### Bug Fixes

- Wide Guard (Garde Large) is now blocked by walls: an ally behind a wall is no longer covered. It also only protects against attacks coming from the right direction, like Protect (Abri), instead of stopping every area attack.
- Heat Rock (Roche Chaude) now lengthens the Sun set by Drought (Sécheresse), and no longer lengthens any weather when its holder is inside a Magic Room (Zone Magique).

---

## v2026.10.4 — October 13, 2026

### What's New

- Battles now have sound: attack hits, moves, cries and interface sounds, plus battle music and menu music, with separate volume sliders for each type of sound.
- Attacks have new visual effects, drawn by move family, and the hit now lands exactly on impact. A new battle speed setting lets you speed up fights.

### Improvements

- You can choose which music theme plays in the menus.
- Loading is lighter.

### Bug Fixes

- A Pokemon that has transformed now keeps its new look when a battle is resumed.
- The in-battle menu is now available in AI vs AI battles.
- In online battles, an eliminated player who keeps watching can now open the battle menu at any time.

---

## v2026.10.3 — October 6, 2026

### Improvements

- Random teams are now fair: they only draw fully evolved Pokemon with a proper competitive build, and always follow team-building rules (no duplicate held items, no two Pokemon from the same family). Applies to both quick battles and the random-team button in My Teams.

### Bug Fixes

- On phones and tablets with a controller, mouse or keyboard plugged in, the controls legend now shows button hints and the camera row.
- On phones, the highlight ring around the ability in Inspect mode no longer spills over the HP bar.

---

## v2026.10.2 — October 5, 2026

### What's New

- **Tooltips for abilities, held items and effects.** Hover, tap or press L3, in battle and in the team builder.
- **Edit your team from team selection.** No need to leave the lobby, even online.

### Improvements

- Eviolite works on any Pokemon that can still evolve.
- The move tooltip says what modifies a move's power.

### Bug Fixes

- Intimidate is now blocked by the abilities and items that should stop it.

---

## v2026.10.1 — October 4, 2026

### What's New

- **The game is now available in Spanish.** Menus, battle log, tooltips, team builder and maps are all translated, and Pokemon, moves, abilities and items use their official Spanish names. If your browser is set to Spanish, the game opens in Spanish.

### Improvements

- You can switch language mid-battle again, from the in-battle Settings menu. The whole screen switches at once, battle log included.
- Water, sand, snow and swamp now slow you down less. Each one cuts how far you can move on that turn by a set fraction, instead of taking tiles away step by step. Swamp no longer leaves a Pokemon stuck in place.
- Move data updated to the latest Pokémon Champions; several Pokemon gain new moves.

### Bug Fixes

- Movement and attack ranges are visible again on water, swamp, deep water and lava tiles.

---

## v2026.9.3 — September 19, 2026

### Bug Fixes

- **You can play online again from mobile data and public wifi.** Some networks were blocking players from connecting to each other — the game now works around it on its own.

### Improvements

- A "Random" side no longer shows its team in the lobby — the team is drawn when the battle starts.
- On the Play Online screen, you can type or paste a room code straight away, without clicking the field first.

---

## v2026.9.2 — September 18, 2026

### What's New

- **Pick how good the AI is, seat by seat.** Easy, Medium or Hard on every computer-controlled slot, in solo play and online. Until now every battle ran the weakest AI without saying so.

### Improvements

- The AI plays smarter: it stops repeating the same move over and over, and finishes off a weakened Pokemon instead of buffing itself.
- The battle log keeps the whole battle and stays where you scrolled it.
- On an online opponent's turn, hovering their Pokemon shows where it can still move.

### Bug Fixes

- Combat buttons no longer shrink too small to tap on a phone.

---

## v2026.9.1 — September 16, 2026 — Online Multiplayer & Random Maps

### What's New

- **Play online.** Create a game, share the 5-character code, and battle other players right in the browser — no account, nothing to install. Duels or free-for-all, from 2 to 12 players.
- **Random map.** Set the map to Random and nobody knows the battlefield until the battle starts — not even you.

### Improvements

- The map is now chosen in a pop-up from the team screen, so you can look at the battlefield without leaving your team behind.
- The victory screen tells the story: the winning team with fainted Pokemon greyed out, the number of turns, and how long the battle ran.
- Damage preview moved to the team screen, next to Auto placement — it is now set per battle, and both are remembered for the next one.
- In a free-for-all, the AI plays the table: it leans on whoever is in the lead and eases off whoever is trailing, instead of treating every opponent alike.
- The back button and your phone's back gesture now step back one screen instead of leaving the game.

### Bug Fixes

- Fixed menus and dialogs that could stay on screen after being dismissed.
- Fixed a few map names showing in the wrong language.

---

## v2026.8.2 — August 29, 2026 — Touch, Keyboard & Gamepad Controls

### What's New

- **The game is now playable end to end on touch, keyboard and gamepad.** Tap a tile to act, pinch to zoom, tap the compass to rotate the camera; or drive a board cursor, browse every menu and confirm/cancel from a keyboard or a controller — with on-screen prompts that switch to match whatever you last used. Cancel is now reachable from every cancellable phase (five of the six had no way out on touch).
- **New Controls screen** — rebind keyboard keys and gamepad buttons on two slots per action, with live key capture, automatic conflict swapping, per-section reset and persistence. Non-standard pads (Switch Pro on Firefox) work once mapped there.
- **New in-battle menu**, opened with Start, Escape or the ☰ button — Resume, Settings, Controls, Restart, Forfeit, and Quit, which returns you to the main menu while keeping the battle resumable. Also available during the placement phase.
- **Redesigned team selection screen** — battle formats are now an always-visible row instead of a dropdown, Human/AI is a two-state toggle showing both options, and every player slot opens its own team picker. The Team Builder and all of its pickers are now fully usable with a controller.
- **Attack tooltips now show effective values.** Power and accuracy are struck through and recomputed for the current weather, the terrain under the caster, Charge, Helping Hand and move morphs (Weather Ball, Terrain Pulse), with a separate note when Burn is halving your physical damage.
- **Battles can now end in a draw** when both sides go down in the same resolution — an Explosion or Self-Destruct that takes out the last opponent no longer hands the win to the attacker.

### Improvements

- Camera panning is now available on keyboard: numpad 8/2/4/6 (remappable), with Shift + arrow keys as a fallback for laptops without a numpad.
- Controls are discoverable without a manual — a camera legend sits next to the compass, and every battle-screen button and scrollable list (turn order, battle log) now displays its key or button underneath.
- Battle interface spacing and rounded corners now scale with the interface font, so the action menu, turn order and tooltips stay proportionate on large and 4K displays.

### Bug Fixes

- Fixed the controller focus jumping back to "Back" every time you changed the battle format on the team selection screen.
- Fixed two French action labels missing their accents ("Déplacement", "Annuler déplacement").

---

## v2026.8.1 — August 19, 2026 — Combat Preview, Hidden Enemy Info & Mobile Support

### What's New

- **Combat preview panel**: confirming an attack now shows the predicted damage range in HP and % of health, a KO verdict ("KOs", "Can KO", "Leaves ~X %"), effective accuracy, crit chance, secondary-effect chance, a ghost segment on the target's health bar, a friendly-fire warning, and modifier chips (type effectiveness, back attack, height, terrain) — with chevrons to cycle through every target caught in the blast
- **Tile info panel**: hovering any tile now names its terrain and altitude, its movement cost, the status or damage-over-time it inflicts, its type bonus and immunities, plus every hazard layer, field terrain and global zone standing on it
- **Richer ally panel**: your Pokemon now show their types, effective stats (with stat-stage changes), ability and nature
- **Hidden enemy information**: enemy HP now reads as a percentage only, and their held item and ability stay hidden behind `???` until they give themselves away in play (Leftovers healing, Intimidate on entry, Static paralyzing…). The battlefield itself stays fully visible — what you lack is knowledge of the opposing set, not sight of it
- **Enriched attack tooltip**: recoil, drain and self-KO are now spelled out, alongside the numeric Charge Time cost (with the Pressure surcharge), the named type and the chance of each secondary effect; type display is now consistent and fully translated everywhere in the UI
- **Aura rings on the ground**: the 6 auras (Reflect, Light Screen, Mist, Safeguard, Perish Song, Uproar) now draw a permanent coloured ring around their zone that follows its caster and stacks when several overlap — no more hovering each caster to find out what a tile is protected by. Uproar also gets its own health-bar badge
- **Mobile support**: the whole interface now scales down to phones in landscape (with a "rotate your screen" prompt in portrait), plus a fullscreen toggle, an installable app (web manifest and icons), and a screen wake lock so the display no longer sleeps mid-battle
- **Resume an in-progress battle**: if the tab is reloaded or dropped by the phone, a "Resume battle" entry on the main menu restores the fight exactly where it stopped — positions, HP, gauges, hazards and combat log included
- 6 new showcase sets (209 total) built around False Swipe, Feint, Smack Down, Pursuit, Vital Throw, and Attract

### Improvements

- Smarter AI: it now moves on purpose to line up ring-out knockbacks, and avoids parking on a ledge when an enemy can eject it
- Menu screens are now remembered across a reload, so the app reopens where you left it

### Bug Fixes

- Magic Room now suppresses every remaining held-item effect (Assault Vest, Air Balloon, Safety Goggles, Big Root, Loaded Dice, Razor Fang, King's Rock, Throat Spray, Mental Herb, Choice lock, Fling…)
- Mobile layout fixes: the timeline no longer overflows, action menu and turn indicator scale with the screen, touch targets keep a usable size, and the placement screen labels no longer hide under the gesture bar
- Pokemon genders left unset in the Team Builder are now drawn from the battle seed, so they can no longer change when a battle is resumed

---

## v2026.7.3 — July 23, 2026 — Liquid Terrain, Voxel Decorations & Height Range

### What's New

- Attacks fired from higher ground now gain extra range (up to +2 tiles when shooting downhill)
- Grass-type Pokemon are now immune to powder moves (Sleep Powder, Stun Spore, Poison Powder, etc.)
- Defense Curl now doubles the power of Rollout and Ice Ball while active (stacks with their rolling snowball)
- Water and lava tiles now render as translucent, sunken basins — grounded Pokemon wade into shallow water or sink into deep water, while flyers hover above; surfaces animate with shimmer, glow and ripples, with foam along the shoreline
- Map decorations are now real 3D voxel props that sway in the wind
- 51 missing Gen 1 pre-evolutions now have correct French and English names

### Improvements

- Camera zoom now snaps through 3 discrete levels with smooth easing
- Held items now display their official item icon in the info panel instead of a generic emoji
- Team Builder pickers now search across both French and English names, tolerant of accents and typos
- Weather effects now show crisp vector icons
- Smarter AI: it now weighs the time cost of its actions (no more spamming slow, weak attacks when a KO is on the table) and better values item-disrupting moves against high-value targets

### Bug Fixes

- Flying Pokemon now transition smoothly between flight and walking at tile boundaries, and rest correctly depending on terrain (grounded on land, hovering over liquids)
- Multi-hit contact moves now stop if the attacker faints partway through (contact recoil)
- Life Orb recoil is now applied once per attack instead of once per hit
- Magic Room now correctly disables more held-item effects while a Pokemon stands inside it
- The compass indicator now keeps a fixed size and position on screen
- Removed leftover half-block rendering artifacts on liquid tiles

---

## v2026.7.2 — July 18, 2026 — Transform, Ring-Outs & Gen 1 Complete

### What's New

- **Transform is here** — Ditto joins the roster with the Transform move and the Imposter ability. On copy, it becomes the target: same species, stats, moves, ability, and typing for the rest of the battle (Imposter triggers automatically on entry).
- **New map: The Wall** — a pyramidal ice arena built around ring-outs. Knockback moves (Dragon Tail, Skull Bash, Dragon Rush) can shove a Pokemon off the plateau or send it sliding across the ice into a wall, a hazard, or straight off the edge for a KO.
- **Gen 1 content is essentially complete** — added the last 9 learnable moves (Spit Up, Swallow, Upper Hand, Venom Drench, Moonlight, Morning Sun, Guard Split, Steel Beam, Hail) and the last 7 abilities (Harvest, Unburden, Arena Trap, Neutralizing Gas, Frisk, Forewarn, Anticipation), plus a batch of new held items. Every roster Pokemon now has its full kit.
- **14 new ready-to-play sets** — signature competitive builds like a Belly Drum Snorlax, a Focus Punch Primeape, a Sucker Punch Gengar, and a Fake Out Kangaskhan, playable straight from the set list.

### Improvements

- **Smarter AI across the board** — a three-pass overhaul teaches the AI dozens of tactics it used to ignore: it now hunts ring-outs on The Wall (knockback into a fall or ice slide = KO), climbs for high-ground damage, values stat manipulation, item disruption, self-KO gambits, redirection, ability manipulation, healing and revival moves, and speed/field control instead of just picking the biggest raw hit.
- **Broader team-building** — new held items (Focus Band, Loaded Dice, Float Stone, trap-boosting items, and more) and multi-ally buff moves (Howl, Magnetic Flux) open up new strategies.

---

## v2026.7.1 — July 11, 2026 — 500 Moves, One-Hit KOs & Item Interactions

### What's New

This is a huge content release: the move roster crosses the **500-move milestone** (411 → 500), with **89 new moves** across a dozen new families, plus **9 new abilities** and **12 new held items**.

- **One-hit KO moves** — Fissure (Abîme), Sheer Cold (Glaciation), Guillotine, and Horn Drill (Empal'Korne), reimagined as tactical shapes (line, cone, single). They flat-out KO on hit, with a full set of counters: Sturdy (Fermeté) grants immunity, Focus Sash (Ceinture Force) / Endure (Ténacité) leaves the target at 1 HP, Protect (Protection) blocks, Substitute (Clonage) absorbs it.
- **Sacrifice & self-KO moves** — Explosion, Misty Explosion (Explo-Brume), Memento (Souvenir), Final Gambit (Tout ou Rien), plus the game's **first revive move**, Healing Wish (Vœu Soin) — brings a fainted ally back at 50% HP, or fully heals a living one. Destiny Bond (Lien du Destin) and Grudge (Rancune) punish whoever KOs the user.
- **Held-item moves (12)** — steal, knock off, swap, fling, or devour the target's held item: Knock Off (Sabotage), Thief (Larcin), Covet (Implore), Trick (Tour de Magie), Switcheroo (Passe-Passe), Fling (Dégommage), Pluck (Picore), Bug Bite (Piqûre), Incinerate (Calcination), Corrosive Gas (Gaz Corrosif), Recycle (Recyclage), and Belch (Éructation).
- **Move-copying moves** — Metronome (Métronome) and Sleep Talk (Blabla Dodo) fire a random move (the board reveals the picked move's shape before you aim, without spoiling its name); Mirror Move (Mimique), Copycat (Photocopie), Mimic (Copie), and Sketch (Gribouille) copy an opponent's last move.
- **Type-changing moves** — Conversion, Conversion 2, Reflect Type (Copie-Type), Soak (Détrempage), and Burn Up (Flamme Ultime) change a Pokemon's typing mid-battle.
- **Ability-manipulation moves** — Worry Seed (Soucigraine), Gastro Acid (Suc Digestif), Role Play (Imitation), and Skill Swap (Échange) overwrite, suppress, copy, or trade abilities on the fly.
- **Stat-manipulation moves** — Haze (Buée Noire), Psych Up (Boost), Clear Smog (Bain de Smog), Topsy-Turvy (Renversement), Guard Swap (Permugarde), Power Swap (Permuforce), Speed Swap (Permuvitesse), and Heart Swap (Permucœur) to reset, copy, invert, or trade stat boosts.
- **Field-wide moves** — Gravity (Gravité), Wonder Room (Zone Étrange), and Magic Room (Zone Magique) as large radius-3 zone effects, plus Tailwind (Vent Arrière) as a global wind effect.
- **Phazing moves** — Whirlwind (Cyclone), Roar (Hurlement), and Circle Throw (Projection) eject a target back toward its spawn zone.
- **Lock-in & multi-turn moves** — Thrash (Mania), Petal Dance (Danse Fleurs), Outrage (Colère), and Raging Fury (Grand Courroux) lock you into 2-3 turns of self-locking rampage; Uproar (Brouhaha) adds an anti-sleep aura; Ice Ball (Ball'Glace) is a snowball clone of Rollout.
- **Priority & timing moves** — Fake Out (Bluff), First Impression (Escarmouche), Sucker Punch (Coup Bas), plus reactive charge moves that arm when hit: Focus Punch (Mitra-Poing), Beak Blast (Bec-Canon), Shell Trap (Carapiège).
- **Crit-focused moves** — Focus Energy (Puissance) and Laser Focus (Affilage) for extra crit stages, Storm Throw (Yama Arashi) for a guaranteed crit, Dark Lariat (Darkest Lariat) to ignore the target's defensive boosts, and Dragon Cheer (Cri Draconique) to boost an ally's crit chance.
- **Utility-damage moves** — False Swipe (Faux-Chage, never KOs), Super Fang (Croc Fatal, halves current HP), Feint (Ruse, hits through Protect), Smack Down (Anti-Air, grounds Flyers), Pursuit (Poursuite, double damage from behind), and Vital Throw (Corps Perdu, never misses).
- **Buff & status moves** — Curse (Malédiction), Yawn (Bâillement), Belly Drum (Cognobidon), Acupressure (Acupression), Attract (Attraction), and Magnet Rise (Vol Magnétik, levitate for 5 turns, floating over lava, deep water, and traps).
- **Grid-targeting moves** — Follow Me (Par Ici), Rage Powder (Poudre Fureur), After You (Après Vous), and Ally Switch (Interversion), reinterpreted for the tactical grid.

**New abilities (9)**: Sheer Force (Sans Limite), Serene Grace (Sérénité), Mold Breaker (Brise Moule), Gluttony (Gloutonnerie), Unnerve (Tension), Damp (Moiteur), Healer (Cœur Soin), Friend Guard (Garde-Ami), Sticky Hold (Glu).

**New held items (12)**: Assault Vest (Veste de Combat), Big Root (Grosse Racine), Mental Herb (Herbe Mental), Air Balloon (Ballon), Safety Goggles (Lunettes Filtre), Protective Pads (Pare-Effet), Clear Amulet (Talisman Sain), Punching Glove (Gant de Boxe), Throat Spray (Spray Gorge), Metronome (Métronome), Eject Button (Bouton Fuite), Red Card (Carton Rouge).

### Bug Fixes

- Fixed the type-effectiveness text overlapping the damage number on multi-hit / secondary hits.
- Fixed the charge-up preview showing incorrectly for moves that skip their charge turn in harsh sunlight (e.g. Solar Beam under sun).

---

## v2026.6.4 — June 22, 2026 — Gen 1 Complete, 92 Items, 95 Abilities & New Mechanics

### What's New

- **Full Generation 1 roster** — all 150 playable Pokemon, including every pre-evolution previously missing (Ditto excluded). Each pre-evolution's movepool is derived from its official learnset.
- **92 held items** (42 → 92 in total) — the held item system is now a full strategic layer:
  - **Type-boosting items (18)**: elemental plates and incenses grant ×1.2 to the matching type
  - **Anti-type Berries (18)**: each halves super-effective damage from one type; consumed on hit
  - **Pinch Berries (4)**: raise a stat by +1 when HP drops to 25% or below
  - **Status-cure Berries (7)**: cure a specific status condition at end of turn
  - **Reaction items (4)**: Bulb, Cell Battery, Snowball, Luminous Moss — raise a stat when hit by a matching type
  - **Weather rocks (3)**: Damp Rock, Smooth Rock, Icy Rock extend their respective weather from 5 to 8 turns
  - **Terrain seeds (4)**: Electric, Grassy, Psychic, Misty Seeds boost a stat when triggered on the matching field
  - **Accuracy items**: Wide Lens (+10% accuracy), Zoom Lens (+20% if acting after the target)
  - **Evasion items**: Bright Powder and Lax Incense (−10% incoming accuracy)
  - **Flinch items**: King's Rock and Razor Fang (+10% flinch chance on any move without a built-in flinch)
  - **Other**: Toxic Orb, Muscle Band, Wise Glasses, Shell Bell
- **95 abilities** (52 → 95 in total) — 42 new Generation 1 abilities added across three tiers:
  - *Tier A* (Hustle, Rivalry, Tinted Lens, Regenerator, Sniper, Anger Point, Defiant, Competitive, Oblivious, Scrappy, Skill Link)
  - *Tier B* (Guts [Cœur de Coq], Cute Charm [Lumiattirance], Immunity, Sand Spit [Baigne Sable], Snow Cloak [Rideau Neige], Rattled [Phobique], Shed Skin [Mue], Hydration, Water Compaction [Cuvette], Ice Body [Corps Gel], Filter [Écaille Spéciale], Sacred Heart [Cœur Noble], Drought [Sécheresse], Stolid [Impassible])
  - *Tier C* (Overgrow, Blaze, Torrent, Swarm, Solar Power [Force Soleil], Sand Force, Dry Skin [Peau Sèche], Leaf Guard [Feuille Garde], Overcoat [Envelocape], Iron Barbs [Armurouillée], Tangled Feet [Pieds Confus], Swift Foot [Pied Véloce], Soundproof [Anti-Bruit], Download [Télécharge], Wonder Skin [Peau Miracle], Rattled [Agitation], Analytic, Stench [Puanteur], Poison Touch [Suintement], Final Gambit [Boom Final], Infiltrator)
  - All abilities are selectable in the Team Builder for any Pokemon that naturally has them
- **Ground traps** — new move category: lay traps one tile at a time, creating a minefield over several turns; traps trigger when an enemy steps onto a trapped tile:
  - Spikes (Picots) — entry damage (1/8, 1/6, or 1/4 HP depending on layers)
  - Stealth Rock (Pièges de Roc) — type-effectiveness-scaled entry damage
  - Toxic Spikes (Pics Toxik) — poisons (1 layer) or badly poisons (2 layers) on entry
  - Sticky Web (Toile Gluante) — lowers Speed by 1 on entry
  - Tour Rapide (Rapid Spin) and Anti-Brume (Defog) clear nearby traps
- **Distorsion (Trick Room)** — creates a static diamond zone (Manhattan radius 3) for 5 turns of the caster's clock. Inside the zone, action order is reversed: slow Pokemon act before fast ones. Stepping in or out changes your position in the timeline, making it a persistent tactical choice throughout the battle.
- **Delayed and countdown moves**:
  - **Prescience (Future Sight)** — targets a tile (range 4); strikes everything within 1 tile of that spot 2 turns later; offense is locked at cast time, defense recalculated on landing
  - **Requiem (Perish Song)** — attaches a 3-turn countdown to all Pokemon within the caster's mobile aura (radius 2); any Pokemon whose counter reaches 0 is KO'd, including the caster
  - **Balance (Pain Split)** — instantly averages HP between the caster and the target
  - **Effort (Endeavor)** — sets the target's HP to the caster's HP (only if the target has more)
  - **Coup d'Main (Helping Hand)** — grants an adjacent ally a ×1.5 boost to their very next offensive move
- **Control moves**:
  - **Possessif (Imprison)** — enemies can no longer use any move that the caster also knows; the effect ends if the caster faints
  - **Dissonance Psy (Psychic Noise)** — Psychic Special 75, Cone pattern; pierces Substitute (sound-based); applies a 2-turn Heal Block on hit (blocks healing moves and incoming heals)
  - **Dépit (Spite)** — inflicts a one-time CT penalty on the target (their next action costs 350 extra CT); blocked by Substitute
- **New variable-power moves**:
  - **Hommage Posthume (Last Respects)** — power multiplied by (1 + number of fainted allies)
  - **Branchicrok (Fishious Rend)** and **Prise de Bec (Bolt Beak)** — deal double damage against a target that has not acted since the caster's last turn

### Improvements

- **Directional Dash** — new movement option: dash in any of the 4 cardinal directions without targeting an enemy. Complements the existing hit-and-run moves.
- **Roulade (Rollout) snowball** — damage and range increase with each consecutive turn the move is used.
- **Attack preview colors** are now aligned by intent — tooltip and ground highlight always match.
- **Cursor cleanup** — a single voxel highlight replaces the multi-variant cursor.

### Bug Fixes

- KO animation now waits for the damage animation to finish before playing.
- Coup d'Main and Requiem indicators now appear as badges in the info panel instead of icons on the HP bar.
- Double K.O. is now correctly resolved as a draw instead of crashing the battle.

### Distribution

- Gen 1 sprites are shipped as a 3-file bundle, keeping the game well under itch.io's 1000-file limit.
- Asset paths switched to relative, fixing broken rendering on itch.io and GitHub Pages.

---

## v2026.6.3 — June 16, 2026 — Babylon.js Renderer & Camera Rotation

### What's New

- **New Babylon.js rendering engine** — the battle now runs on a full 3D isometric engine (Babylon.js 8). Pokemon sprites are 2D-HD billboards placed on extruded 3D terrain, giving a crisper and more readable picture than the previous flat renderer. Units behind elevated terrain stay visible as a coloured silhouette (X-ray effect) so you never lose track of your team.
- **Camera rotation** — press **← / →** to rotate the view by 90° steps. Use all four angles to look around hills, pillars, and other terrain features that would otherwise block your view.
- **Full-window display** — the game now fills the entire browser window and adapts automatically to any screen size, on desktop and mobile alike.

---

## v2026.6.2 — June 12, 2026 — Field Terrains, Healing Moves & Reaction Moves

### What's New

- **New field terrain system**: certain moves now paint a terrain zone (radius 3 diamond) that stays in place while the caster moves. Standing in a zone changes how moves behave — boosts, healing, status immunity, and a dash-blocking barrier.
- **4 terrain-setting moves**: Grassy Terrain (Champ Herbu), Electric Terrain (Champ Électrifié), Misty Terrain (Champ Brumeux), Psychic Terrain (Champ Psychique).
  - *Grassy*: heals 1/16 HP/turn + Grass-type moves boosted
  - *Electric*: sleep immunity + Electric-type moves boosted
  - *Misty*: status and confusion protection + Dragon moves halved
  - *Psychic*: blocks dash moves + Psychic-type moves boosted
- **6 terrain-reactive moves**: Grassy Glide (Gliss'Herbe), Rising Voltage (Monte-Tension), Expanding Force (Vaste Pouvoir), Misty Explosion (Explo-Brume), Terrain Pulse (Champlification), Nature Power (Force Nature).
- **11 healing moves** (new support/healer role): Soft-Boiled (E-Coque), Slack Off (Paresse), Ingrain (Racines), Aqua Ring (Anneau Hydro), Heal Pulse (Vibra Soin), Life Dew (Fontaine de Vie), Wish (Vœu), Aromatherapy (Aromathérapie), Strength Sap (Vole-Force), Dream Eater (Dévorêve), Pollen Puff (Boule Pollen).
- **17 reaction-based moves** (damage scales with recent battle events): Avalanche, Revenge (Vendetta), Assurance, Alluring Voice (Voix Envoûtante), Burning Jealousy (Feu Envieux), Echoed Voice (Écho), Round (Chant Canon), Rage Fist (Poing de Colère), Retaliate (Vengeance), Stomping Tantrum (Trépignement), Snore (Ronflement), Last Resort (Dernier Recours), Charge (Chargeur), Beat Up (Baston), Grass/Fire/Water Pledge (Aire d'Herbe / Aire de Feu / Aire d'Eau).
- **Held item Terrain Extender (Champ'Duit)**: extends field terrain duration from 5 to 8 turns.
- **2 new moves**: Beat Up (Baston), Mud Bomb (Boue-Bombe).

### Improvements

- Sleeping Pokemon that know a sleep-only move (Snore / Ronflement) now get a restricted turn instead of being fully skipped.
- Terrain zones display a colored outline, glow effect, and an on-field turn counter.

---

## v2026.6.1 — June 5, 2026 — 354 Moves, Substitute & Advanced Mechanics

### What's New

- **Over 180 new moves added** — the move roster nearly doubled, now reaching **354 moves**
- **Substitute** (Clonage) — spend HP to create a decoy that absorbs hits, status conditions, and stat drops. Sound-based moves bypass it
- **Taunt** (Provoc) — force a target to use only attacking moves for 3 turns; status, setup, and support moves are blocked
- **Encore** — lock a target into repeating its last used move for the next few turns
- **Disable** (Entrave) — block one of the target's moves, making it unusable for several turns
- **Conditional-power moves** whose damage scales with battle state: Facade (Façade), Payback (Représailles), Venoshock (Choc Venin), Acrobatics (Acrobatie), Stored Power (Force Ajoutée), Electro Ball (Boule Élek), Gyro Ball (Gyroballe), Brine (Saumure), Wring Out (Essorage), Water Spout (Giclédo), and more
- **Weight-based moves**: Low Kick (Balayage), Grass Knot (Nœud Herbe), Heavy Slam (Tacle Lourd), Heat Crash (Tacle Feu) — power scales with the weight difference between attacker and target
- **Stat-swapping moves**: Body Press (Bodypress) deals damage using the user's Defense instead of Attack; Foul Play (Tricherie) uses the target's Attack stat
- **Signature and advanced moves**: Psyshock (Choc Mental), Psystrike (Onde Mentale), Freeze-Dry (Lyophilisation) (super-effective against Water regardless of its type), Triple Axel (Triple Axe), High Jump Kick (Saut de Pied), Axe Kick (Coup de Pied Axe)

### Improvements

- New loading screens with a progress bar and rotating gameplay tips
- Sandbox: control both sides manually, set Accuracy/Evasion stat stages, pick moves via cards

### Bug Fixes

- English move names no longer show raw internal slugs (e.g. rock-slide, confuse-ray)
- Fixed black screen when entering a battle and the map preview failing to appear
- Fixed font flash overflowing the menu buttons on first load

---

## v2026.5.2 — May 23, 2026 — Barriers, Charge Moves & Hit-and-Run

### New moves

- **Reflect** (Protection) — posts a mobile Reflect aura (r3 around the caster). Physical moves deal ×0.5 damage to the caster and any ally within the radius. The aura follows the caster when they move. Lasts 5 turns (8 with Light Clay).
- **Light Screen** (Mur Lumière) — same as Reflect but for Special moves.
- **Brick Break** (Casse-Brique) — ×2 damage against the caster of a Reflect or Light Screen aura, and immediately destroys all their active auras. Deals normal damage (still reduced by screens if applicable) against protected allies who are not the caster.
- **Baton Pass** (Relais) — transfers all 7 stat stages (Attack, Defense, Sp. Atk, Sp. Def, Speed, Accuracy, Evasion) to an adjacent ally, then resets the caster's stages to 0. Negative stages transfer too. Status moves from allies bypass Protect and Wide Guard.
- **Skull Bash** (Tête de Masse) — 2-turn charge. Turn 1: caster raises its Defense by 1 stage. Turn 2: fires a 130-power Normal physical attack.
- **Sky Attack** (Tranche-Ciel) — 2-turn charge. Turn 2: 140-power Flying physical attack with an increased critical hit ratio and a 30% chance to cause Flinch.
- **Razor Wind** (Tranche-Vent) — 2-turn charge. Turn 2: 80-power Normal special attack with an increased critical hit ratio, hitting a Cone (r3) in front of the caster.
- **U-turn** (Demi-Tour) — Bug Physical 70. Strike a target within r1, then retreat to any free tile within r4 of your current position. Retreat is cancelled if the attack misses or is blocked by Protect.
- **Volt Switch** (Échange Volt) — Electric Special 70. Same as U-turn but non-contact and hits from up to r2.
- **Flip Turn** (Demi-Tour Aqua) — Water Physical 60. Same as U-turn, contact, r1 hit.

### New mechanics

- **Aura barriers (Reflect / Light Screen)** — unlike in standard Pokemon, screens are mobile: the aura follows the caster around the battlefield. Allies within r3 (Manhattan distance) of the caster benefit from the damage reduction. Move outside the radius and you lose the protection until you move back in. Criticals ignore screen reductions.
- **Hit-and-run targeting** — U-turn, Volt Switch, and Flip Turn introduce a 2-phase UI: first pick the target, then pick your retreat tile (highlighted in cyan). If no retreat tile is free, the Pokemon stays in place.
- **Flinch** — new volatile status. A Pokemon that flinches loses its Move and Action for that turn, but may still choose a facing direction.
- **Charge state indicator** — a persistent ⚡ icon now appears on a charging Pokemon's HP bar during the charge turn, so you can always see at a glance who is winding up.

### Improvements

- Move tooltips now display a "2-turn charge" tag on all 11 charge moves, with a "(instant in Sun)" note for Solar Beam.
- The info panel shows a "Charging {move}" badge when a Pokemon is in its charge turn.
- **Move IDs normalized** to kebab-case throughout the codebase (no change to gameplay).
- **Sandbox Studio revamped** — new layout with a playable Dummy opponent; ideal for testing mechanics hands-on.

### Distribution

- **itch.io page live** — [kekel87.itch.io/pokemon-tactics](https://kekel87.itch.io/pokemon-tactics) — automatically updated on every release.
- GitHub Pages still available at [kekel87.github.io/pokemon-tactics](https://kekel87.github.io/pokemon-tactics).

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

- **22 held items**: Choice Band (Ceinture Choix), Choice Scarf (Foulard Choix), Choice Specs (Lentilles Choix), Leftovers (Restes), Life Orb (Orbe Vie), Focus Sash (Ceinture Force), Expert Belt (Ceinture Expert), Rocky Helmet (Casque Gonflé), Weakness Policy (Police Faiblesse), Scope Lens (Lentilles Portée), Sitrus Berry (Baie Sitrus), White Herb (Herbe Blanche), Black Sludge (Boue Noire), Flame Orb (Orbe Flamme), Salac Berry (Baie Salace), Normal Gem (Gemme Normale), Heat Rock (Roc Chaleur), Leek (Poireau), Thick Club (Os Épais), Light Ball (Ballon Lumineux), Heavy-Duty Boots (Bottes Glissantes), Eviolite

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
