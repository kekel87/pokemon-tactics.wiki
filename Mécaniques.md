🇫🇷 **Français** | 🇬🇧 [English](Mechanics)

# Mécaniques

Cette page décrit les règles détaillées du jeu pour les joueurs qui veulent comprendre comment fonctionne chaque système.

---

## Formule de dégâts

Basée sur la formule Pokemon Gen 5+, adaptée au contexte tactique. Tous les Pokemon sont niveau 50 avec 31 IV. Les natures appliquent ±10% sur deux stats (PV exclus). Les Points de Stat affinent les stats jusqu'à 32 PS par stat.

```
Dégâts = ((2 × Niveau / 5 + 2) × Puissance × (Atk / Def) / 50 + 2)
         × STAB × Efficacité × Hasard
```

| Modificateur | Valeur | Condition |
|---|---|---|
| **STAB** | ×1.5 | Le type de la capacité correspond au type du lanceur |
| **Efficacité** | ×0, ×0.25, ×0.5, ×1, ×2, ×4 | Tableau des types 18×18 |
| **Brûlure** | ×0.5 sur l'Attaque | Si le lanceur est brûlé (capacités physiques seulement) |
| **Hasard** | ×0.85--1.00 | Variance aléatoire de ±15% à chaque attaque |

Le jeu affiche toujours une **fourchette de dégâts min--max** avant que vous confirmiez une attaque.

### Modificateurs supplémentaires

| Modificateur | Valeur | Condition |
|---|---|---|
| **Avantage en hauteur** | +10% par niveau | L'attaquant est plus haut que la cible |
| **Désavantage en hauteur** | -10% par niveau | L'attaquant est plus bas que la cible |
| **Plafond hauteur** | +50% / -30% | Maximum applicable |
| **Dos** | +15% | L'attaque arrive dans le dos du défenseur |
| **Face** | -15% | L'attaque arrive de face |
| **Bonus terrain** | +15% | Type de la capacité correspond au terrain de l'attaquant |
| **Protection (Reflect)** | ×0.5 | Cible dans r3 d'un allié lanceur de Protection (capacités physiques) |
| **Mur Lumière (Light Screen)** | ×0.5 | Cible dans r3 d'un allié lanceur de Mur Lumière (capacités spéciales) |
| **Coup critique** | Perce les écrans | Les critiques ignorent toujours la réduction des barrières |

---

## Système Charge Time (CT)

Le CT est le système de tour par défaut. Il s'inspire de Final Fantasy Tactics Advance et FFX.

### Principe

