🇫🇷 **Français** | 🇬🇧 [English](Roadmap)

# Feuille de route

Ce qui est jouable, ce qui est en cours et ce qui arrive pour Pokemon Tactics.

---

## Ce qui est jouable maintenant

Le système de combat complet est fonctionnel :

- **81 Pokemon jouables** — toutes les évolutions finales Gen 1 + légendaires (Métamorph non encore implémenté)
- **Constructeur d'équipe** : choisissez 6 Pokemon, assignez talent, nature, objet tenu, 4 capacités, Points de Stat (PS). Import/export au format Showdown
- **8 cartes thématiques** avec terrains variés (herbe haute, lave, glace, eau profonde, marécage...)
- **Ecran de sélection de carte** avec prévisualisation isométrique en direct
- **Système Charge Time** : tours dynamiques où les Pokemon rapides agissent plus souvent
- **Timeline CT** prédictive (24 prochains tours, style FFX)
- **Hauteur et relief** : dénivelés, bonus/malus d'attaque, dégâts de chute
- **Ligne de vue 3D** : obstacles et murs bloquent les attaques à distance
- **Terrains** : 9 types avec effets distinctifs (glissade sur glace, K.O. par lave...)
- **Orientation** : +15% de dégâts dans le dos, -15% de face
- **Undo de déplacement** avant d'attaquer
- **147 capacités** couvrant 9 patterns de ciblage (cible unique, cône, ligne, croix, zone, slash, dash, blast, soi)
- **Tableau des types** complet (18 types) avec STAB, immunités et doubles faiblesses
- **Statuts** : brûlure, poison, poison grave, paralysie, gel, sommeil, confusion, vampigraine, piège
- **Paliers de stat** (-6 à +6)
- **Moves défensifs** : Abri, Riposte, Voile Miroir, Ténacité et plus
- **Feu ami** sur toutes les attaques de zone
- **52 talents** (Intimidation, Lévitation, Multiécaille, Soin Naturel, Pression, Cran, Calque, Œil Composé...)
- **25 natures** avec modificateurs ±10% sur les stats
- **22 objets tenus** (Ceinture Choix, Restes, Orbe Vie, Ceinture Focale, Casque Gonflé, Baie Salace...)
- **Points de Stat** (1 PS = 8 EV, 66 au total / 32 max par stat)
- **Système Météo** : Soleil, Pluie, Sable, Neige avec modificateurs BP/précision/défense
- **Genres Pokemon** (♂/♀/asexué) avec talents dépendants du genre (Joli Sourire)
- **IA** avec 3 niveaux de difficulté, évitant les terrains dangereux et pathfinding intelligent
- **Multijoueur local hot-seat** pour 2 à 12 joueurs (humain ou IA par équipe)
- **Prévisualisation des dégâts** avant confirmation
- **Animations de combat** (contact, distance, charge)
- **Journal de combat**
- **Zoom et panoramique** de la caméra

---

## Phase 4 — En cours

L'objectif actuel est de compléter la Phase 4 (gameplay Pokemon complet) :

- Mécaniques avancées : Champs (Herbeux / Électrique / Psy / Brumeux), Mur Lumière / Rempart, Distorsion, capacités à 2 tours (Tunnel, Vol), Substitut, capacités de contrôle (Blocage, Encore, Esbroufe)
- Davantage de capacités, talents et objets pour couvrir l'ensemble des learnsets Gen 1

---

## Ce qui arrive ensuite

### Phase 5 — Renderer Babylon.js (reporté après Phase 7)

Refonte visuelle complète remplaçant le renderer isométrique Phaser 4 par Babylon.js 2D-HD (sprites sur terrain 3D extrudé, style Tactics Ogre PSP / Triangle Strategy). Reporté après la livraison du multijoueur en ligne.

### Phase 7 — Multijoueur en ligne

- **Batailles en ligne** via WebSocket
- **Écran de victoire enrichi** avec récap (tours, KO, MVP)
- **Contrôles de vitesse** pour sauter ou accélérer les animations
- **Tutoriel interactif** pour les nouveaux joueurs
- **Support manette**

### Phase 8 — Équilibrage

- **IA avancée** pour des décisions tactiques plus fines
- **Mode simulation headless** pour les tests d'équilibrage automatisés
- **Passes d'équilibrage** basées sur les données et les retours joueurs

### Phase X — Fonctionnalités sociales

- **Partage de replays** via URL avec visionneuse intégrée
- **Défi quotidien** (même graine de battle pour tout le monde)
- **Capture d'écran de fin de partie**

### Qualité de vie

- **Sprites mis à l'échelle** selon la taille du Pokemon
- **Effets sonores et musique**
- **Effets visuels** (particules, ombres, lumières)
- **Rotation de caméra** (4 angles)
- **Sauvegarde automatique**
- **Tooltips** tableau des types au survol

---

## Idées à long terme

- **Méga-Évolutions** (Phase 9 — en attente des sprites PMDCollab)
- **Générations 2–9** (874 Pokemon restants, planifié après polissage complet Gen 1)
- **Mode histoire / Aventure**
- **Conditions de victoire alternatives** (capture de drapeau, roi de la colline, etc.)
- **Phase de draft et de ban** pour le jeu compétitif
- **Modèles 3D Pokemon** (post-renderer Babylon)
