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

## Infobulle d'attaque (v2026.8.2)

Survoler une capacité dans le sous-menu d'attaque — avant même d'avoir choisi une cible — affiche une **infobulle contextuelle** : la Puissance et la Précision sont recalculées pour tout ce qui ne dépend que du **lanceur**, et tout chiffre modifié est barré puis remplacé par sa valeur effective (vert quand ça aide, rouge/orange quand ça pénalise).

Ce qu'elle couvre :

- **Météo** : les modificateurs de type du tableau [Météo](#météo) (le Soleil booste Feu / divise Eau par deux, etc.), le tour de charge sauté de Lance-Soleil et sa pénalité de puissance hors Soleil.
- **Champ sous le lanceur** : le bonus ×1.3 d'accord de type du tableau [Champs de terrain](#champs-de-terrain) — par exemple une capacité de type Électrik lancée en Champ Électrifié.
- **Chargeur** (Charge) : la puissance doublée au tour qui suit la charge.
- **Coup d'Main** (Helping Hand) : le bonus reçu d'un allié plus tôt ce tour.
- **Morphes de capacité** : Ball'Météo (Weather Ball) et Champlification (Terrain Pulse) affichent le type et la puissance qu'elles auront réellement à cet instant, pas leurs chiffres de base type Normal.

**La Brûlure est affichée à part, jamais fondue dans la Puissance.** La Brûlure divise par deux la **stat d'Attaque** du lanceur, pas la Puissance de la capacité — écrire « Puissance 100 → 50 (Brûlure) » mélangerait deux grandeurs différentes. L'infobulle ajoute donc sa propre ligne, « Brûlure : dégâts physiques ÷2 », à côté des chiffres. Elle compte quand même dans votre choix : la brûlure peut inverser le classement entre une capacité physique et une capacité spéciale.

Les modificateurs qui dépendent de la **cible** — efficacité de type, esquive, écrans, défense, orientation, hauteur, et les bonus de terrain qui ont besoin de la position de la cible (Monte-Tension, Explo-Brume, Vaste Pouvoir) — n'apparaissent toujours que quand vous verrouillez une cible, dans le [preview de combat](#preview-de-combat-v202681) ci-dessous.

---

## Preview de combat (v2026.8.1)

Verrouiller une cible sur une capacité offensive ouvre un panneau de **preview de combat** avec tout ce qu'il faut pour décider d'engager l'attaque :

- **Dégâts** : la fourchette min--max, plus son équivalent en % des PV max de la cible.
- **Verdict K.O.** : le coup **met K.O.**, **peut mettre K.O.** (le haut de la fourchette dépasse les PV actuels de la cible mais pas le bas), ou laisse seulement **environ X %** de PV — affiché comme un segment fantôme sur la barre de vie de la cible (plein jusqu'à la perte minimale garantie, estompé jusqu'au jet maximal).
- **Garde-fous de survie à 1 PV** : si la cible est à PV max et tient une **Ceinture Force** (Focus Sash), possède le talent **Fermeté** (Sturdy), ou a utilisé **Ténacité** (Endure) ce cycle d'action, le verdict est nuancé (« ... sauf Ceinture Force ») — mais seulement si ce garde-fou est **déjà connu du joueur** (voir Information ennemie cachée ci-dessous ; un objet ou un talent non repéré reste un risque silencieux). Le **Bandeau** (Focus Band) est délibérément exclu de cette nuance : sa survie est un jet de probabilité, pas une garantie.
- **Précision et taux de critique effectifs** : la vraie chance de toucher après tous les crans de précision/esquive, talents, objets, effets météo et statut de verrouillage, ainsi que le vrai taux de critique (arrondi à l'entier), avec des libellés « garanti » / « impossible » pour les cas limites.
- **Probabilité d'effet secondaire** : si la capacité peut infliger un statut, une baisse de stat, une chance de recul, etc. au contact, sa probabilité de déclenchement est affichée à côté.
- **Puces de modificateurs** : efficacité de type, attaque de dos, avantage/désavantage de hauteur et bonus de type du terrain apparaissent chacun sous forme de petite puce dès qu'ils s'appliquent.
- **Alerte de tir allié** : un allié (ou le lanceur lui-même) pris dans la zone est signalé par la couleur de son équipe.
- **Cycle de cibles** : pour les capacités touchant plusieurs Pokemon à la fois, survoler une autre cible de la zone touchée (ou appuyer sur `Tab` / `Shift+Tab`) déplace le focus du panneau entre elles ; un compteur `n/N` indique votre position.

Le panneau n'apparaît que si **Prévisualisation dégâts** est activée. Ce n'est plus un réglage global : il se choisit sur l'écran d'équipe, juste à côté de Placement auto, par combat — et le jeu retient votre dernier choix pour la prochaine partie.

---

## Information ennemie cachée (v2026.8.1)

Le champ de bataille n'est jamais caché : chaque case, la position, la hauteur et le terrain de chaque Pokemon restent visibles pour les deux joueurs en permanence. Ce qui est retenu, c'est la **connaissance de ce qu'un Pokemon ennemi porte réellement** :

- Les **PV** s'affichent en **pourcentage seul** (ex. `73 %`), jamais en chiffres absolus `actuel / max` comme pour un allié.
- L'**objet tenu** et le **talent** s'affichent en **`???`** avec une icône générique jusqu'à ce qu'ils se trahissent en jeu.
- Les PV du **Clonage** (Substitute) s'affichent comme une simple pastille, sans le chiffre de PV restants.
- Le preview de combat ci-dessus exprime les dégâts ennemis en **% des PV max** plutôt qu'en PV absolus, pour la même raison : afficher les deux permettrait de retrouver les PV max exacts par soustraction.

**La révélation est définitive et déclenchée par le jeu, pas par la déduction.** Tout objet ou talent qui agit visiblement — les Restes qui soignent en fin de tour, Intimidation qui baisse l'Attaque à l'entrée, Statik qui paralyse au contact, une baie mangée, un objet dégommé/volé/échangé — démasque son porteur dans le panneau pour le reste du combat. Les capacités de repérage (Fouille / Prédiction / Anticipation) le révèlent aussi par avance. Cette information est remise à zéro au K.O. — un remplaçant qui entre en combat n'est de nouveau connu de rien.

C'est une décision de **rétention d'affichage**, pas un état de jeu réellement caché : le journal de combat garde ses chiffres exacts tout du long, et un joueur attentif qui le suit peut reconstituer les PV exacts au fil du temps. Vos propres Pokemon s'affichent toujours en lecture complète. Il n'existe aucun réglage pour désactiver ceci en partie réelle — c'est une règle du jeu, comme l'impossibilité de consulter la feuille d'équipe d'un adversaire dans les jeux originaux.

---

## Mode Inspecter

Appuyez sur **L3** (manette) ou **I** (clavier, remappable) pour lire les panneaux d'information à votre rythme : les flèches passent d'un Pokemon au suivant, Confirmer ou Annuler quitte le mode. Il fonctionne dans tous les menus et pendant l'attente de l'autre camp. Talents, objets tenus et effets ont des infobulles accessibles au survol, au toucher ou à L3.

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

### Portée en hauteur (v2026.7.3)

Dominer sa cible allonge la portée : les attaques à distance (capacités à cible unique avec portée > 1, Explosion en zone, Ligne, Cône) gagnent **+1 case de portée tous les 2 niveaux de surplomb** de l'attaquant au-dessus de la case visée, avec un plafond de **+2 cases**. Tirer en contrebas n'apporte aucun bonus — le désavantage est déjà couvert par le malus de dégâts ci-dessus. Les capacités de mêlée (portée 1) et les attaques Dash ne sont pas affectées.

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
| Eau | ×¾ mouvement | Aucun | Type Eau, Vol |
| Eau profonde | Intraversable | K.O. létal à l'atterrissage | Type Eau, Vol |
| Magma | Normal | Brûlure au passage + dégâts par tour si arrêt | Type Feu, Vol |
| Lave | Intraversable | K.O. létal à l'atterrissage | Type Feu, Vol |
| Glace | Normal | Glissade après knockback | Type Glace, Vol |
| Sable | ×¾ mouvement | Aucun | Type Sol, Vol |
| Neige | ×¾ mouvement | Aucun | Type Glace, Vol |
| Marécage | ×½ mouvement | Poison en fin de tour si arrêt | Type Poison, Vol |

### Effets détaillés

**Facteur de déplacement** : l'eau, le sable, la neige et le marécage ne coûtent plus de cases supplémentaires case par case. Si votre trajet entre dans au moins une de ces cases (et que vous n'êtes pas immunisé), votre **mouvement total du tour** est multiplié une seule fois — ×¾ pour l'eau, le sable et la neige, ×½ pour le marécage — arrondi à l'inférieur, avec un minimum de 1 case. Si le trajet traverse plusieurs de ces terrains, le pire facteur (le plus petit) s'applique. Partir d'une telle case ne coûte rien de plus ; le malus se paie en y entrant.

| Mouvement | ×¾ (eau, sable, neige) | ×½ (marécage) |
|-----------|------------------------|---------------|
| 2 | 1 | 1 |
| 3 | 2 | 1 |
| 4 | 3 | 2 |
| 5 | 3 | 2 |

Un Pokemon n'est jamais bloqué sur place par le marécage : il peut toujours avancer d'au moins 1 case. Les immunités de type sont inchangées (voir le tableau ci-dessus).

**Glissade sur glace** : après un knockback, un Pokemon atterrissant sur de la glace continue à glisser dans la même direction jusqu'à rencontrer un obstacle ou le bord de la carte. Une collision avec un autre Pokemon cause des dégâts aux deux.

**K.O. létal** : atterrir sur lave ou eau profonde est mortel, sauf immunité. Le renderer affiche "Fondu !" pour la lave et "Noyé !" pour l'eau profonde.

**Bonus de type/terrain** : +15% de dégâts si le type de la capacité correspond au terrain occupé par l'attaquant. Par exemple, une capacité Feu utilisée depuis une case de Magma fait +15% de dégâts — même si l'attaquant est de type Feu et donc immunisé à la brûlure/aux dégâts de la case, le bonus s'applique quand même. Seuls les attaquants **aériens** en sont exclus (type Vol, ou tout Pokemon actuellement en vol via une capacité comme Vol) : ils ne touchent jamais la case, elle ne peut donc pas les renforcer.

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
| **Garde Large / Wide Guard** | Bloque les attaques de zone sur le lanceur et ses alliés dans un rayon de 2 cases | Directionnel comme Abri ; un mur casse la couverture (voir ci-dessous) |
| **Prévention / Quick Guard** | Bloque la prochaine attaque reçue (toutes directions) | Consommé au premier coup |
| **Riposte / Counter** | Renvoie les dégâts au contact ×2 | Contact uniquement |
| **Voile Miroir / Mirror Coat** | Renvoie les dégâts à distance ×2 | Distance uniquement |
| **Fulmifer / Metal Burst** | Renvoie tout dégât ×1.5 | Universel |
| **Ténacité / Endure** | Ne peut pas tomber sous 1 PV | Ne bloque pas les dégâts de chute ni les statuts |

Les moves défensifs durent jusqu'au prochain tour du lanceur. L'utiliser deux fois de suite ne réduit pas l'efficacité (contrairement aux jeux de base), mais le dos reste toujours exposé pour Abri, Détection et Garde Large.

**Garde Large en détail** : elle couvre le lanceur et tous ses alliés dans un rayon de 2 cases *au moment où l'attaque touche* (entrer dans la zone protège, en sortir non). Comme Abri, elle est directionnelle : une attaque de zone venue de derrière un Pokemon protégé le touche quand même. La couverture ne traverse pas non plus le terrain : un allié qui se trouve derrière un mur par rapport au lanceur (tout ce qui bloquerait une ligne de vue) n'est pas protégé.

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
| **Intimidation** | À l'entrée : −1 Attaque aux ennemis adjacents (rayon 1). Bloquée par Tempo Perso, Attention, Benêt, Querelleur, Corps Sain, Hyper Cutter, Brume et le Talisman Sain. Déclenche Acharné / Battant quand la baisse passe |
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

95 talents sont implémentés. Chaque Pokemon en porte exactement un. Voir la [section talents (expansion)](#talents-expansion) plus bas pour la liste complète des ajouts de la v2026.6.4.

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

Chaque Pokemon peut porter un objet tenu (**106 disponibles**), configuré dans le Constructeur d'équipe. Voir la [section objets tenus (expansion)](#objets-tenus-expansion) plus bas pour les familles complètes ajoutées en v2026.6.4 et v2026.7.1.

| Objet | Effet |
|-------|-------|
| **Ceinture Choix** | ×1.5 Attaque Phys, verrouille la capacité |
| **Foulard Choix** | ×1.5 gain CT (agit plus vite), verrouille la capacité |
| **Lentilles Choix** | ×1.5 Atq Spé, verrouille la capacité |
| **Orbe Vie** | ×1.3 dégâts, −1/10 PV max après chaque attaque |
| **Restes** | +1/16 PV max en fin de tour |
| **Ceinture Force** | Survit à un K.O. direct depuis PV max (1 PV restant) ; consommé |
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
| **Roche Chaude** | Étend la Météo Soleil de 5 à 8 tours |
| **Poireau** | +2 stages de critique — **Canarticho uniquement** |
| **Os Épais** | ×2 Attaque — **Ossatueur uniquement** |
| **Ballon Lumineux** | ×2 dégâts — **Pikachu uniquement** |
| **Bottes Glissantes** | Immunité aux effets de terrain à l'entrée |
| **Éviolite** | ×1.5 Déf et DéfSpé — toute espèce ayant encore une évolution |
| **Champ'Duit (Terrain Extender)** | Le champ de terrain posé par le porteur dure 8 tours au lieu de 5 |

---

## Pièges au sol

Les pièges au sol sont posés case par case. Ils sont permanents jusqu'à leur suppression et se déclenchent automatiquement quand un ennemi entre sur une case piégée (pas les alliés). Plusieurs types de pièges s'accumulent de façon indépendante.

### Types de pièges

| Capacité | Effet à l'entrée | Couches |
|----------|----------------|---------|
| **Picots (Spikes)** | 1/8 PV max (couche 1), 1/6 (couche 2), 1/4 (couche 3) | Jusqu'à 3 |
| **Pièges de Roc (Stealth Rock)** | Dégâts proportionnels à l'efficacité du type Roche contre le Pokemon entrant (×0.5 à ×2) | 1 |
| **Pics Toxik (Toxic Spikes)** | Poison (1 couche) ou poison grave (2 couches) à l'entrée | Jusqu'à 2 |
| **Toile Gluante (Sticky Web)** | −1 palier de Vitesse | 1 |

### Suppression des pièges

- **Tour Rapide (Rapid Spin)** — supprime tous les pièges sur les cases adjacentes au lanceur (rayon 1).
- **Anti-Brume (Defog)** — supprime tous les pièges dans une large zone centrée sur la case ciblée.

Les Pokemon de type Vol sont immunisés à tous les pièges au sol.

---

## Distorsion (Trick Room)

Distorsion crée une **zone statique en diamant** (rayon Manhattan 3) pendant **5 tours de l'horloge du lanceur**. Une horloge fantôme continue de tourner même si le lanceur est mis K.O.

### Effet dans la zone

L'ordre des actions est **inversé** dans la zone : au lieu d'agir dans l'ordre décroissant de Vitesse, les Pokemon agissent dans l'ordre *croissant* — les plus lents agissent en premier. Le gain CT d'un Pokemon dans la zone est recalculé comme `max(1, 160 − vitesseBase)` par tick, ce qui inverse sa position dans la timeline.

### Notes tactiques

- Les Pokemon en bordure de zone peuvent entrer ou sortir pour contrôler s'ils bénéficient de l'inversion.
- Les Pokemon lents à haute endurance gagnent un avantage majeur dans la zone.
- L'effet prend fin à l'expiration de la durée de la zone, pas quand le lanceur agit à nouveau.

---

## Capacités différées et décompte

Ces capacités n'infligent pas de dégâts immédiatement — leur effet se déclenche après un nombre fixe de tours.

### Prescience (Future Sight)

- **Ciblage** : une case dans un rayon de 4 (ciblage sol).
- **Délai** : 2 tours de l'horloge du lanceur.
- **À l'impact** : zone AoE sur la case ciblée et toutes les cases dans un rayon 1.
- Les **stats offensives** (Atq Spé, boosts) sont figées au moment du lancer. Les **stats défensives** de la cible sont recalculées au moment de l'impact.

### Requiem (Perish Song)

- **Effet** : attache un décompte de 3 tours à tous les Pokemon dans l'**aura mobile** du lanceur (rayon 2). L'aura suit le lanceur.
- Tout Pokemon dont le décompte atteint **0** est immédiatement mis K.O. — alliés, ennemis et lanceur compris.
- Un badge dans le panneau d'info affiche les tours restants de chaque Pokemon affecté.
- Quitter l'aura n'annule pas le décompte une fois appliqué.

### Coup d'Main (Helping Hand)

- Accorde à un allié adjacent un **boost ×1.5** sur sa prochaine capacité offensive.
- Le boost est un effet volatile unique, consommé quand l'allié attaque.
- Affiché comme badge dans le panneau d'info.

### Capacités d'échange instantané de PV

| Capacité | Effet |
|----------|-------|
| **Balance (Pain Split)** | Moyenne instantanée des PV entre le lanceur et la cible |
| **Effort (Endeavor)** | Ramène les PV de la cible au niveau des PV du lanceur — uniquement si la cible en a davantage |

Les deux sont bloquées par Abri.

---

## Capacités de contrôle

Ces capacités restreignent ce qu'une ou plusieurs cibles peuvent faire lors des prochains tours, sans infliger de dégâts directement.

### Possessif (Imprison)

Le lanceur verrouille ses propres capacités pour les ennemis. Tant que le lanceur est actif :
- **Les ennemis ne peuvent utiliser aucune capacité que le lanceur connaît.**
- La restriction est vérifiée capacité par capacité : si un ennemi connaît l'une des capacités du lanceur, cette capacité spécifique est bloquée.
- L'effet disparaît immédiatement si le lanceur est mis K.O.

### Dissonance Psy (Psychic Noise)

- **Type / Catégorie** : Psy / Spéciale — Puissance 75 — pattern Cône.
- **Capacité sonore** : perce le Clonage.
- À l'impact : applique un **Blocage-Soin de 2 tours** à chaque cible touchée.
  - Les cibles bloquées ne peuvent pas utiliser de capacités de soin (E-Coque, Vœu, etc.).
  - Les soins entrants (Vibra Soin, Boule Pollen) sont aussi bloqués.
  - Les dégâts par drain s'appliquent normalement, mais la récupération de PV est supprimée.
  - Les soins progressifs (Racines, Anneau Hydro, Restes) sont suspendus pendant le blocage.

### Dépit (Spite)

- Inflige une **pénalité CT unique de 350** à la prochaine action de la cible.
- La pénalité est prélevée au début du prochain tour de la cible — son action coûte 350 CT supplémentaires.
- Bloqué par le Clonage.

---

## Objets tenus (expansion)

Le catalogue complet d'objets tenus contient désormais **92 objets**. Voici les familles d'objets ajoutées en v2026.6.4 :

### Objets boost de type (18)

Chaque plaque élémentaire ou encens accorde **×1.2** au type de capacité correspondant.

### Baies anti-type (18)

Une baie par type. Quand le porteur est touché par une attaque **super-efficace** de ce type, les dégâts sont divisés par 2. Consommée à l'activation.

### Baies de pincement (4)

Augmentent une stat de **+1 palier** quand les PV du porteur tombent à 25% ou moins.

| Baie | Stat |
|------|------|
| **Baie Salace** | Vitesse |
| **Baie Pétaya** | Atq Spé |
| **Baie Lingan** | Attaque |
| **Baie Apicot** | Déf Spé |

### Objets de réaction au coup reçu (4)

Augmentent une stat de **+1** quand le porteur est touché par un move du type déclencheur. Consommés à l'activation.

| Objet | Type déclencheur | Stat augmentée |
|-------|-----------------|---------------|
| **Bulbe** (Absorb Bulb) | Eau | Atq Spé |
| **Pile** (Cell Battery) | Électrik | Attaque |
| **Boule de Neige** (Snowball) | Glace | Attaque |
| **Lichen Lumineux** (Luminous Moss) | Eau | Déf Spé |

### Roches de durée météo (3)

Prolongent la météo associée de **5 à 8 tours** quand elle est activée par le porteur.

| Objet | Météo |
|-------|-------|
| **Roche Humide** (Damp Rock) | Pluie |
| **Roche Lisse** (Smooth Rock) | Tempête de Sable |
| **Roche Glace** (Icy Rock) | Neige |

Roche Chaude (déjà dans le jeu) prolonge le Soleil, y compris celui lancé par le talent Sécheresse. Les quatre roches couvrent ainsi toutes les météos.

Une roche ne marche que si son porteur peut s'en servir : dans une Zone Magique, elle ne prolonge plus la météo. Il en va de même pour Lumargile et Champ'Duit : un Pokemon debout dans une Zone Magique au moment de poser un écran ou un champ obtient 5 tours, pas 8.

### Graines de terrain (4)

Augmentent une stat de **+1** en fin du tour où le porteur se trouve sur le champ correspondant. Consommées à l'activation.

| Objet | Champ | Stat |
|-------|-------|------|
| **Graine Électrik** (Electric Seed) | Champ Électrifié | Défense |
| **Graine Herbe** (Grassy Seed) | Champ Herbu | Défense |
| **Graine Psychique** (Psychic Seed) | Champ Psychique | Déf Spé |
| **Graine Brume** (Misty Seed) | Champ Brumeux | Déf Spé |

### Objets précision et évasion

| Objet | Effet |
|-------|-------|
| **Loupe** (Wide Lens) | +10% précision sur toutes les capacités du porteur |
| **Lentille Zoom** (Zoom Lens) | +20% précision quand le porteur agit après la cible |
| **Poudre Claire** (Bright Powder) | ×0.9 précision des attaques visant le porteur |
| **Encens Doux** (Lax Incense) | ×0.9 précision des attaques visant le porteur |

### Objets flinch

| Objet | Effet |
|-------|-------|
| **Roche Royale** (King's Rock) | +10% chances d'apeurer sur tout move offensif sans flinch propre |
| **Croc Rasoir** (Razor Fang) | Identique à Roche Royale (flavor différent) |

Le bonus de flinch ne se cumule **pas** avec les capacités qui ont déjà une chance d'apeurer.

### Nouveau en v2026.7.1 (12 objets)

| Objet | Effet |
|-------|-------|
| **Veste de Combat** (Assault Vest) | ×1.5 Défense Spéciale ; verrouille le porteur hors des capacités de statut |
| **Grosse Racine** (Big Root) | +30% de PV rendus par les capacités de drain du porteur |
| **Herbe Mental** (Mental Herb) | Soigne Provoc / Encore / Entrave / Attraction / Anti-Soin dès qu'ils sont infligés ; usage unique |
| **Ballon** (Air Balloon) | Immunité de type Vol contre les capacités Sol, terrains et pièges au sol ; éclate au premier coup subi |
| **Lunettes Filtre** (Safety Goggles) | Immunité aux capacités Poudre et aux dégâts de Tempête de Sable |
| **Pare-Effet** (Protective Pads) | Les capacités de contact du porteur ignorent les effets de contact subis par la cible (Casque Brut, Statik, etc.) |
| **Talisman Sain** (Clear Amulet) | Bloque toute baisse de stat infligée par un adversaire (les baisses auto-infligées passent) |
| **Gant de Boxe** (Punching Glove) | ×1.1 dégâts sur les capacités de type Poing ; ces capacités perdent leur flag contact |
| **Spray Gorge** (Throat Spray) | +1 Attaque Spéciale après l'usage d'une capacité sonore par le porteur ; usage unique |
| **Métronome** (Metronome) | +10% dégâts par usage consécutif de la même capacité, jusqu'à +100% au 10e usage ; se réinitialise si la capacité change |
| **Bouton Fuite** (Eject Button) | Téléporte le porteur vers sa zone de spawn après avoir encaissé un coup dont il survit ; usage unique |
| **Carton Rouge** (Red Card) | Téléporte l'attaquant vers sa zone de spawn après avoir touché le porteur ; usage unique |

Glu (voir talents ci-dessous) bloque tous ces effets quand l'objet du porteur est visé pour retrait/vol/échange.

---

## Talents (expansion)

**104 talents** sont désormais dans le jeu. Voici les ajouts notables de la v2026.6.4 :

### Talents Tier A (nouveaux)

| Talent | Effet |
|--------|-------|
| **Téméraire** (Hustle) | ×1.5 Attaque, ×0.8 précision sur les capacités physiques |
| **Rivalité** (Rivalry) | ×1.25 dégâts contre les cibles du même genre ; ×0.75 contre genre opposé |
| **Lentiteintée** (Tinted Lens) | Les attaques peu efficaces infligent des dégâts normaux (×1 au lieu de ×0.5 ou ×0.25) |
| **Régé-Force** (Regenerator) | Restaure 1/3 des PV max à la fin du tour où le porteur tombe au combat |
| **Sniper** | Les coups critiques infligent ×2.25 au lieu de ×1.5 |
| **Colérique** (Anger Point) | Porte l'Attaque à +6 quand le porteur subit un coup critique |
| **Acharné** (Defiant) | +2 Attaque quand un adversaire abaisse l'une des stats du porteur |
| **Battant** (Competitive) | +2 Atq Spé quand un adversaire abaisse l'une des stats du porteur |
| **Inconscient** (Oblivious) | Immunisé contre Attirance et Provoc |
| **Querelleur** (Scrappy) | Les capacités Normal et Combat touchent les types Spectre normalement |
| **Multi-Coups** (Skill Link) | Les capacités multi-coups touchent toujours le nombre maximum de fois |

### Talents Tier B (nouveaux)

| Talent | Effet |
|--------|-------|
| **Vaccin** (Immunity) | Impossible d'être empoisonné |
| **Baigne Sable** (Sand Spit) | Déclenche une Tempête de Sable quand le porteur est touché |
| **Rideau Neige** (Snow Cloak) | +20% d'esquive sous Neige |
| **Phobique** (Rattled) | +1 Vitesse quand touché par un move Insecte, Spectre ou Ténèbres |
| **Mue** (Shed Skin) | 30% de chances de soigner tout statut majeur en fin de tour |
| **Hydratation** (Hydration) | Soigne tout statut majeur en fin de tour si la Pluie est active |
| **Cuvette** (Water Compaction) | +2 Défense quand touché par un move Eau |
| **Corps Gel** (Ice Body) | Restaure 1/16 PV max par tour sous Neige |
| **Écaille Spéciale** (Filter) | Les attaques super-efficaces infligent ×0.75 au lieu de la valeur pleine |
| **Sécheresse** (Drought) | Déclenche le Soleil à l'entrée en combat |

### Talents Tier C (nouveaux)

| Talent | Effet |
|--------|-------|
| **Engrais** (Overgrow) | ×1.5 aux capacités Plante quand PV ≤ 1/3 |
| **Brasier** (Blaze) | ×1.5 aux capacités Feu quand PV ≤ 1/3 |
| **Torrent** | ×1.5 aux capacités Eau quand PV ≤ 1/3 |
| **Essaim** (Swarm) | ×1.5 aux capacités Insecte quand PV ≤ 1/3 |
| **Force Soleil** (Solar Power) | ×1.5 Atq Spé sous Soleil ; perd 1/8 PV/tour sous Soleil |
| **Force Sable** (Sand Force) | ×1.3 aux capacités Roche, Sol, Acier sous Sable |
| **Peau Sèche** (Dry Skin) | Restaure 1/4 PV si touché par Eau ; ×1.25 depuis Feu ; perd 1/8 PV/tour sous Soleil, gagne 1/8 sous Pluie |
| **Feuille Garde** (Leaf Guard) | Immunisé aux statuts sous Soleil |
| **Envelocape** (Overcoat) | Immunisé aux dégâts météo et aux capacités poudre |
| **Armurouillée** (Iron Barbs) | Les attaquants au contact perdent 1/8 PV max |
| **Pieds Confus** (Tangled Feet) | +20% d'esquive quand confus |
| **Pied Véloce** (Swift Foot) | ×1.3 précision (identique à Œil Composé) |
| **Anti-Bruit** (Soundproof) | Immunisé aux capacités sonores |
| **Télécharge** (Download) | Au début du combat : +1 Atq Spé si la Déf Spé adverse est plus basse que sa Déf (sinon +1 Attaque) |
| **Peau Miracle** (Wonder Skin) | Les capacités de statut ciblant le porteur ont 50% de précision |
| **Analyste** (Analytic) | ×1.3 dégâts quand le porteur agit après la cible |
| **Puanteur** (Stench) | 10% de chances d'apeurer la cible avec les attaques au contact |
| **Suintement** (Poison Touch) | 30% de chances d'empoisonner la cible avec les attaques au contact |
| **Boom Final** (Final Gambit) | Met le lanceur K.O. ; inflige à la cible des dégâts égaux aux PV actuels du lanceur |
| **Infiltration** (Infiltrator) | Les attaques contournent Protection, Mur Lumière et Clonage |

### Nouveau en v2026.7.1 (9 talents)

| Talent | Effet |
|--------|-------|
| **Sans Limite** (Sheer Force) | Supprime les effets secondaires des capacités du porteur pour ×1.3 de puissance en plus |
| **Sérénité** (Serene Grace) | Double la chance des effets secondaires du porteur (plafond 100%) |
| **Brise Moule** (Mold Breaker) | Ignore les talents défensifs « cassables » de la cible |
| **Gloutonnerie** (Gluttony) | Mange les baies de pincement à 50% PV au lieu de 25% |
| **Tension** (Unnerve) | Les ennemis à proximité ne peuvent pas manger leurs baies tenues tant que le porteur est actif |
| **Moiteur** (Damp) | Bloque les capacités auto-destructrices (Destruction, Explosion) et le recul de Boom Final, depuis n'importe où sur le terrain |
| **Cœur Soin** (Healer) | 30% de chances en fin de tour de soigner un statut majeur sur chaque allié dans un rayon 2 |
| **Garde-Ami** (Friend Guard) | Les alliés dans un rayon 2 subissent ×0.75 dégâts ; cumulable avec Reflet/Mur Lumière (plancher combiné ×0.375) |
| **Glu** (Sticky Hold) | L'objet du porteur ne peut être retiré, volé ou échangé |

---

## Ajouts de Johto (Gen 2)

- **Farceur** : les capacités de statut du porteur coûtent 25 % de CT en moins, il rejoue donc plus tôt. Une capacité de statut lancée ainsi échoue sur un ennemi de type Ténèbres.
- **Vive Griffe** : quand le porteur finit son tour, il a 3 chances sur 16 que le coût en CT du tour soit divisé par deux. L'objet s'affiche quand il se déclenche.
- **Baie Oran** : mangée à la moitié des PV ou moins, elle rend 10 PV.
- **Miroir Magik** : une capacité de statut ennemie qui vise le porteur, comme Cage-Éclair ou Onde Folie, est renvoyée à son lanceur. Les pièges posés au sol ne sont pas renvoyés.
- **Plus** : les capacités spéciales font ×1,5 tant qu'un allié avec Plus ou Moins se tient à 2 cases au plus.
- **Télépathe** : le porteur ne prend aucun dégât des capacités de ses alliés.
- **Frustration** et **Retour** : puissance fixe de 102.
- **Aéroblast** frappe une seule cible jusqu'à 4 cases. **Éruption** frappe tous les Pokemon à 2 cases ou moins du lanceur, alliés compris, et frappe d'autant plus fort qu'il lui reste de PV.

## Météo

La météo est activée par une capacité (Zénith, Danse-Pluie, Tempête de Sable, Poudreneige) et dure 5 tours (8 avec Roche Chaude). La **Guerre des Météos** : si deux Pokemon activent une météo au même tour, c'est le plus lent qui l'emporte.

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

---

## K.O. en un coup (v2026.7.1)

Quatre capacités emblématiques qui mettent K.O. la cible d'un seul coup réussi — réinventées en formes tactiques plutôt qu'en cible unique.

| Capacité | Type | Forme | Précision |
|----------|------|-------|-----------|
| **Abîme** (Fissure) | Sol | Ligne droite, 3 cases | 30% |
| **Guillotine** | Normal, contact | Cible unique | 30% |
| **Empal'Korne** (Horn Drill) | Normal, contact | Ligne transperçante, 2 cases | 30% |
| **Glaciation** (Sheer Cold) | Glace | Cône, 2 cases | 30% si le lanceur est de type Glace, 20% sinon |

- Le jet de précision est **plat** — il ignore les crans de précision/esquive, les talents/objets de précision, la Gravité et la météo. Une cible verrouillée est toujours touchée.
- Toucher plusieurs cibles (formes Ligne/Cône) fait rouler le jet de précision **indépendamment pour chaque cible** — un seul lancer peut mettre K.O. zéro, une ou plusieurs cibles.
- **Contres** : **Fermeté** (Sturdy) accorde l'immunité totale (contournée par Brise Moule). **Ceinture Force** (Focus Sash) et **Ténacité** (Endure) laissent la cible à 1 PV. **Protection** / **Détection** bloquent entièrement. **Clonage** (Substitute) absorbe le coup. Les immunités de type standards s'appliquent (Spectre vs Normal, Vol/Lévitation vs Sol), plus une règle spéciale : **les Pokemon de type Glace sont immunisés contre Glaciation**.

---

## Sacrifice et self-K.O. (v2026.7.1)

Des capacités où le lanceur se met K.O. volontairement en échange d'un effet puissant.

| Capacité | Effet |
|----------|-------|
| **Explosion** | Self-K.O. + grosse zone de dégâts centrée sur le lanceur |
| **Explo-Brume** (Misty Explosion) | Identique à Explosion, type Fée |
| **Souvenir** (Memento) | Self-K.O. + baisse l'Attaque et l'Attaque Spéciale de la cible de 2 crans |
| **Tout ou Rien** (Final Gambit) | Inflige des dégâts fixes égaux aux PV actuels du lanceur (type Combat, efficacité de type complète) ; le lanceur ne meurt que si le coup connecte réellement |
| **Vœu Soin** (Healing Wish) | Le **premier move de résurrection** du jeu. Cible n'importe quelle case dans un rayon 3 : un allié K.O. est ressuscité à 50% de ses PV max, un allié vivant est soigné à 100% ; dans les deux cas les statuts sont nettoyés et le lanceur meurt |
| **Lien du Destin** (Destiny Bond) | Effet volatile propre au lanceur : si celui-ci est mis K.O. avant son prochain tour, celui qui a porté le coup fatal meurt aussi |
| **Rancune** (Grudge) | Effet volatile propre au lanceur : si celui-ci est mis K.O. par une capacité avant son prochain tour, cette capacité est verrouillée en permanence chez l'attaquant pour le reste du combat |

Explosion et Explo-Brume sont bloquées par **Moiteur** (Damp). Les autres capacités self-K.O. de cette famille ne sont **pas** bloquées par Moiteur — le lanceur meurt quoi qu'il arrive une fois son effet résolu.

---

## Match nul (v2026.8.2)

Un combat se termine normalement dès qu'une seule équipe a encore un Pokemon vivant. Il peut aussi se terminer par un **match nul** — aucun vainqueur déclaré — quand toutes les équipes restantes sont anéanties dans la même résolution.

- **Déclencheur typique** : une capacité self-K.O. — **Explosion**, **Explo-Brume** (Misty Explosion) ou **Destruction** (Self-Destruct) — qui achève le dernier adversaire encore debout pendant que le souffle amène aussi son propre lanceur à 0 PV.
- **Couvre aussi Lien du Destin** (Destiny Bond) : si son lanceur est mis K.O. avant son prochain tour, celui qui a porté le coup fatal meurt aussi. Si cela vide toutes les équipes restantes, le combat se termine par un match nul plutôt qu'une victoire pour le Pokemon qui a porté le dernier coup.
- **Un verdict ne peut que s'aggraver dans une résolution, jamais s'améliorer** : si le moteur voit d'abord un vainqueur (une équipe anéantie, les autres encore debout) et qu'un K.O. ultérieur dans la **même** résolution anéantit ensuite toutes les autres équipes aussi, le résultat se dégrade en match nul. Il ne peut jamais basculer dans l'autre sens, et le jeu n'affiche jamais un vainqueur puis ne se corrige — une fois un résultat affiché, il est définitif.
- L'écran de fin affiche **« Match nul »** avec le message *« Double K.O. — personne ne l'emporte ! »*, et le journal de combat enregistre *« Double K.O. — match nul ! »*.

---

## Capacités de manipulation d'objet tenu (v2026.7.1)

Douze capacités qui volent, retirent, échangent, lancent ou mangent l'objet tenu de la cible.

| Capacité | Effet |
|----------|-------|
| **Sabotage** (Knock Off) | ×1.5 dégâts si la cible porte un objet retirable, puis le retire |
| **Larcin** (Thief) | Dégâts + vole l'objet de la cible, uniquement si le lanceur n'a rien en main |
| **Implore** (Covet) | Identique à Larcin (flavor différent) |
| **Tour de Magie** (Trick) | Échange les objets inconditionnellement (échoue seulement si les deux mains sont vides) |
| **Passe-Passe** (Switcheroo) | Identique à Tour de Magie |
| **Dégommage** (Fling) | Lance l'objet du lanceur sur la cible pour des dégâts (la puissance dépend de l'objet) ; certains objets ajoutent un effet secondaire (Orbe Flamme brûle, Orbe Toxique empoisonne gravement, Roche Royale/Croc Rasoir apeurent, une baie lancée est mangée par la cible) |
| **Picore** (Pluck) | Dégâts ; si la cible porte une baie, le lanceur la mange (et en profite) |
| **Piqûre** (Bug Bite) | Identique à Picore |
| **Calcination** (Incinerate) | Dégâts ; détruit la baie ou gemme de la cible sans déclencher d'effet |
| **Gaz Corrosif** (Corrosive Gas) | Retire entièrement l'objet de la cible, sans dégâts |
| **Recyclage** (Recycle) | Restaure l'objet du lanceur après qu'il a été consommé |
| **Éructation** (Belch) | Capacité très puissante, utilisable seulement après que le lanceur a mangé une baie dans ce combat |

Le **Clonage** (Substitute) bloque la partie manipulation d'objet de toutes ces capacités (les dégâts touchent quand même le clone normalement). **Glu** (Sticky Hold) bloque tout retrait, vol ou échange visant son porteur.

---

## Capacités de copie de move (v2026.7.1)

| Capacité | Effet |
|----------|-------|
| **Métronome** (Metronome) | Utilise une capacité aléatoire parmi tout le pool de capacités implémentées |
| **Blabla Dodo** (Sleep Talk) | Utilise une capacité aléatoire de son propre moveset ; utilisable uniquement endormi |
| **Mimique** (Mirror Move) | Répète la dernière capacité utilisée par la cible |
| **Photocopie** (Copycat) | Répète la dernière capacité utilisée par n'importe qui sur le terrain |
| **Copie** (Mimic) | Remplace définitivement son propre emplacement par la dernière capacité de la cible |
| **Gribouille** (Sketch) | Identique à Copie |

Pour les tirages aléatoires (Métronome, Blabla Dodo), le jeu révèle la **forme** de la capacité tirée sur la grille avant de viser — mais cache son nom jusqu'à la résolution.

---

## Capacités de manipulation de type (v2026.7.1)

| Capacité | Effet |
|----------|-------|
| **Conversion** | Le lanceur devient du type de la 1ère capacité de son propre moveset |
| **Conversion 2** | Le lanceur devient d'un type qui résiste à la dernière capacité utilisée par la cible |
| **Copie-Type** (Reflect Type) | Le lanceur copie le(s) type(s) actuel(s) de la cible |
| **Détrempage** (Soak) | La cible devient de type Eau pur |
| **Flamme Ultime** (Burn Up) | Capacité de dégâts type Feu ; au contact, le lanceur perd son type Feu pour le reste du combat (échoue entièrement si le lanceur n'est pas de type Feu) |

Ces capacités mutent le type d'un Pokemon **en plein combat** — les badges du panneau d'info reflètent toujours le type effectif actuel.

---

## Capacités de manipulation de talent (v2026.7.1)

| Capacité | Effet |
|----------|-------|
| **Soucigraine** (Worry Seed) | Remplace le talent de la cible par Insomnia et la réveille |
| **Suc Digestif** (Gastro Acid) | Supprime le talent de la cible pour le reste du combat |
| **Imitation** (Role Play) | Le lanceur copie le talent actuel de la cible |
| **Échange** (Skill Swap) | Le lanceur et la cible échangent leurs talents |

Si une cible perd Lévitation de cette façon alors qu'elle survole de la lave, de l'eau profonde ou un piège, les conséquences (noyade, brûlure, piégeage) s'appliquent **immédiatement**.

---

## Capacités de manipulation de stats (v2026.7.1)

Des capacités qui réinitialisent, copient, inversent ou échangent les **crans de stats** plutôt que de les augmenter ou baisser directement.

| Capacité | Effet |
|----------|-------|
| **Buée Noire** (Haze) | Réinitialise les crans de stats de tous les Pokemon (alliés, ennemis et lanceur) dans un rayon 3 |
| **Boost** (Psych Up) | Le lanceur copie les crans de stats actuels de la cible |
| **Bain de Smog** (Clear Smog) | Capacité de dégâts type Poison ; réinitialise les crans de stats de la cible après le coup |
| **Renversement** (Topsy-Turvy) | Inverse tous les crans de stats de la cible (un +2 devient un −2) |
| **Permugarde** (Guard Swap) | Le lanceur et la cible échangent leurs crans de Défense et Défense Spéciale |
| **Permuforce** (Power Swap) | Le lanceur et la cible échangent leurs crans d'Attaque et Attaque Spéciale |
| **Permuvitesse** (Speed Swap) | Le lanceur et la cible échangent leur **Vitesse brute** (pas seulement les crans) |
| **Permucœur** (Heart Swap) | Le lanceur et la cible échangent les 7 crans de stats |

La plupart sont bloquées par le **Clonage** (Substitute) quand utilisées contre un ennemi. Buée Noire ignore le Clonage (c'est une réinitialisation de zone, pas un débuff ciblé).

---

## Capacités de champ global (v2026.7.1)

Des effets à grande échelle, distincts des zones de Champ de terrain plus petites décrites plus haut.

| Capacité | Effet |
|----------|-------|
| **Gravité** (Gravity) | Zone de rayon 3 : les Pokemon Vol/lévitants à l'intérieur sont cloués au sol (perdent leur immunité Sol), la précision est boostée ×5/3 contre les défenseurs dans la zone, et les capacités aériennes (Vol, Rebond) sont bloquées pour les lanceurs dans la zone |
| **Zone Étrange** (Wonder Room) | Zone de rayon 3 : échange Défense et Défense Spéciale pour tout Pokemon à l'intérieur lors du calcul des dégâts |
| **Zone Magique** (Magic Room) | Zone de rayon 3 : neutralise les effets d'objet tenu pour tout Pokemon à l'intérieur (l'objet reste équipé, juste inerte). Un porteur de Ballon à l'intérieur touche le sol, mais son Ballon n'éclate pas |
| **Vent Arrière** (Tailwind) | Un vent directionnel global unique (N/S/E/O) — pas une zone. Tout Pokemon des deux camps orienté dans le sens du vent gagne ×1.5 CT (agit plus souvent) |

Gravité, Zone Étrange et Zone Magique sont posées comme les Champs de terrain (re-caster au même endroit remplace, ailleurs coexiste) et durent 5 tours de l'horloge du lanceur avec une horloge fantôme. Vent Arrière est unique et global — le re-caster remplace la direction et réinitialise sa durée.

Le clouage au sol par Gravité ou Zone Magique se juge case par case pendant un déplacement : un piège ou une case de lave dans la zone compte, ceux hors zone sont survolés. La lave et l'eau profonde situées dans la zone ne sont plus proposées comme destination. Un Pokemon Vol cloué au sol perd aussi son immunité de type au terrain et profite du Champ Herbu. Poser l'une de ces zones sur un Pokemon qu'elle cloue au-dessus de la lave ou d'un piège applique l'effet tout de suite.

Depuis la v2026.7.3, Zone Magique neutralise correctement cinq effets d'objet tenu supplémentaires pour quiconque se trouve à l'intérieur : **Cape Obscure** (immunité aux effets secondaires), **Carapace Mue** (immunité totale au piégeage), **Accro Griffe** (durée de piège forcée au max), **Bande Étreinte** (dégâts de piège doublés) et **Pierrallégée** (poids divisé par deux).

---

## Capacités de phazing (v2026.7.1)

Ce jeu n'a pas de banc, donc les capacités canon « renvoyer la cible au banc » l'éjectent plutôt vers sa propre **zone de spawn**.

| Capacité | Effet |
|----------|-------|
| **Cyclone** (Whirlwind) | Éjecte tous les ennemis adjacents au lanceur, 0 dégâts |
| **Hurlement** (Roar) | Attaque en cône sonore ; éjecte tous les ennemis touchés, 0 dégâts — perce le Clonage |
| **Projection** (Circle Throw) | Dégâts de contact type Combat, puis éjecte la cible |
| **Anti-Air** (Smack Down) | Voir Capacités de dégâts utilitaires plus bas — cloue une cible Vol au sol plutôt que de l'éjecter |

Le Pokemon éjecté conserve ses crans de stats et ses effets volatiles — c'est un **repositionnement**, pas une réinitialisation complète de switch. Si aucune case sûre n'est disponible dans la zone de spawn de la cible, la capacité échoue pour cette cible.

---

## Capacités de verrouillage multi-tour (v2026.7.1)

Des capacités qui forcent le lanceur à répéter la même attaque pendant 2-3 tours.

| Capacité | Type | Verrou |
|----------|------|--------|
| **Mania** (Thrash) | Normal | 2-3 tours → Confusion sur soi |
| **Danse Fleurs** (Petal Dance) | Plante | 2-3 tours → Confusion sur soi |
| **Colère** (Outrage) | Dragon | 2-3 tours → Confusion sur soi |
| **Grand Courroux** (Raging Fury) | Feu | 2-3 tours → Confusion sur soi |
| **Brouhaha** (Uproar) | Normal, sonore | 3 tours, pas de Confusion ; une aura mobile de rayon 3 empêche (et réveille) les Pokemon endormis à proximité |
| **Ball'Glace** (Ice Ball) | Glace | Clone snowball de Roulade — pas de verrou, puissance et portée augmentent à chaque lancer consécutif |

Sur cette grille tactique, seul le **choix de la capacité** est verrouillé — vous pouvez toujours vous déplacer et changer de cible librement à chaque tour pendant le verrou, exactement comme Provoc ou Encore.

---

## Capacités de priorité et de timing (v2026.7.1)

Ce jeu n'a pas de système de priorité de capacité — l'ordre des tours repose entièrement sur le Charge Time. Cette famille réinterprète des capacités canon à saveur de priorité via d'autres mécaniques.

| Capacité | Mécanique |
|----------|-----------|
| **Bluff** (Fake Out) | Utilisable seulement lors de la toute première action du lanceur dans le combat ; apeure garanti |
| **Escarmouche** (First Impression) | Utilisable seulement lors de la toute première action du lanceur dans le combat ; grande puissance |
| **Coup Bas** (Sucker Punch) | Ne touche que si la dernière action de la cible était une attaque — sinon la capacité échoue (le CT est quand même dépensé) |
| **Mitra-Poing** (Focus Punch) | Charge pendant un tour ; tout coup direct reçu pendant la charge annule l'attaque |
| **Bec-Canon** (Beak Blast) | Charge pendant un tour ; le lanceur brûle quiconque le touche au contact pendant la charge, sans annuler l'attaque (aucun apprenant Gen 1 pour l'instant) |
| **Carapiège** (Shell Trap) | Charge pendant un tour ; ne se déclenche que si le lanceur subit un coup **physique** pendant la charge, touchant tout le monde (alliés compris) dans une zone de rayon 1 (aucun apprenant Gen 1 pour l'instant) |

---

## Capacités axées sur les coups critiques (v2026.7.1)

| Capacité | Effet |
|----------|-------|
| **Puissance** (Focus Energy) | +2 crans de critique persistants sur le lanceur |
| **Affilage** (Laser Focus) | Garantit un coup critique sur la toute prochaine capacité offensive du lanceur |
| **Cri Draconique** (Dragon Cheer) | +1 cran de critique pour un allié (+2 si cet allié est de type Dragon) |
| **Yama Arashi** (Storm Throw) | Capacité de dégâts type Combat qui est toujours critique |
| **Dark Lariat** (Darkest Lariat) | Capacité de dégâts type Ténèbres qui ignore les crans défensifs (Défense et Défense Spéciale) de la cible |

Les effets qui forcent un coup critique sont quand même bloqués par **Coque Armure** / **Muscle Coque** (Battle Armor / Shell Armor) sur la cible.

---

## Capacités de dégâts utilitaires (v2026.7.1)

| Capacité | Effet |
|----------|-------|
| **Faux-Chage** (False Swipe) | Capacité de dégâts type Normal qui ne peut jamais mettre K.O. — laisse toujours au moins 1 PV |
| **Croc Fatal** (Super Fang) | Inflige des dégâts égaux à la moitié des PV **actuels** de la cible ; peut mettre K.O. |
| **Ruse** (Feint) | Touche même à travers Protection / Détection |
| **Anti-Air** (Smack Down) | Capacité de dégâts type Roche ; cloue durablement au sol une cible Vol ou lévitante (retire l'immunité Sol, annule une charge Vol/Rebond en cours) |
| **Poursuite** (Pursuit) | Double les dégâts quand elle touche le dos exposé d'une cible (se cumule avec le bonus universel d'attaque dans le dos, pour ×2.3 au total) |
| **Corps Perdu** (Vital Throw) | Ne rate jamais |

---

## Capacités de buff et de statut (v2026.7.1)

| Capacité | Effet |
|----------|-------|
| **Malédiction** (Curse) | Si le lanceur est de type Spectre : sacrifie 50% de ses PV max pour infliger à une cible dans un rayon 3 une malédiction illimitée de 25% de dégâts par tour. Sinon : buff sur soi, −1 Vitesse / +1 Attaque / +1 Défense |
| **Bâillement** (Yawn) | La cible s'endort au **début de son tour suivant**, lui laissant une dernière action avant de sombrer |
| **Cognobidon** (Belly Drum) | Sacrifie 50% des PV max du lanceur pour porter directement son Attaque au maximum (+6 crans) |
| **Acupression** (Acupressure) | +2 crans sur une stat de combat tirée au hasard (Attaque, Défense, Attaque Spéciale, Défense Spéciale ou Vitesse) — ciblable sur soi ou un allié |
| **Attraction** (Attract) | Rend amoureuse une cible de sexe opposé |
| **Vol Magnétik** (Magnet Rise) | Lévitation complète pendant 5 tours — immunisé aux capacités Sol, survole la lave, l'eau profonde et les pièges au sol. Annulé prématurément par la Gravité ou par un clouage au sol (Anti-Air) ; si l'effet expire au-dessus d'un terrain dangereux, l'effet de terrain s'applique immédiatement |

---

## Capacités de ciblage grille (v2026.7.1)

Des réinterprétations de capacités canon « rediriger l'attention de l'adversaire » pour la grille tactique.

| Capacité | Effet |
|----------|-------|
| **Par Ici** (Follow Me) | Tous les ennemis dans un rayon 4 en diamant autour du lanceur se tournent pour lui faire face, exposant leur dos aux alliés du lanceur |
| **Poudre Fureur** (Rage Powder) | Identique à Par Ici, en plus d'être une capacité Poudre (bloquée par les cibles de type Plante, Envelocape et Lunettes Filtre) |
| **Après Vous** (After You) | Un allié dans un rayon 3 est promu pour agir **immédiatement après** dans l'ordre des tours |
| **Interversion** (Ally Switch) | Le lanceur et un allié dans un rayon 3 échangent leurs positions ; les effets de terrain (lave, eau profonde, pièges) se redéclenchent sur les deux cases d'arrivée |

---

## Morphing et Imposteur (v2026.7.2)

**Morphing** (Transform) transforme le lanceur en une copie intégrale de sa cible : même espèce, mêmes stats de base, mêmes crans de stats actuels, les quatre capacités de la cible (chacune avec 5 PP), le même talent et le même typage. La copie dure **jusqu'à la fin du combat** — elle ne s'estompe pas après un nombre de tours donné.

- Les PV ne sont pas copiés : le lanceur conserve ses propres PV actuels et maximum.
- Les objets tenus, statuts et effets volatils du lanceur ne sont pas affectés par la transformation.
- Copier un Pokemon protégé par un Clonage, ou déjà transformé, échoue silencieusement.

**Imposteur** (Imposter) est la version talent de cette mécanique : dès l'entrée en combat de son porteur, il déclenche automatiquement un Morphing sur l'ennemi vivant le plus proche sur la grille — sans consommer d'emplacement de capacité. Il ne se déclenche pas une seconde fois une fois la transformation effectuée, et refuse de copier une cible dont le talent effectif est lui-même Imposteur (pour éviter une boucle de miroir infinie).

**Métamorph** (Ditto) est l'unique porteur d'Imposteur du roster actuel : 48 dans chaque stat de base, type Normal, et une seule capacité — Morphing — jusqu'à ce qu'il copie un adversaire.

---

## Ring-out (v2026.7.2)

Certaines cartes permettent de remporter un combat en éjectant simplement un ennemi hors du champ de bataille, plutôt qu'en rognant ses PV.

**Le Mur** est une arène de glace pyramidale de 16×16 construite autour de cette idée : un plateau de glace surélevé (hauteur ≈4) domine le centre, entouré de falaises abruptes sur la plupart des côtés, avec seulement deux rampes (aux bords est et ouest de la carte) offrant un passage sûr pour monter ou descendre.

Une attaque à recul — **Draco-Queue** (Dragon Tail), **Coud'Krâne** (Skull Bash) ou **Draco-Charge** (Dragon Rush) — utilisée près du bord du plateau peut transformer un coup ordinaire en K.O., de deux façons :

- **Chute depuis la hauteur** : repousser une cible hors du plateau applique le barème standard de dégâts de chute (voir [Hauteur et relief](#hauteur-et-relief)) — une chute de 4 niveaux ou plus (la hauteur totale du plateau) est un K.O. instantané.
- **Réaction en chaîne sur la glace** : le plateau et ses abords étant couverts de glace, une cible qui atterrit sur la glace après un recul continue de glisser dans la même direction (voir [Terrains](#terrains)) jusqu'à percuter un obstacle, entrer en collision avec un autre Pokemon, ou atteindre le bord de la carte — transformant souvent une modeste poussée d'une case en une longue glissade qui l'envoie chuter du rebord.

**Immunités** : les Pokemon de type Glace et Vol ne glissent jamais sur la glace et sont immunisés aux dégâts de chute — les choix les plus sûrs pour jouer agressivement près des bords du Mur.

---

## Immunité aux capacités poudre (v2026.7.3)

Les Pokemon de type Plante ignorent totalement toute **capacité poudre** — Poudre Dodo (Sleep Powder), Para-Spore (Stun Spore), Poudre Toxik (Poison Powder), Spore, et le reste de la famille n'ont aucun effet sur eux, conformément à la règle canon des jeux. Ceci se cumule avec les immunités d'objet/talent déjà existantes : Lunettes Filtre (Safety Goggles) et Envelocape (Overcoat) bloquaient déjà les capacités poudre quel que soit le type.

---

## Montée en puissance de Boul'Armure (v2026.7.3)

**Boul'Armure** (Defense Curl) double désormais la puissance de **Roulade** (Rollout) et **Ball'Glace** (Ice Ball) pour le reste du combat une fois utilisée. Ce bonus se cumule multiplicativement avec la montée en puissance en boule de neige des deux capacités (la puissance double à chaque coup consécutif réussi, de 30 jusqu'à 480) — un lanceur ayant utilisé Boul'Armure peut donc pousser une Roulade ou Ball'Glace pleinement montée jusqu'à **960 de puissance**.

---

## Reprise d'un combat en cours (v2026.8.1)

Si votre onglet de navigateur recharge, ou si le jeu est déchargé de la mémoire en plein combat (fréquent sur mobile quand l'écran se verrouille), une entrée **Reprendre le combat** apparaît au menu principal la prochaine fois que vous ouvrez le jeu.

Rien de l'état du combat n'est sauvegardé directement — ni PV, ni positions, ni jauges. Le jeu sauvegarde plutôt la **séquence d'actions** jouées jusque-là, avec la graine aléatoire du combat, et à la reprise **rejoue chaque action depuis le début** sur un combat neuf. Comme ce sont exactement les mêmes règles qui rejouent exactement les mêmes entrées, tout revient identique : PV, jauges de Charge Time, pièges au sol, compteurs de statut, révélations d'objet et de talent (voir Information ennemie cachée ci-dessus), verrouillages multi-tours — jusqu'au moindre détail.

Quelques précisions :

- Le journal de combat est intégralement reconstruit à la reprise, pour pouvoir remonter tout ce qui s'est passé avant l'interruption.
- Une sauvegarde n'est proposée que si elle peut réellement être rejouée : si le jeu a été mis à jour depuis son enregistrement, ou si le combat était déjà terminé, l'entrée n'apparaît pas et l'ancienne sauvegarde est effacée plutôt que de risquer un rejeu cassé.
- Un Pokemon dont le genre n'a pas été fixé dans le Constructeur d'équipe est désormais tiré depuis la graine aléatoire du combat plutôt que par un tirage indépendant, donc son genre (dont dépend **Attraction**) ne peut plus changer si vous reprenez ce même combat plus tard.

---

## Jeu en ligne (v2026.9.1)

Vous pouvez affronter d'autres joueurs directement depuis votre navigateur, sans compte et sans serveur de jeu : les navigateurs se connectent directement entre eux. Disponible en duel ou en mêlée générale, de 2 à 12 joueurs.

- **Créez ou rejoignez avec un code à 5 caractères.** Celui qui crée la partie prend le siège d'hôte et reçoit un code court à partager comme vous voulez (Discord, SMS, etc.) ; les autres le saisissent pour prendre la prochaine place libre.
- **Pas d'écran de salon séparé.** La salle d'attente, c'est l'écran d'équipe : le code partagé s'y affiche, chacun compose et valide son équipe, et se déclare « Prêt » avant que l'hôte puisse lancer le combat.
- **Le placement est simultané et caché.** Au lieu de placer les Pokemon un par un à tour de rôle, chaque joueur place toute son équipe en même temps, à l'abri des regards, dans une fenêtre de 90 secondes. Ce qui n'est pas placé à la fin de la fenêtre est posé automatiquement, pour qu'une connexion lente ne coûte jamais la partie.
- **Être éliminé ne met pas fin à votre partie.** Si votre dernier Pokemon tombe dans un combat à plus de deux équipes, un choix s'offre à vous : continuer à regarder la suite du combat avec une caméra libre, ou retourner au menu principal. Si vous continuez à regarder, vous pouvez ouvrir le menu de combat à tout moment. Il ne vous prévient plus que le temps de votre tour s'écoule, puisque vous n'avez plus de tour.
- **Le jeu encaisse une mauvaise connexion.** Si vous êtes déconnecté, les autres joueurs attendent que vous reveniez et reprenez la partie exactement là où elle s'est arrêtée. Si c'est l'hôte qui part, une autre place prend discrètement le relais — personne n'a besoin de relancer la partie.

## Carte aléatoire (v2026.9.1)

Régler la carte sur **Aléatoire** sur l'écran d'équipe fait que personne ne connaît le champ de bataille avant que le combat ne démarre réellement — pas même le joueur qui l'a réglée ainsi. En ligne, cela vaut pour toute la table : la carte est tirée une seule fois, au lancement du combat, et tout le monde voit le même résultat.

## Ciblage de l'IA en mêlée générale (v2026.9.1)

À partir de trois équipes sur le terrain, l'IA ne traite plus tous les rivaux à égalité : les cibles appartenant à l'équipe qui a le plus de PV restants (en proportion de son maximum, pas en valeur brute) reçoivent un petit bonus d'attractivité, tandis que les cibles de l'équipe la plus faible reçoivent un petit malus. Toutes les autres équipes ne sont pas affectées.

C'est un coup de pouce léger, pas un acharnement : le biais ne départage que des cibles par ailleurs équivalentes. Un K.O. garanti ou un net avantage de type sur une autre cible l'emporte toujours, et quand toutes les équipes sont à peu près aussi vigoureuses, personne n'est désigné en particulier.

## Difficulté de l'IA (v2026.9.2)

Chaque emplacement contrôlé par l'ordinateur a son propre **niveau de difficulté**, réglé sur l'écran de sélection d'équipe, en solo comme en ligne. Le défaut est **Moyenne**. En ligne, seul l'**hôte** peut régler la difficulté des places IA.

| Difficulté | Objectif |
|---|---|
| **Facile** | Un enfant doit pouvoir la battre. |
| **Moyenne** | Quelqu'un qui connaît les types, le placement, les talents et les objets doit la battre. |
| **Difficile** | Du vrai challenge tactique et stratégique. |

La différence ne tient pas au hasard, mais à ce que l'IA regarde vraiment. Facile estime ses propres dégâts avec une formule grossière qui suppose un adversaire moyen : elle ignore l'efficacité de type, les talents, les objets et les crans de stat — elle peut donc envoyer une capacité Sol sur un Pokemon Vol sous vos yeux. Moyenne lit les vrais dégâts et achève une cible affaiblie plutôt que de s'empiler des buffs. Difficile évalue en plus le danger d'une case avant de s'y déplacer, prépare des éjections, et connaît déjà l'objet et le talent d'un adversaire non repéré.

## Son et musique (v2026.10.4)

Les combats ont du son, et le panneau de réglages donne à chaque type de son son propre volume :

- **Volume général**, au-dessus de tous les autres.
- **Effets** : coups, attaques et cris.
- **Musique de combat**.
- **Musique de menu**.
- **Interface** : sons des boutons et des menus.

Chaque volume a sa propre sourdine : on peut couper un type de son sans toucher aux autres. Le réglage **Cri au début du tour** choisit quels Pokemon crient quand leur tour commence : aucun, seulement les vôtres, ou tous.

Dans les menus, vous choisissez le **thème musical des menus** dans une liste. Pour la musique de combat, c'est l'hôte de la partie qui la choisit sur l'écran d'équipe : Aléatoire, Medley, ou une piste précise.

## Effets visuels des attaques (v2026.10.4)

Les attaques sont mises en scène par des effets visuels choisis selon la **famille de capacité** (et le type) : une capacité ressemble à ce qu'elle fait. Le coup tombe exactement à l'impact, avec une courte pause pour lui donner du poids.

## Vitesse des combats (v2026.10.4)

Le réglage **Vitesse des combats** du panneau de réglages a deux valeurs : **Normale** et **Instantanée**, qui joue les animations et les pauses entre événements beaucoup plus vite.

Le menu de combat est aussi disponible dans un combat entre IA.

## Révélation de l'équipe aléatoire (v2026.9.3)

Un camp réglé sur **Aléatoire** ne se voit pas tirer son équipe au moment où vous faites ce choix : l'équipe est tirée au lancement effectif du combat. En attendant, il n'y a simplement aucune équipe à montrer, ni sur l'écran de sélection d'équipe ni ailleurs.

Cela vaut pour **tous les camps**, IA comprise, et de la même façon que vous jouiez en solo, en chaise tournante ou en ligne.

## Revoir un combat (v2026.11.1)

Tout combat terminé peut être partagé et revu. Le replay est rejoué à partir des actions enregistrées : le combat se déroule donc exactement comme il s'est déroulé.

- **Partager.** Sur l'écran de victoire, la section **Replay** permet de **copier un code** (un bloc de texte qui commence par `PTR2.`) ou de **télécharger un fichier**. Envoyez l'un ou l'autre à un ami comme vous voulez. Il n'y a pas de lien à partager : le jeu est intégré à itch.io, qui ne transmet pas les paramètres d'un lien au jeu.
- **Regarder.** Depuis le menu principal, choisissez **Revoir un combat**, collez le code ou chargez le fichier, puis lancez. La barre de lecture permet de revenir au début, d'aller à l'action précédente ou suivante, de lire et mettre en pause, et de choisir la vitesse : ×0,5, ×1, ×2 ou ×4.
- **Rien n'est caché.** Un replay révèle l'objet tenu, le talent et les capacités de chaque Pokemon, et le jeu vous prévient avant le partage.
- **Local et en ligne.** Les deux se rejouent. Les abandons, absences et départs sont rejoués au même moment que dans le combat : dans une partie à trois joueurs ou plus, le replay continue donc après l'abandon, jusqu'au vrai vainqueur. Une partie 1v1 interrompue parce que les deux jeux ne concordaient plus n'a pas de replay.
- **Les codes survivent aux mises à jour.** Un code reste valable après une mise à jour du jeu, tant qu'elle ne change pas le déroulé de ce combat. Avant la lecture, le jeu vérifie que chaque action aboutit au même résultat que dans le combat d'origine ; si une mise à jour l'a changé (dégâts, talent, statistiques d'une espèce), le code est refusé avec un message plutôt que rejoué de travers. Les codes qui commencent par `PTR1.` (d'avant ce changement) ne se rejouent plus.
- **Collage.** Un code collé entre guillemets, entre accents graves ou dans un bloc de code (comme sur Discord) est accepté.