Imaginez une course où tous les Pokemon avancent en même temps sur une piste de 1000 mètres. Le premier à arriver joue. Après son action, il recule (plus ou moins selon ce qu'il a fait) et la course reprend.

- Un **Pikachu** (Vitesse 90) avance de ~90 points par tick
- Un **Ronflex** (Vitesse 30) avance de ~45 points par tick

Pikachu agira donc environ **deux fois plus souvent** que Ronflex.

### Coût des actions (baisse de jauge après avoir joué)

| Action | Coût CT |
|---|---|
| Attendre (ne rien faire) | 350 |
| Bouger seulement | 400 |
| Attaque avec PP 20 | 500 |
| Attaque avec PP 16 | 600 |
| Attaque avec PP 12 | 700 |
| Attaque avec PP 8 | 900 |
| Bouger + Attaquer | Coût move + coût attaque - 150 |

Les attaques puissantes (puissance ≥ 70) ont un coût minimum plus élevé :

| Puissance | Coût minimum |
|---|---|
| ≥ 70 | 600 |
| ≥ 90 | 700 |
| ≥ 110 | 900 |

### Conséquences stratégiques

- **Attendre** (Wait) vide peu la jauge : utile pour **doubler** un ennemi qui vient d'agir
- **Hâte / Agility** (+2 vitesse) peut vous faire passer de 1 tour pour 1 ennemi à 2 tours pour 1
- **Vent Glacé** et autres baisses de Vitesse sont bien plus punitifs qu'en mode tours fixes
- Ne pas bouger quand vous attaquez coûte moins cher : positionnez-vous à l'avance

### La timeline

La **timeline CT** à gauche de l'écran montre une **séquence prédictive des 24 prochains tours**. Quand vous visez une attaque, la timeline se recalcule pour montrer où vous jouerez après avoir utilisé cette capacité. Le Pokemon actif est mis en évidence avec une bordure colorée.

---

## Hauteur et relief

### Déplacement vertical

La grille isométrique supporte des cases à différentes hauteurs.

- **Montée de 0.5 niveau max** : tout le monde peut gravir une demi-case (animation Hop)
- **Montée de plus de 0.5** : impossible sans rampe
- **Descente** : toujours libre (Hop si la différence est grande, Walk sur les rampes)
- **Type Vol** : jamais bloqué par la hauteur, aucun surcoût

### Dégâts de chute

Quand un Pokemon est projeté vers une case plus basse (knockback, dash) :

| Hauteur de chute | Dégâts |
|---|---|
| 1 niveau ou moins | Aucun dégât |
| 2 niveaux | 33% des PV max |
| 3 niveaux | 66% des PV max |
| 4 niveaux ou plus | K.O. immédiat |

- **Type Vol** : immunisé aux dégâts de chute
- **Ténacité (Endure)** : ne protège PAS des dégâts de chute

### Bonus et malus de hauteur au combat

| Situation | Effet sur les dégâts |
|---|---|
| Attaquant 1 niveau plus haut | +10% |
| Attaquant 2 niveaux plus haut | +20% |
| Attaquant 3+ niveaux plus haut | +30 à +50% (plafond) |
| Attaquant plus bas que la cible | -10% à -30% (plancher) |

Certaines capacités ignorent complètement la hauteur : **Séisme**, **Ampleur** (attaques telluriques) et les **capacités sonores**.

---

## Ligne de vue (LoS)

Les attaques à distance ont besoin d'une ligne de vue dégagée. Un obstacle suffisamment haut entre l'attaquant et la cible bloquera l'attaque.

### Comportement par type d'attaque

| Type d'attaque | Comportement |
|---|---|
| Cible unique (distance) | Bloquée si un obstacle coupe la ligne directe |
| Cône / Croix | Chaque case de la zone vérifiée individuellement |
| Ligne | S'arrête sur le premier obstacle |
| Zone | Chaque case filtrée individuellement |
| Blast (projectile + explosion) | Explose sur le premier obstacle rencontré |
| Slash / Mêlée | Pas de vérification LoS |
| Soi-même | Jamais bloqué |

### Exceptions (ignore la LoS)

- **Capacités sonores** (Rugissement, Hurlement, Chant...) : le son traverse les murs
- **Attaques telluriques** (Séisme, Ampleur) : se propagent par le sol

### Tip : contourner Abri avec un Blast

Viser une case **derrière** un Pokemon qui utilise Abri contourne sa protection : l'explosion atterrit dans son dos, hors de la zone protégée.

---

## Orientation et positionnement

Chaque Pokemon regarde dans une des 4 directions cardinales. L'orientation se met à jour automatiquement quand il se déplace ou attaque. En fin de tour, vous choisissez toujours la direction dans laquelle il regarde.

### Zones de frappe

| Zone | Condition | Modificateur |
|---|---|---|
| **Face** | L'attaque arrive face au défenseur | -15% de dégâts |
| **Flanc** | L'attaque arrive perpendiculairement | Dégâts normaux |
| **Dos** | L'attaque arrive dans le dos | +15% de dégâts |

Ce modificateur s'applique uniquement aux dégâts. Il n'affecte pas l'esquive ni la résistance aux statuts.

---

## Terrains

### Tableau des effets

| Terrain | Mouvement | Effet spécial | Immunités |
|---------|-----------|---------------|-----------|
| Normal | Normal | Aucun | -- |
| Herbe haute | Normal | +1 évasion virtuelle pour le défenseur | -- |
| Obstacle | Intraversable | Bloque LoS | Vol traverse ; Spectre traverse sans s'arrêter |
| Eau | -1 case | Aucun | Type Eau, Vol |
| Eau profonde | Intraversable | K.O. létal à l'atterrissage | Type Eau, Vol |
| Magma | Normal | Brûlure au passage + dégâts par tour si arrêt | Type Feu, Vol |
| Lave | Intraversable | K.O. létal à l'atterrissage | Type Feu, Vol |
| Glace | Normal | Glissade après knockback | Type Glace, Vol |
| Sable | -1 case | Aucun | Type Sol, Vol |
| Neige | -1 case | Aucun | Type Glace, Vol |
| Marécage | -2 cases | Poison en fin de tour si arrêt | Type Poison, Vol |

### Effets détaillés

**Glissade sur glace** : après un knockback, un Pokemon atterrissant sur de la glace continue à glisser dans la même direction jusqu'à rencontrer un obstacle ou le bord de la carte. Une collision avec un autre Pokemon cause des dégâts aux deux.

**K.O. létal** : atterrir sur lave ou eau profonde est mortel, sauf immunité. Le renderer affiche "Fondu !" pour la lave et "Noyé !" pour l'eau profonde.

**Bonus de type/terrain** : +15% de dégâts si le type de la capacité correspond au terrain occupé par l'attaquant. Par exemple, une capacité Feu utilisée depuis une case de Magma fait +15% de dégâts.

### Type Vol et terrains

Les Pokemon de type Vol **ne sont jamais affectés par les terrains** — ils survolent tout, sauf les obstacles où ils ne peuvent pas s'arrêter (les Spectre peuvent traverser les obstacles mais pas s'y arrêter non plus).

