🇫🇷 **Français** | 🇬🇧 [English](Mechanics)

# Mécaniques

Cette page décrit les règles détaillées du jeu pour les joueurs qui veulent comprendre comment fonctionne chaque système.

---

## Formule de dégâts

Basée sur la formule Pokemon Gen 5+, adaptée au contexte tactique :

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

## Attaques Dash

Les attaques à priorité des jeux Pokemon (Vive-Attaque, Mach Punch...) deviennent des **attaques Dash** dans Pokemon Tactics.

Le Pokemon se déplace en ligne droite et frappe le premier ennemi rencontré. C'est à la fois un déplacement et une attaque en une seule action.

- **Traverse les alliés** (comme le déplacement normal), bloqué par les ennemis et obstacles
- **Dash dans le vide** : si aucun ennemi sur le chemin, le Pokemon se déplace jusqu'à la case ciblée sans frapper
- Ne consomme **pas** le Déplacement — le Pokemon peut encore se déplacer après un Dash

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
