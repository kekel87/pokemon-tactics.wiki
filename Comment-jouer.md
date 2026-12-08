🇫🇷 **Français** | 🇬🇧 [English](How-to-Play)

# Comment jouer

## Vue d'ensemble

Pokemon Tactics est un jeu de combat tactique au tour par tour sur une grille isométrique. Chaque Pokemon dispose d'une action **Déplacement + Attaque** par tour : un déplacement et une attaque (dans n'importe quel ordre). L'objectif est de mettre K.O. tous les Pokemon adverses.

---

## Déroulement d'une partie

### 1. Sélection de la carte

Au lancement d'une partie, un écran de sélection de carte vous est proposé avec une **prévisualisation isométrique en direct** de chaque carte survolée. Choisissez parmi 9 cartes thématiques, chacune avec son terrain caractéristique. Voir la page [Cartes](Cartes) pour le détail.

### 2. Constructeur d'équipe (optionnel, avant de lancer une partie)

Depuis le menu principal, ouvrez le **Constructeur d'équipe** pour créer et sauvegarder vos équipes :

- Choisissez 6 Pokemon parmi les 249 disponibles (roster complet Gen 1, et Gen 2 sauf Zarbi et Queulorior : pré-évolutions, évolutions finales, légendaires et Métamorph)
- Pour chaque slot : choisissez un **talent**, un **objet tenu**, une **nature**, **4 capacités** et répartissez vos **Points de Stat** (PS)
- Utilisez les **sets OP** prédéfinis (1 à 3 par Pokemon) ou configurez tout manuellement
- Importez/exportez vos équipes au format **Pokemon Showdown**
- Les équipes sont sauvegardées automatiquement dans le navigateur (localStorage)

### 3. Sélection d'équipe

Après avoir choisi la carte, sélectionnez votre équipe sauvegardée ou générez-en une aléatoire :

- Choisissez une équipe sauvegardée dans la liste, ou utilisez l'option **Aléatoire** pour démarrer rapidement
- En phase de placement, choisissez quels Pokemon de votre équipe de 6 déployer (selon le format)
- Basculez entre contrôle **Humain** et **IA** pour chaque équipe
- Sélectionnez le nombre d'équipes (2 à 12) avec le sélecteur de format
- Choisissez le système de tour : **Charge Time** (recommandé) ou **Tours fixes**
- Choisissez **Placement auto** ou **Placement manuel**
- Cliquez sur **Lancer le combat** quand toutes les équipes sont prêtes

### 4. Phase de placement

En placement manuel, vous placez vos Pokemon sur les zones de spawn un par un en ordre alterné (Joueur 1, Joueur 2, Joueur 2, Joueur 1...). Choisissez une direction pour chaque Pokemon après l'avoir placé.

### 5. Combat

Les tours sont individuels — chaque Pokemon agit à son tour selon sa stat Vitesse (les plus rapides agissent plus souvent). A votre tour, vous pouvez :

1. **Bouger** — Se déplacer vers une case dans votre portée de mouvement
2. **Attaquer** — Utiliser l'une de vos 4 capacités sur une cible valide
3. **Attendre** — Terminer votre tour sans attaquer
4. **Fin de tour** — Choisir une direction et passer