---

## Champs de terrain

Les champs de terrain sont des zones peintes sur le champ de bataille par certaines capacités. Contrairement à la météo, une zone de terrain est fixe — elle ne suit pas le lanceur après son activation.

### Propriétés

- **Forme** : diamant (distance Manhattan ≤ 3 depuis la case ciblée), centré sur la case ciblée au moment du lancer.
- **Durée** : 5 tours par défaut. Prolongée à **8 tours** si le lanceur porte un **Champ'Duit (Terrain Extender)**.
- **Compteur** : un compteur de tours est affiché à l'intérieur de la zone sur le terrain.
- Un seul terrain peut être actif dans une zone — un nouveau terrain lancé au même endroit remplace le précédent.

### Types de terrain

| Terrain | Capacité | Boost type | Autres effets |
|---------|----------|-----------|---------------|
| **Champ Herbu** | Champ Herbu | Plante ×1.3 | +1/16 PV max/tour pour les Pokemon au sol dans la zone |
| **Champ Électrifié** | Champ Électrifié | Électrik ×1.3 | Les Pokemon au sol dans la zone ne peuvent pas s'endormir |
| **Champ Brumeux** | Champ Brumeux | — | Les Pokemon au sol dans la zone sont immunisés aux statuts et à la confusion ; capacités Dragon divisées par 2 |
| **Champ Psychique** | Champ Psychique | Psy ×1.3 | Les Pokemon au sol dans la zone ne peuvent pas être touchés par des attaques Dash ou à priorité |

"Au sol" signifie que le Pokemon n'est pas de type Vol et n'est pas en phase d'envol.

### Capacités réactives au terrain

Ces capacités changent de comportement quand le terrain approprié est actif sous le lanceur.

| Capacité | Terrain requis | Effet si actif |
|----------|--------------|----------------|
| **Gliss'Herbe** | Herbu | Gagne la priorité (+1) |
| **Monte-Tension** | Électrifié | Puissance doublée |
| **Vaste Pouvoir** | Psychique | Puissance boostée, touche tous les adversaires à portée |
| **Explo-Brume** | Brumeux | Puissance boostée (capacité suicidaire) |
| **Champlification** | Tout terrain | Puissance doublée, change de type selon le terrain |
| **Force Nature** | Tout terrain | Devient la capacité correspondant au terrain actif |

### Rôle support / healer

Le système de terrain introduit un archétype **support / healer** dédié. Un Pokemon qui lance Champ Herbu et équipe un Champ'Duit peut maintenir la zone pendant 8 tours, soignant ses alliés proches à chaque tour et boostant leurs capacités Plante — sans avoir à agir à nouveau.

---

## Capacités à déclencheur réactif

Ces capacités infligent des dégâts doublés (ou variables) quand une condition est remplie par rapport à l'horloge d'actions — typiquement si le lanceur a été touché depuis son dernier tour.

