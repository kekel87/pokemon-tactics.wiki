🇫🇷 **Français** | 🇬🇧 [English](Changelog)

# Changelog

Historique des versions orienté joueur. Pour les détails techniques, voir les releases GitHub.

---

## v2026.4.3 — 25 avril 2026 — Terrain & Elevation

### Nouvelles cartes

- **8 cartes thématiques** jouables : Arene Simple, Foret Dense, Grotte Exigue, Volcan Actif, Tourbiere, Dunes et Ruines, Archipel des Pontons, Toundra
- Chaque carte supporte tous les formats (1v1, 2v2, 3v3, jusqu'à 12 équipes) avec des zones de spawn dédiées par format
- **Toundra** : plaine enneigée avec couloir de glace central et décorations (rochers)

### Selection de carte

- **Écran de sélection de carte** avec prévisualisation isométrique en direct — survolez une carte pour la voir rendue en temps réel avant de la choisir
- Chaque carte affiche sa description, sa taille et ses tags (terrain, difficulté)

### Mecaniques de terrain et de hauteur

- **Système de terrains** complet : 9 types de terrain avec effets gameplay (herbe haute, glace, eau, eau profonde, magma, lave, sable, neige, marécage)
- **Hauteur et relief** : cases à plusieurs niveaux avec bonus/malus de dégâts selon l'avantage en hauteur
- **Dégâts de chute** : être projeté en bas cause 33% / 66% / K.O. selon la hauteur
- **Ligne de vue 3D** : les obstacles et murs bloquent les attaques à distance
- **Décorations** : arbres, rochers rendus en hauteur, les obstacles devant votre Pokemon s'estompent automatiquement pour garder la visibilité

### Interface et rendu

- **Occlusion dynamique** : les sprites masqués par un obstacle en hauteur deviennent semi-transparents automatiquement
- **Curseur avec variantes visuelles** selon le type d'action (déplacement, attaque, sélection)
- **Alt + clic** pour sélectionner une case sous un élément en hauteur

### Systeme de tour Charge Time (CT)

- **Système CT** : chaque Pokemon accumule des points CT selon sa Vitesse ; le premier à 1000 agit
- **Timeline CT prédictive** : 24 slots scrollables montrant l'ordre des prochains tours (style FFX)
- Quand vous visez une attaque, la timeline recalcule votre prochain tour selon le coût de la capacité
- Les attaques puissantes vident davantage la jauge — vrai coût stratégique des gros coups

### Positionnement et orientation

- **Modificateurs d'orientation** : +15% de dégâts dans le dos, -15% de face
- **Undo de déplacement** : annulez votre déplacement avant d'attaquer (style Fire Emblem)

### Statuts Pokemon Champions

- Paralysie : 12.5% de chance de perdre son tour (au lieu de 25%)
- Gel : 25% de chance de dégel par tour, maximum 3 tours
- Sommeil : 2-3 tours (3 tours légèrement plus probable)

### Intelligence artificielle

- **Évitement des terrains dangereux** : l'IA évite maintenant le magma, la lave et le marécage si le Pokemon n'y est pas immunisé
- **Pathfinding BFS** : l'IA utilise un vrai pathfinding pour évaluer les déplacements (fini les mouvements vers des ennemis derrière des murs infranchissables)
- **CT-aware** : l'IA tient compte du coût CT lors du choix d'une attaque
- **Immunités de traversée** : les types Vol et Spectre traversent correctement les obstacles

### Corrections

- Les tuiles d'eau apparaissaient transparentes — corrigé

---

## v2026.4.2 — 7 avril 2026

### Nouveautés

- Barres de PV colorées par équipe (bleu vs rouge) au lieu du générique vert/jaune/rouge
- Meilleure visibilité de la prévisualisation des dégâts sur toutes les couleurs d'équipe
- Nouveaux raccourcis clavier : Espace pour fin de tour, C pour recentrer la caméra
- Correction de l'écran de victoire en mode IA vs IA

### Améliorations

- Bordure blanche sur les badges de statut pour une meilleure lisibilité

---

## v2026.4.1 — 6 avril 2026

### Premiere release publique

- **20 Pokemon** Gen 1 jouables, chacun avec 4 capacités tactiques (73 capacités au total)
- **Combat sur grille isométrique** avec 9 patterns de ciblage (cible unique, cône, ligne, croix, zone, slash, dash, blast, soi)
- **Tableau des types complet** (18 types) avec STAB, immunités et dégâts super efficaces
- **Statuts** : brûlure, poison, poison grave, paralysie, gel, sommeil, confusion, vampigraine, piège
- **Paliers de stat** (-6 à +6) avec Danse-Lames, Calme Mental, Rugissement et plus
- **Moves défensifs** : Abri, Détection, Riposte, Voile Miroir, Ténacité, Garde Large, Prévention, Fulmifer
- **Adversaires IA** avec 3 niveaux de difficulté (facile, normal, difficile)
- **Multijoueur local hot-seat** pour 2 à 12 joueurs (humain ou IA par équipe)
- **Sélection d'équipe** avec randomisation, choix manuel et bascule IA
- **Placement manuel ou automatique** sur le champ de bataille
- **Système Move+Act** (style FFTA) : un déplacement + une action par tour
- **Initiative individuelle** basée sur la stat Vitesse
- **Feu ami** sur toutes les attaques de zone
- Prévisualisation des dégâts min--max avant confirmation
- Animations de combat par catégorie (contact, distance, charge)
- Journal de combat avec messages colorés
- Zoom (3 niveaux) et panoramique de caméra