Vous pouvez bouger puis attaquer, ou attaquer puis bouger. Une fois les deux faites (ou si vous choisissez de passer l'une), votre tour se termine.

**Annuler son déplacement** : après vous être déplacé, vous pouvez annuler votre déplacement tant que vous n'avez pas encore attaqué. Le bouton "Annuler déplacement" remplace "Déplacement" dans le menu d'action.

### 6. Victoire

La dernière équipe debout gagne. Les Pokemon K.O. restent sur la grille comme obstacles (traversables mais on ne peut pas s'y arrêter).

**Le match nul est possible** : si toutes les équipes restantes sont anéanties dans la même résolution (typiquement un K.O. mutuel via une capacité self-K.O. comme Explosion), le combat se termine par un match nul plutôt qu'une victoire. Voir [Mécaniques — Match nul](Mécaniques#match-nul-v202682).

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
| 2 cases | 20 ou moins | Ramoloss (Slowpoke), Racaillou (Geodude), Rondoudou (Jigglypuff) |
| 3 cases | 21--45 | Ronflex (Snorlax), Machoc (Machop), Bulbizarre (Bulbasaur) |
| 4 cases | 46--85 | Évoli (Eevee), Caninos (Growlithe), Fantominus (Gastly) |
| 5 cases | 86--170 | Pikachu, Dracaufeu (Charizard), Électrode (Electrode) |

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
| Eau | Mouvement ×¾ (arrondi inférieur, min. 1 case) |
| Eau profonde | Intraversable, K.O. létal si atterrissage (sauf types Eau/Vol) |
| Magma | Brûlure au passage, dégâts par tour si on s'y arrête |
| Lave | Intraversable, K.O. létal si atterrissage (sauf types Feu/Vol) |
| Marécage | Mouvement ×½ (arrondi inférieur, min. 1 case), Poison en fin de tour |
| Neige | Mouvement ×¾ (arrondi inférieur, min. 1 case) |
| Sable | Mouvement ×¾ (arrondi inférieur, min. 1 case) |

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
| Piégé | Immobilisé, dégâts 1/8 HP max/tour (Étreinte) |

### Niveaux de statut (stages)

Les capacités comme Danse-Lames ou Rugissement modifient les stats par paliers de -6 à +6, comme dans les jeux Pokemon. Les stats modifiées s'affichent avec des badges colorés dans le panneau d'info.

### Points de Stat (PS)

Dans le Constructeur d'équipe, vous répartissez des **Points de Stat** entre les six statistiques de votre Pokemon :

- **1 PS = 8 EV** dans la formule Pokemon traditionnelle
- Maximum **66 PS au total** par Pokemon, plafonné aux **510 EV** canoniques au total (8 × 66 = 528 brut, ramené à 510)
- Maximum **32 PS par stat** (= 256 EV, plafonné à 252)
- Les IV sont fixés à 31 pour tous les Pokemon

Quatre presets sont disponibles pour une configuration rapide : Attaquant Phys, Attaquant Spé, Tank Phys, Tank Spé.

### Objets tenus

Chaque Pokemon peut porter un objet tenu. 106 objets sont disponibles. Les objets comme le **Bandeau Choix** (×1.5 Attaque, verrouille la capacité), les **Restes** (+1/16 PV par tour), la **Ceinture Force** (survit à un K.O. direct si PV max) et l'**Orbe Vie** (×1.3 dégâts, coûte des PV) changent le comportement des Pokemon en combat. Certains objets sont spécifiques (Poireau pour Canarticho, Masse Os pour Ossatueur).

### Talents

Chaque Pokemon possède un **talent** passif qui s'active automatiquement :

- **Intimidation** : baisse l'Attaque des ennemis adjacents au début du combat
- **Lévitation** : immunisé aux capacités Sol et aux terrains
- **Cran** : ×1.5 dégâts physiques en cas de statut majeur
- **Multiécaille** (Dracolosse) : dégâts divisés par 2 à PV max
- **Médic Nature** (Staross) : soigne le statut majeur en fin de tour
- **Pression** (Légendaires, Mewtwo) : toute action ciblant ce Pokemon coûte +50 CT à l'adversaire

Voir la page [Mécaniques](Mécaniques) pour la liste complète.

### Natures

Chaque Pokemon a une **nature** qui ajuste deux stats de ±10% (les PV ne sont jamais affectés). Par exemple, Brave booste l'Attaque et baisse la Vitesse. Les natures se configurent dans le Constructeur d'équipe.

### Capacités défensives

Abri, Détection, Riposte, Voile Miroir, Fulmifer et Ténacité vous permettent de réagir aux attaques entrantes.

**Note** : Abri et Détection sont **directionnels** — ils protègent de face et de côté, mais pas de dos.

### K.O. et knockback

Les Pokemon K.O. laissent leur corps sur la case — vous pouvez les traverser mais pas vous y arrêter. Certaines capacités (comme Draco-Queue) repoussent les cibles, ce qui peut les envoyer dans des zones dangereuses ou leur infliger des dégâts de chute.

---

## Rendu isométrique 3D

Depuis la v2026.6.3, le combat tourne sur un moteur 3D Babylon.js :

- **Fenêtre plein écran** — le jeu remplit toute la fenêtre du navigateur et s'adapte à toutes les résolutions (bureau et mobile).
- **Terrain isométrique 3D** — les cases sont extrudées en trois dimensions. Faire pivoter la caméra révèle les unités et cases masquées par le relief.
- **Silhouettes X-ray** — vos Pokemon restent visibles sous forme de contour coloré même derrière un mur ou un terrain en hauteur. Vous savez toujours où se trouve votre équipe.
- **Rotation de caméra** — appuyez sur **← / →** pour faire pivoter la vue par paliers de 90°. Utilisez les quatre angles pour planifier vos actions en tenant compte du relief.

---

## Contrôles

Pokemon Tactics se joue intégralement au tactile, au clavier ou à la manette, avec réassignation complète des touches et boutons. Référence complète (défauts pour chaque appareil, menu de combat, écran de réassignation) : voir la page **[Contrôles](Contrôles)**.

Prise en main rapide à la souris et au clavier :

| Entrée | Action |
|--------|--------|
| **Clic gauche** (case) | Sélectionner un Pokemon / Se déplacer / Confirmer une cible |
| **Clic droit** ou **Échap** | Annuler / Retour |
| **Q / E** | Faire pivoter la caméra de 90° (pour voir autour du relief) |
| **Molette souris** ou **R / F** | Zoom avant/arrière |
| **Clic + glisser** | Déplacer la caméra |
| **Espace / Entrée** | Fin de tour (choisir une direction et passer) |

### Déroulement d'une attaque

1. Cliquez sur **Attaquer** dans le menu d'action
2. Choisissez une capacité dans le sous-menu (affiche PP, coût CT, catégorie, puissance et pattern de ciblage au survol)
3. Visez l'attaque — la prévisualisation AoE met en évidence les cases touchées
4. Cliquez pour verrouiller la cible — un [panneau de preview de combat](#preview-de-combat) s'ouvre pour le Pokemon ciblé
5. Cliquez à nouveau pour confirmer, ou clic droit pour annuler

---

## Interface

| Element | Position | Description |
|---------|----------|-------------|
| **Timeline CT** | Côté gauche | Séquence prédictive des 48 prochains tours avec portraits et icônes de statut |
| **Panneau d'info** | Bas gauche | Stats, PV, statut et paliers de stat du Pokemon sélectionné |
| **Menu d'action** | Bas centre | Boutons Bouger / Attaquer / Attendre / Fin de tour |
| **Sous-menu attaque** | Bas centre | 4 capacités avec PP, coût CT, icône de catégorie et info-bulle au survol |
| **Journal de combat** | Haut droite | Journal scrollable de toutes les actions, dégâts et changements de statut |
| **Panneau de preview de combat** | Sur la grille, près de la cible | Récapitulatif complet de l'attaque verrouillée avant confirmation — voir ci-dessous |
| **Curseur** | Sur la grille | Variantes visuelles selon l'action en cours (déplacement, attaque, sélection) |

---

## Preview de combat

Verrouiller une cible sur une capacité offensive ouvre un panneau avec tout ce qu'il faut pour décider d'engager l'attaque :

- La **fourchette de dégâts** (min--max), en PV et en pourcentage des PV max de la cible
- Un **verdict K.O.** explicite : « met K.O. », « peut mettre K.O. » ou « laisse environ X % de PV » — affiché comme un segment fantôme sur la barre de vie de la cible, à côté de son portrait
- La **précision effective**, le **taux de critique** et la probabilité de déclenchement d'un **effet secondaire** (statut, baisse de stat, recul...)
- Des **puces de modificateurs** pour l'efficacité de type, l'attaque de dos, l'avantage/désavantage de hauteur et le bonus de terrain dès qu'ils s'appliquent
- Une **alerte de tir allié** si un allié (ou le lanceur lui-même) est pris dans la zone
- Des **chevrons** (ou `Tab` / `Shift+Tab`) pour faire défiler le panneau entre toutes les cibles touchées par une capacité de zone

Contre un ennemi dont les stats sont cachées, les dégâts s'affichent **en pourcentage seul**, conformément à la règle d'information cachée (voir la page [Mécaniques](Mécaniques), section « Information ennemie cachée »). Vous pouvez désactiver tout le panneau dans **Paramètres → Prévisualisation dégâts**.

Règles et formules complètes : [Mécaniques — Preview de combat](Mécaniques#preview-de-combat-v202681).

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