| Capacité | Condition bonus | Puissance normale | Puissance bonus |
|----------|----------------|------------------|----------------|
| **Avalanche** | Lanceur touché lors de ce cycle d'actions | 60 | 120 |
| **Vendetta** | Lanceur touché lors de ce cycle d'actions | 60 | 120 |
| **Assurance** | Cible déjà touchée lors de ce cycle d'actions | 60 | 120 |
| **Ronflement** | Lanceur est endormi | — | 50 (sommeil uniquement) |
| **Dernier Recours** | Toutes les autres capacités utilisées au moins une fois | 140 | — |
| **Écho** | Capacité utilisée sur des tours consécutifs | 40 | +40 par chaîne |
| **Chant Canon** | Un allié a utilisé Chant Canon un tour précédent ce round | 60 | 120 |
| **Poing de Colère** | Coups reçus cumulés | 50 | +50 par coup |
| **Vengeance** | Un allié est tombé au tour précédent | 70 | 140 |
| **Trépignement** | La dernière capacité a échoué ou raté | 75 | 150 |
| **Feu Envieux** | La cible a augmenté une stat ce tour | 70 | Brûlure au contact |
| **Voix Envoûtante** | La cible a augmenté une stat ce tour | 80 | Confusion au contact |
| **Chargeur** | — | — | Prochaine capacité Électrik ×2 |

**Baston** inflige un coup par allié conscient dans l'équipe, chacun utilisant la stat Attaque de base de cet allié.

---

## Capacités de soin

| Capacité | Effet |
|----------|-------|
| **E-Coque** | Restaure 50% des PV max du lanceur |
| **Paresse** | Restaure 50% des PV max du lanceur |
| **Vœu** | À la fin du tour suivant, restaure 50% des PV max du lanceur à celui qui occupe la case |
| **Fontaine de Vie** | Restaure 25% des PV au lanceur et aux alliés adjacents |
| **Vibra Soin** | Restaure 50% des PV à une cible dans r2 (peut cibler les alliés) |
| **Aromathérapie** | Soigne le lanceur et tous ses alliés de tout statut majeur |
| **Racines** | Le lanceur prend racine : +1/16 PV/tour, mais ne peut plus se déplacer volontairement |
| **Anneau Hydro** | Le lanceur gagne une aura aqueuse : +1/16 PV/tour |
| **Vole-Force** | Restaure des PV égaux à la stat Attaque de la cible, puis abaisse son Attaque de 1 |
| **Dévorêve** | Inflige des dégâts à une cible endormie ; le lanceur récupère 50% des dégâts infligés |
| **Boule Pollen** | Soigne un allié pour 50% de ses PV ; inflige des dégâts à un ennemi |

---

## Attaques Dash

Les attaques à priorité des jeux Pokemon (Vive-Attaque, Mach Punch...) deviennent des **attaques Dash** dans Pokemon Tactics.

Le Pokemon se déplace en ligne droite et frappe le premier ennemi rencontré. C'est à la fois un déplacement et une attaque en une seule action.

- **Traverse les alliés** (comme le déplacement normal), bloqué par les ennemis et obstacles
- **Dash dans le vide** : si aucun ennemi sur le chemin, le Pokemon se déplace jusqu'à la case ciblée sans frapper
- Ne consomme **pas** le Déplacement — le Pokemon peut encore se déplacer après un Dash

---

## Barrières (Protection / Mur Lumière)

Protection (Reflect) et Mur Lumière (Light Screen) créent une **aura mobile** centrée sur le lanceur. Contrairement aux jeux principaux où les écrans sont team-wide, ici l'aura suit le lanceur sur le terrain.

### Principe

- Le lanceur et tout **allié dans un rayon r3 Manhattan** bénéficient de la réduction de dégâts.
- La zone se met à jour à chaque déplacement du lanceur : sortez de r3 et vous perdez la protection jusqu'au retour.
- Le lanceur est **toujours** protégé quelle que soit sa position (il est la source).
- L'aura dure **5 tours** par défaut, ou **8 tours** si le lanceur porte une **Argile Lumière (Light Clay)**.
- Un lanceur peut maintenir Protection et Mur Lumière simultanément (deux auras distinctes).
- Si deux lanceurs alliés ont Protection active et qu'un Pokemon est dans les deux zones, le bonus reste ×0.5 (pas de cumul à ×0.25).

### Réductions

| Écran | Catégorie affectée | Multiplicateur |
|-------|-------------------|---------------|
| **Protection** | Physique | ×0.5 |
| **Mur Lumière** | Spéciale | ×0.5 |

Les coups critiques **percent toujours les écrans** (aucune réduction).

### Casse-Brique (Brick Break)

Casse-Brique est la contre-mesure aux barrières.

- Frappe le **lanceur** d'une aura : inflige **×2 dégâts** et détruit immédiatement toutes ses auras actives.
- Frappe un **allié protégé** (non-lanceur) : dégâts normaux, réduits par Protection ×0.5 si applicable. Aucune aura n'est brisée.
- L'aura du lanceur est brisée même s'il est mis K.O. par le coup.

