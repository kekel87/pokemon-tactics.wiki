🇫🇷 **Français** | 🇬🇧 [English](How-to-Play)

# Comment jouer

## Vue d'ensemble

Pokemon Tactics est un jeu de combat tactique au tour par tour sur une grille isométrique. Chaque Pokemon dispose d'une action **Déplacement + Attaque** par tour : un déplacement et une attaque (dans n'importe quel ordre). L'objectif est de mettre K.O. tous les Pokemon adverses.

---

## Déroulement d'une partie

### 1. Sélection de la carte

Au lancement d'une partie, un écran de sélection de carte vous est proposé avec une **prévisualisation isométrique en direct** de chaque carte survolée. Choisissez parmi 8 cartes thématiques, chacune avec son terrain caractéristique. Voir la page [Cartes](Cartes) pour le détail.

### 2. Sélection d'équipe

Après avoir choisi la carte, composez votre équipe depuis un roster de 20 Pokemon :

- Cliquez sur les portraits pour ajouter un Pokemon à votre équipe (jusqu'à 6 par équipe en 2 joueurs)
- Utilisez le bouton **Auto** pour randomiser votre équipe ou **Vider** pour repartir de zéro
- Basculez entre contrôle **Humain** et **IA** pour chaque équipe
- Sélectionnez le nombre d'équipes (2 à 12) avec le bouton de comptage
- Choisissez le système de tour : **Charge Time** (recommandé) ou **Tours fixes**
- Choisissez **Placement auto** ou **Placement manuel**
- Cliquez sur **Lancer le combat** quand toutes les équipes sont prêtes

### 3. Phase de placement

En placement manuel, vous placez vos Pokemon sur les zones de spawn un par un en ordre alterné (Joueur 1, Joueur 2, Joueur 2, Joueur 1...). Choisissez une direction pour chaque Pokemon après l'avoir placé.

### 4. Combat

Les tours sont individuels — chaque Pokemon agit à son tour selon sa stat Vitesse (les plus rapides agissent plus souvent). A votre tour, vous pouvez :

1. **Bouger** — Se déplacer vers une case dans votre portée de mouvement
2. **Attaquer** — Utiliser l'une de vos 4 capacités sur une cible valide
3. **Attendre** — Terminer votre tour sans attaquer
4. **Fin de tour** — Choisir une direction et passer

Vous pouvez bouger puis attaquer, ou attaquer puis bouger. Une fois les deux faites (ou si vous choisissez de passer l'une), votre tour se termine.

**Annuler son déplacement** : après vous être déplacé, vous pouvez annuler votre déplacement tant que vous n'avez pas encore attaqué. Le bouton "Annuler déplacement" remplace "Déplacement" dans le menu d'action.

### 5. Victoire

La dernière équipe debout gagne. Les Pokemon K.O. restent sur la grille comme obstacles (traversables mais on ne peut pas s'y arrêter).

---

## Mécaniques principales

### Système Déplacement + Action (style FFTA)

Chaque tour donne exactement un déplacement et une action. Vous choisissez l'ordre. C'est le même système que Final Fantasy Tactics Advance.

### Système de tour — Charge Time

Par défaut, le jeu utilise le **Charge Time** : chaque Pokemon accumule des points CT en continu. Le premier à atteindre 1000 CT agit. Après son action, sa jauge redescend selon ce qu'il a fait.

- Les Pokemon rapides agissent plus souvent que les lents
- Les attaques puissantes vident davantage la jauge (vous attendrez plus longtemps avant de rejouer)
- Augmenter sa Vitesse (Hâte) est une vraie stratégie en CT

Voir la page [Mécaniques](Mécaniques) pour les détails du système CT.

### Portée de mouvement

La portée de mouvement est dérivée de la stat Vitesse de base du Pokemon :

| Mouvement | Vitesse de base | Exemples |
|-----------|----------------|----------|
| 2 cases | 20 ou moins | Geodude (Racaillou), Jigglypuff (Rondoudou) |
| 3 cases | 21--45 | Machop (Machoc), Bulbasaur (Bulbizarre) |
| 4 cases | 46--85 | Eevee (Évoli), Growlithe (Caninos), Gastly (Fantominus) |
| 5 cases | 86--170 | Pikachu, Kangaskhan (Kangourex), Meowth (Miaouss) |

Les buffs de Vitesse (Hâte) peuvent porter le mouvement jusqu'à 6 ou 7 cases.

### Feu ami

Toutes les attaques de zone touchent **tout le monde** dans la zone, y compris votre propre équipe. Positionnez-vous avec soin !

### Efficacité des types

Le tableau des 18 types des jeux Pokemon s'applique. Le STAB (Same-Type Attack Bonus) donne un multiplicateur ×1.5 quand un Pokemon utilise une capacité du même type que lui.

### Orientation et positionnement

Chaque Pokemon a une **orientation** (la direction dans laquelle il regarde). L'orientation influence les dégâts reçus :

| Zone | Modificateur |
|------|-------------|
| Dos | +15% de dégâts reçus |
| Flanc | Dégâts normaux |
| Face | -15% de dégâts reçus |

Tourner le dos à un ennemi est dangereux. En fin de tour, vous choisissez toujours la direction dans laquelle votre Pokemon regarde.

### Hauteur et relief

La grille est en 3D : les cases peuvent être à des hauteurs différentes. La hauteur influe sur le combat :

- **Avantage en hauteur** : +10% de dégâts par niveau de hauteur supérieure (plafonné à +50%)
- **Désavantage en hauteur** : -10% par niveau (plancher à -30%)
- **Dégâts de chute** : être projeté de haut en bas cause des dégâts (33% HP / 66% HP / K.O. selon la hauteur)
- **Ligne de vue** : les obstacles et les murs bloquent les attaques à distance

Voir [Mécaniques](Mécaniques) pour les règles complètes.

### Terrains

Les cases peuvent avoir différents types de terrain avec des effets spécifiques :

| Terrain | Effet |
|---------|-------|
| Herbe haute | +1 bonus d'esquive pour le défenseur |
| Glace | Glissade après un knockback |
| Eau | -1 case de mouvement |
| Eau profonde | Intraversable, K.O. létal si atterrissage (sauf types Eau/Vol) |
| Magma | Brûlure au passage, dégâts par tour si on s'y arrête |
| Lave | Intraversable, K.O. létal si atterrissage (sauf types Feu/Vol) |
| Marécage | -2 cases de mouvement, Poison en fin de tour |
| Neige | -1 case de mouvement |
| Sable | -1 case de mouvement |

Les types immunisés ne subissent pas les effets de leur terrain naturel (ex : type Feu immunisé au Magma/Lave, type Glace ne glisse pas sur Glace).

### Statuts

| Statut | Effet |
|--------|-------|
| Brûlé | Dégâts 1/16 HP max/tour, Attaque physique divisée par 2 |
| Empoisonné | Dégâts 1/8 HP max/tour |
| Gravement empoisonné | Dégâts croissants (1/16 à 15/16 HP max/tour) |
| Paralysé | 12.5% de chance de perdre son tour, Vitesse réduite |
| Gelé | Ne peut pas agir, 25% de chance de dégel par tour (max 3 tours) |
| Endormi | Ne peut pas agir pendant 2-3 tours |
| Confus | 50% de chance de rater son action ou de frapper un allié |
| Ensemencé | Drain de 1/8 HP max/tour vers le lanceur (Vampigraine) |
| Piégé | Immobilisé, dégâts 1/8 HP max/tour (Ligotage) |

### Niveaux de statut (stages)

Les capacités comme Danse-Lames ou Rugissement modifient les stats par paliers de -6 à +6, comme dans les jeux Pokemon. Les stats modifiées s'affichent avec des badges colorés dans le panneau d'info.

### Capacités défensives

Abri, Détection, Riposte, Voile Miroir, Fulmifer et Ténacité vous permettent de réagir aux attaques entrantes.

**Note** : Abri et Détection sont **directionnels** — ils protègent de face et de côté, mais pas de dos.

### K.O. et knockback

Les Pokemon K.O. laissent leur corps sur la case — vous pouvez les traverser mais pas vous y arrêter. Certaines capacités (comme Draco-Queue) repoussent les cibles, ce qui peut les envoyer dans des zones dangereuses ou leur infliger des dégâts de chute.

---

## Contrôles

| Entrée | Action |
|--------|--------|
| **Clic gauche** (case) | Sélectionner un Pokemon / Se déplacer / Confirmer une cible |
| **Clic droit** | Annuler / Retour |
| **Molette souris** | Zoom avant/arrière (3 niveaux) |
| **+/-** | Zoom avant/arrière |
| **Espace** | Fin de tour (choisir une direction et passer) |
| **C** | Recentrer la caméra sur le Pokemon actif |
| **Flèches directionnelles** | Déplacer la caméra |
| **Alt + clic** | Sélectionner une case en dessous (utile sur terrain en hauteur) |

### Déroulement d'une attaque

1. Cliquez sur **Attaquer** dans le menu d'action
2. Choisissez une capacité dans le sous-menu (affiche PP, coût CT, catégorie, puissance et pattern de ciblage au survol)
3. Visez l'attaque — la prévisualisation AoE met en évidence les cases touchées
4. Cliquez pour verrouiller la cible — une prévisualisation des dégâts apparaît sur les Pokemon affectés
5. Cliquez à nouveau pour confirmer, ou clic droit pour annuler

---

## Interface

| Element | Position | Description |
|---------|----------|-------------|
| **Timeline CT** | Côté gauche | Séquence prédictive des 24 prochains tours avec portraits et icônes de statut |
| **Panneau d'info** | Bas gauche | Stats, PV, statut et paliers de stat du Pokemon sélectionné |
| **Menu d'action** | Bas centre | Boutons Bouger / Attaquer / Attendre / Fin de tour |
| **Sous-menu attaque** | Bas centre | 4 capacités avec PP, coût CT, icône de catégorie et info-bulle au survol |
| **Journal de combat** | Haut droite | Journal scrollable de toutes les actions, dégâts et changements de statut |
| **Prévisualisation dégâts** | Sur la grille | Fourchette de dégâts estimée (min--max) sur les Pokemon ciblés avant confirmation |
| **Curseur** | Sur la grille | Variantes visuelles selon l'action en cours (déplacement, attaque, sélection) |

---

## Conseils

- **Vérifiez la portée de mouvement des ennemis** en survolant un adversaire — une superposition orange montre où il peut aller au prochain tour.
- **Utilisez les AoE avec prudence** — Séisme touche tout autour de vous, y compris vos alliés.
- **Les statuts sont puissants** — Poudre Dodo peut neutraliser une menace clé pendant plusieurs tours.
- **Le positionnement est crucial** — Bloquer les goulots d'étranglement avec des Pokemon robustes force les ennemis à faire le tour.
- **Buffez avant d'attaquer** — Danse-Lames double votre Attaque physique.
- **Profitez de la hauteur** — Attaquer d'en haut donne un bonus de dégâts significatif.
- **Attention au dos** — Un Pokemon regardant ailleurs reçoit 15% de dégâts supplémentaires.
- **Pensez au CT** — Les attaques puissantes vous font attendre plus longtemps avant votre prochain tour.