Pour démanteler un écran, vous devez atteindre et frapper son lanceur — pas n'importe quel Pokemon dans la zone protégée.

---

## Capacités de charge

Certaines capacités nécessitent deux tours pour s'exécuter.

- **Tour 1 (charge) :** le Pokemon se verrouille sur la capacité (impossible de changer d'action au tour 2). L'icône ⚡ apparaît sur sa barre de PV. Certaines capacités ont un effet dès le tour 1 (ex : Tête de Masse augmente la Défense du lanceur).
- **Tour 2 (déclenchement) :** l'attaque part automatiquement.

| Capacité (EN) | Type | Puissance | Pattern | Effet T1 | Notes T2 |
|---------------|------|-----------|---------|----------|----------|
| **Tête de Masse** (Skull Bash) | Normal | 130 | Cible unique r1 | Défense +1 (soi) | — |
| **Tranche-Ciel** (Sky Attack) | Vol | 140 | Cible unique r2 | — | Taux critique élevé, 30% Flinch |
| **Tranche-Vent** (Razor Wind) | Normal | 80 | Cône r3 | — | Taux critique élevé |
| **Lance-Soleil** (Solar Beam) | Plante | 120 | Cible unique r5 | — | Tire sans charge sous Soleil ; ×0.5 sous Pluie/Sable/Neige |

**Lance-Soleil** saute le tour de charge quand le **Soleil** est actif et tire immédiatement.

---

## Capacités Hit-and-Run

Demi-Tour, Échange Volt et Demi-Tour Aqua suivent un ciblage en 2 phases.

1. **Phase 1 — cible :** sélectionnez un ennemi à frapper (règles single-target normales).
2. **Phase 2 — repli :** choisissez une case libre dans r4 autour de votre position actuelle (surlignée en cyan). C'est un téléport : hauteur, terrain et ligne de vue sont ignorés, mais les effets de terrain à l'atterrissage s'appliquent.

Si l'attaque rate ou est bloquée par Abri, le repli n'a pas lieu. Si aucune case libre n'est disponible, le Pokemon reste sur place.

| Capacité (EN) | Type | Catégorie | Puissance | Portée attaque | Notes |
|---------------|------|-----------|-----------|---------------|-------|
| **Demi-Tour** (U-turn) | Insecte | Physique | 70 | r1 (contact) | — |
| **Échange Volt** (Volt Switch) | Électrik | Spéciale | 70 | r1–2 (sans contact) | — |
| **Demi-Tour Aqua** (Flip Turn) | Eau | Physique | 60 | r1 (contact) | — |

---

## Flinch

Le Flinch est un statut volatile applicable par certaines capacités (ex : Tranche-Ciel). Il dure exactement un tour.

- Un Pokemon Flinché **ne peut pas se Déplacer, utiliser une capacité ou annuler son déplacement** ce tour-là.
- Il **peut** encore choisir son orientation en fin de tour.
- Le statut est automatiquement retiré au début du prochain tour de la victime.

---

## Clonage

**Clonage (Substitute)** permet à un Pokemon de dépenser des PV pour créer un leurre qui encaisse les coups à sa place.

- Le lanceur dépense **1/4 de ses PV max** pour créer un leurre possédant ce nombre de PV.
- Tant que le leurre est en vie, il absorbe tous les dégâts entrants, statuts et baisses de stats des attaques adverses.
- Le leurre est détruit quand ses PV tombent à 0 ; les dégâts excédentaires ne débordent pas sur le lanceur.
- Le lanceur lui-même ne peut pas être touché par des statuts ou baisses de stats adverses tant que le leurre est actif.

### Exceptions — capacités qui percent le Clonage

- Les **capacités sonores** (Rugissement, Hurlement, Chant, Hyper Voix...) traversent le leurre et touchent directement le lanceur.
- Les **capacités de statut alliées** (ex : Relais, Glas Soin) fonctionnent normalement.

---

## Effets de contrôle volatils

Ces capacités ne font pas de dégâts mais restreignent ce que la cible peut faire lors des prochains tours.

| Capacité | Effet | Durée |
|----------|-------|-------|
| **Provoc (Taunt)** | La cible ne peut utiliser que des capacités qui infligent des dégâts. Les capacités de statut, setup et soutien échouent. | 3 tours |
| **Encore** | La cible doit continuer à utiliser la même capacité qu'elle vient d'utiliser. Impossible d'en changer. | 3 tours |
| **Entrave (Disable)** | L'une des capacités de la cible (la dernière utilisée) devient inutilisable. | 4 tours |

- Provoc bloque les capacités non-offensives (sans puissance de base ni dégâts directs).
- Encore et Entrave ciblent toutes deux la **dernière capacité utilisée** par la victime.
- Si un Pokemon n'a plus de capacité utilisable (tous les PP épuisés ou bloqués), il utilise **Lutte (Struggle)** à la place.

---

## Capacités à puissance conditionnelle

Ces capacités ont une puissance de base qui varie selon l'état actuel du combat.

| Capacité (EN) | Type | Catégorie | Condition | Plage de puissance |
|---------------|------|-----------|-----------|-------------------|
| **Façade** (Facade) | Normal | Physique | 70 normalement ; **140** si le lanceur a un statut majeur | 70–140 |
| **Représailles** (Payback) | Ténèbres | Physique | 50 normalement ; **100** si le lanceur agit après la cible ce tour | 50–100 |
| **Choc Venin** (Venoshock) | Poison | Spéciale | 65 normalement ; **130** si la cible est empoisonnée ou gravement empoisonnée | 65–130 |
| **Acrobatie** (Acrobatics) | Vol | Physique | 55 normalement ; **110** si le lanceur ne porte pas d'objet | 55–110 |
| **Force Ajoutée** (Stored Power) | Psy | Spéciale | 20 + 20 par palier de stat positif sur le lanceur | 20–860 |
| **Boule Élek** (Electro Ball) | Électrik | Spéciale | Plus fort quand la Vitesse du lanceur dépasse largement celle de la cible | 40–150 |
| **Gyroballe** (Gyro Ball) | Acier | Physique | Plus fort quand la Vitesse du lanceur est bien inférieure à celle de la cible | jusqu'à 150 |
| **Saumure** (Brine) | Eau | Spéciale | 65 normalement ; **130** quand la cible est à 50% PV ou moins | 65–130 |
| **Essorage** (Wring Out) | Normal | Spéciale | Proportionnel aux PV actuels de la cible — plus la cible a de PV, plus les dégâts sont élevés | 1–120 |
| **Giclédo** (Water Spout) | Eau | Spéciale | Proportionnel aux PV du lanceur — puissance maximale à PV pleins | 1–150 |

---

## Capacités basées sur le poids

La puissance varie selon la **différence de poids** (en kg) entre l'attaquant et la cible.

| Capacité (EN) | Type | Catégorie | Sens | Puissance max |
|---------------|------|----------|------|--------------|
| **Balayage** (Low Kick) | Combat | Physique | Cibles plus lourdes = plus de dégâts | 120 |
| **Nœud Herbe** (Grass Knot) | Plante | Spéciale | Cibles plus lourdes = plus de dégâts | 120 |
| **Tacle Lourd** (Heavy Slam) | Acier | Physique | Attaquant plus lourd que la cible = plus de dégâts | 120 |
| **Tacle Feu** (Heat Crash) | Feu | Physique | Attaquant plus lourd que la cible = plus de dégâts | 120 |

Pour **Balayage** et **Nœud Herbe** : plus la cible est lourde, plus la puissance est haute (jusqu'à 120 pour les cibles de plus de 200 kg).

Pour **Tacle Lourd** et **Tacle Feu** : plus l'attaquant pèse par rapport à la cible, plus la puissance est haute (jusqu'à 120 quand l'attaquant pèse 5× plus que la cible ou davantage).

---

## Capacités avec stat d'attaque inversée

Ces capacités utilisent une stat inhabituellement pour le calcul des dégâts.

| Capacité (EN) | Type | Catégorie | Stat de dégâts utilisée |
|---------------|------|----------|------------------------|
| **Bodypress** (Body Press) | Combat | Physique | **Défense** du lanceur à la place de l'Attaque |
| **Tricherie** (Foul Play) | Ténèbres | Physique | **Attaque** de la cible à la place de celle du lanceur |

- **Bodypress** valorise les tanks physiques à haute Défense — un Pokemon défensif frappe fort même sans investissement en Attaque.
- **Tricherie** est dévastateur contre les attaquants physiques très boostés — plus l'adversaire est fort, plus il souffre.

---

## Capacité signature — override de type

**Lyophilisation (Freeze-Dry)** est une capacité spéciale Glace avec une propriété unique : elle est **super efficace contre les cibles de type Eau quel que soit leur type secondaire**. Cela écrase le tableau de types normal (l'Eau résiste normalement à la Glace).

- Super efficace (×2) contre Eau pur, Eau/Vol, Eau/Sol, Eau/Feu, etc.
- L'efficacité pour les types non-Eau suit le tableau standard.

---

## Moves défensifs

| Capacité | Effet | Note |
|----------|-------|------|
| **Abri / Protect** | Bloque les attaques de face et de côté | Le dos reste vulnérable |
| **Détection / Detect** | Identique à Abri | Distribution roster différente |
| **Garde Large / Wide Guard** | Bloque les AoE dans un rayon de 2 cases | Protège aussi les alliés proches |
| **Prévention / Quick Guard** | Bloque la prochaine attaque reçue (toutes directions) | Consommé au premier coup |
| **Riposte / Counter** | Renvoie les dégâts au contact ×2 | Contact uniquement |
| **Voile Miroir / Mirror Coat** | Renvoie les dégâts à distance ×2 | Distance uniquement |
| **Fulmifer / Metal Burst** | Renvoie tout dégât ×1.5 | Universel |
| **Ténacité / Endure** | Ne peut pas tomber sous 1 PV | Ne bloque pas les dégâts de chute ni les statuts |

Les moves défensifs durent jusqu'au prochain tour du lanceur. L'utiliser deux fois de suite ne réduit pas l'efficacité (contrairement aux jeux de base), mais le dos reste toujours exposé pour Abri/Détection.

---

## Confusion tactique

Le statut Confusion est adapté à la grille :

| Situation | Comportement si confusion déclenche |
|-----------|--------------------------------------|
| Attaque cible unique / Dash | Cible redirigée vers un allié aléatoire à portée |
| Attaque directionnelle (Cône, Ligne, Slash) | Direction aléatoire |
| Attaque zone centrée sur soi | S'exécute normalement (feu ami gère) |
| Buff personnel | Fonctionne normalement |
| Aucun allié à portée | Tour perdu |

---

## Talents

Chaque Pokemon possède un talent passif. Résumé des effets notables :

| Talent | Effet |
|--------|-------|
| **Intimidation** | À l'entrée : −1 Attaque aux ennemis adjacents (rayon 1) |
| **Lévitation** | Immunité aux capacités Sol et aux terrains |
| **Cran** | ×1.5 dégâts physiques en cas de statut majeur |
| **Multiécaille** | Dégâts divisés par 2 à PV max |
| **Soin Naturel** | Soigne le statut majeur en fin de tour |
| **Pression** | Les actions adverses ciblant ce Pokemon coûtent +50 CT |
| **Garde Magique** | Aucun dégât indirect (brûlure, poison, recul, Orbe Vie…) |
| **Œil Composé** | ×1.3 précision sur toutes les capacités |
| **Chlorophylle** | ×2 gain CT sous Soleil (agit deux fois plus vite) |
| **Nage Rapide** | ×2 gain CT sous Pluie |
| **Ciel Gris** | Supprime tous les effets météo tant que le porteur est actif |
| **Joli Sourire** | Attaques au contact : 30% d'Attirance (genre opposé, non-asexué) |
| **Synchro** | Renvoie Brûlure / Paralysie / Poison à la source |
| **Calque** | Copie le talent de l'ennemi le plus proche au début du combat |
| **Aucun Garde** | Toutes les attaques envoyées et reçues ont 100% de précision |
| **Suintement** | Bloque les effets secondaires des capacités adverses |
| **Voile Sable** | +20% d'esquive sous Tempête de Sable (×0.8 sur la précision adverse) |

52 talents sont implémentés. Chaque Pokemon en porte exactement un.

---

## Natures

Les natures appliquent un modificateur de ±10% sur deux stats (les PV ne sont jamais affectés). 25 natures au total, 5 sont neutres.

Exemples :
- **Rigide** (Adamant) : +10% Attaque, −10% Atq Spé
- **Timide** (Timid) : +10% Vitesse, −10% Attaque
- **Audacieux** (Bold) : +10% Défense, −10% Attaque
- **Modeste** (Modest) : +10% Atq Spé, −10% Attaque
- **Jovial** (Jolly) : +10% Vitesse, −10% Atq Spé

Se configurent dans le Constructeur d'équipe.

---

## Points de Stat (PS)

Les PS remplacent les EV dans l'interface. La conversion : **1 PS = 8 EV**.

| Limite | Valeur |
|--------|--------|
| PS total max par Pokemon | 66 (= 528 EV) |
| PS max par stat | 32 (= 256 EV, plafonné à 252) |
| Valeur des IV | 31 (fixe pour tous les Pokemon) |

Un Pokemon avec 32 PS en Vitesse et 32 PS en Attaque a utilisé 64 sur 66 PS. Distribuez les 2 restants selon vos besoins.

---

## Objets tenus

Chaque Pokemon peut porter un objet tenu (22 disponibles), configuré dans le Constructeur d'équipe.

| Objet | Effet |
|-------|-------|
| **Ceinture Choix** | ×1.5 Attaque Phys, verrouille la capacité |
| **Foulard Choix** | ×1.5 gain CT (agit plus vite), verrouille la capacité |
| **Lentilles Choix** | ×1.5 Atq Spé, verrouille la capacité |
| **Orbe Vie** | ×1.3 dégâts, −1/10 PV max après chaque attaque |
| **Restes** | +1/16 PV max en fin de tour |
| **Ceinture Focale** | Survit à un K.O. direct depuis PV max (1 PV restant) ; consommé |
| **Ceinture Expert** | ×1.2 dégâts super-efficaces |
| **Casque Gonflé** | L'attaquant au contact perd 1/6 PV max |
| **Police Faiblesse** | +2 Atk et AtqSpé si touché super-efficacement ; consommé |
| **Lentilles Portée** | +1 stage de critique |
| **Baie Sitrus** | Soigne 1/4 PV max si PV ≤ 50% ; consommée |
| **Herbe Blanche** | Restaure la première stat abaissée ; consommée |
| **Boue Noire** | +1/16 PV/tour pour type Poison, −1/8 sinon |
| **Orbe Flamme** | Inflige Brûlure au porteur en fin de premier tour |
| **Baie Salace** | +1 Vitesse si PV ≤ 25% ; consommée |
| **Gemme Normale** | ×1.3 sur la prochaine capacité Normale ; consommée |
| **Roc Chaleur** | Étend la Météo Soleil de 5 à 8 tours |
| **Poireau** | +2 stages de critique — **Canarticho uniquement** |
| **Os Épais** | ×2 Attaque — **Ossatueur uniquement** |
| **Ballon Lumineux** | ×2 dégâts — **Pikachu uniquement** |
| **Bottes Glissantes** | Immunité aux effets de terrain à l'entrée |
| **Éviolite** | ×1.5 Déf et DéfSpé — Pokemon non-évolués uniquement |
| **Champ'Duit (Terrain Extender)** | Le champ de terrain posé par le porteur dure 8 tours au lieu de 5 |

---

## Météo

La météo est activée par une capacité (Zénith, Danse-Pluie, Tempête de Sable, Poudreneige) et dure 5 tours (8 avec Roc Chaleur). La **Guerre des Météos** : si deux Pokemon activent une météo au même tour, c'est le plus lent qui l'emporte.

### Tableau des effets

| Météo | Activée par | Modificateurs BP | Précision | Autres effets |
|-------|-------------|------------------|-----------|---------------|
| **Soleil** | Zénith | Feu ×1.5, Eau ×0.5 | — | Pas de Gel, Synthèse soigne 2/3 PV, Lance-Soleil sans charge |
| **Pluie** | Danse-Pluie | Eau ×1.5, Feu ×0.5 | Tonnerre Vrai / Ouragan : 100% précision | — |
| **Sable** | Tempête de Sable | — | — | Roche +50% DéfSpé ; 1/16 PV/tour aux non-Roche/Sol/Acier |
| **Neige** | Poudreneige | — | Blizzard : 100% précision | Glace +50% Défense |

### Interactions météo

- **Lance-Soleil** : charge 1 tour en temps normal ; sous Soleil, tire immédiatement. Sous Pluie / Sable / Neige, sa puissance est divisée par 2.
- **Météore** : change de type selon la météo active et double sa puissance.
- **Synthèse** (Soin) : soigne 50% en temps normal, 2/3 sous Soleil, 25% sous autre météo.
- **Ciel Gris** supprime tous les effets météo tant que le porteur est actif.
- **Chlorophylle** / **Nage Rapide** / **Voile Sable** s'activent au début du tour et sont annoncés dans le journal.

