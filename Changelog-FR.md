🇫🇷 **Français** | 🇬🇧 [English](Changelog)

# Changelog

Historique des versions orienté joueur. Pour les détails techniques, voir les releases GitHub.

---

## v2026.12.1 — 9 décembre 2026

### Nouveautés

- La 2e génération (Johto) arrive en mode Combat : 98 nouveaux Pokémon dans le sélecteur (onglet Gen 2), chacun avec ses attaques et son talent. Les évolutions entre générations fonctionnent (Nostenfer, Mentali, Noctali, Pichu et d'autres).
- La 3e génération (Hoenn) arrive en mode Combat : 135 nouveaux Pokémon dans un nouvel onglet Gen 3, dont les starters, les légendaires et les liens avec les générations précédentes (Azurill en Marill, Okéoké en Qulbutoké).
- 46 nouvelles attaques et 37 nouveaux talents sur les deux générations, comme Éruption, Fracass’Tête, Feu Sacré, Pickpocket, Miroir Magik, Heavy Metal et Protéen.
- 12 nouveaux objets tenus, dont de nouvelles baies (Baie Figuy, Baie Wiki, Baie Mago, Baie Gowav, Baie Papaya), Dent Océan, Écaille Océan, Encens Mer et Rosée Âme.

### Améliorations

- Le téléchargement initial est plus léger : le paquet de sprites pèse 40,7 Mo au lieu de 60,4 Mo, malgré 233 Pokémon de plus.

---

## v2026.11.2 — 8 novembre 2026

### Nouveautés

- Les codes de replay restent valables après une mise à jour du jeu : un replay sauvegardé ou partagé se relit toujours dans les versions suivantes.

### Corrections

- Zone Magique neutralise aussi Lumargile et Champ'Duit, ainsi que le Ballon, et le vol y est jugé case par case.
- Un replay qui ne peut pas être lu ramène maintenant au menu avec un message clair.

---

## v2026.11.1 — 4 novembre 2026

### Nouveautés

- **Partagez le replay de vos combats.** À la fin d'un combat, copiez son code de replay ou téléchargez-le en fichier et envoyez-le à vos amis. Ils collent le code (ou chargent le fichier) depuis le menu principal pour revoir le combat, avec une barre de lecture : retour au début, action précédente et suivante, lecture et pause, et une vitesse de ×0,5 à ×4. Cela marche pour les combats locaux comme en ligne, et les parties terminées par l'abandon d'un joueur se rejouent aussi.

### Corrections

- Garde Large est maintenant bloquée par les murs : un allié derrière un mur n'est plus couvert. Elle ne protège aussi que des attaques venues du bon côté, comme Abri, au lieu d'arrêter toutes les attaques de zone.
- Roche Chaude prolonge maintenant le Soleil lancé par Sécheresse, et ne prolonge plus aucune météo quand son porteur se trouve dans une Zone Magique.

---

## v2026.10.4 — 13 octobre 2026

### Nouveautés

- Les combats ont maintenant du son : coups, attaques, cris et sons d'interface, plus une musique de combat et une musique de menu, avec un curseur de volume séparé pour chaque type de son.
- Les attaques ont de nouveaux effets visuels, dessinés par famille de capacité, et le coup tombe exactement à l'impact. Un nouveau réglage de vitesse des combats permet de les accélérer.

### Améliorations

- Vous pouvez choisir le thème musical des menus.
- Le chargement est allégé.

### Corrections

- Un Pokemon transformé garde son nouvel aspect à la reprise d'un combat.
- Le menu de combat est maintenant disponible dans un combat entre IA.
- En ligne, un joueur éliminé qui continue à regarder peut ouvrir le menu de combat à tout moment.

---

## v2026.10.3 — 6 octobre 2026

### Améliorations

- Les équipes aléatoires sont maintenant équitables : elles ne tirent que des Pokemon au dernier stade d'évolution avec un vrai build, et respectent toujours les règles d'équipe (pas d'objet en double, pas deux Pokemon de la même famille). Vaut pour le combat rapide et le bouton équipe aléatoire de Mes équipes.

### Corrections

- Sur téléphone et tablette avec une manette, une souris ou un clavier branché, la légende des contrôles affiche maintenant les indices de touches et la ligne caméra.
- Sur téléphone, l'anneau autour du talent en mode Inspecter ne déborde plus sur la barre de PV.

---

## v2026.10.2 — 5 octobre 2026

### Nouveautés

- **Infobulles pour les talents, objets tenus et effets.** Survol, toucher ou L3, en combat et dans le constructeur d'équipe.
- **Modifier son équipe depuis la sélection d'équipe.** Plus besoin de quitter le salon, même en ligne.

### Améliorations

- L'Évoluroc fonctionne sur tout Pokemon pouvant encore évoluer.
- L'infobulle d'une capacité indique ce qui modifie sa puissance.

### Corrections

- Intimidation est maintenant bloquée par les talents et objets qui doivent l'arrêter (Corps Sain, Talisman Sain...).

---

## v2026.10.1 — 4 octobre 2026

### Nouveautés

- **Le jeu est désormais disponible en espagnol.** Menus, journal de combat, infobulles, constructeur d'équipe et cartes sont traduits, et les Pokemon, capacités, talents et objets utilisent leurs noms espagnols officiels. Si votre navigateur est réglé en espagnol, le jeu s'ouvre en espagnol.

### Améliorations

- On peut de nouveau changer de langue en plein combat, depuis le menu Réglages du combat. Tout l'écran change d'un coup, journal de combat compris.
- L'eau, le sable, la neige et le marais vous ralentissent moins. Chacun réduit la distance parcourue ce tour-là d'une fraction fixe, au lieu de retirer des cases une par une. Le marais ne laisse plus un Pokemon bloqué sur place.
- Données des capacités mises à jour d'après les derniers Pokémon Champions ; plusieurs Pokemon gagnent de nouvelles capacités.

### Corrections

- Les portées de déplacement et d'attaque sont de nouveau visibles sur les cases d'eau, de marais, d'eau profonde et de lave.

---

## v2026.9.3 — 19 septembre 2026

### Corrections

- **Le jeu en ligne fonctionne à nouveau depuis les données mobiles et le wifi public.** Certains réseaux empêchaient les joueurs de se connecter entre eux — le jeu contourne désormais le problème tout seul.

### Améliorations

- Un camp « Aléatoire » n'affiche plus son équipe dans le salon : elle est tirée au lancement du combat.
- Sur l'écran « Jouer en ligne », on peut taper ou coller un code de salon directement, sans cliquer la case d'abord.

---

## v2026.9.2 — 18 septembre 2026

### Nouveautés

- **Choisissez le niveau de l'IA, place par place.** Facile, Moyenne ou Difficile sur chaque emplacement contrôlé par l'ordinateur, en solo comme en ligne. Jusqu'ici, chaque combat tournait avec l'IA la plus faible, sans le dire.

### Améliorations

- L'IA joue plus intelligemment : elle arrête de répéter la même capacité en boucle, et achève un Pokemon affaibli au lieu de se booster elle-même.
- Le journal de combat garde tout le combat et reste où vous l'avez fait défiler.
- Au tour d'un adversaire en ligne, survoler son Pokemon montre où il peut encore se déplacer.

### Corrections

- Les boutons de combat ne rétrécissent plus au point d'être trop petits à toucher sur téléphone.

---

## v2026.9.1 — 16 septembre 2026 — Multijoueur en ligne & cartes aléatoires

### Nouveautés

- **Jeu en ligne.** Créez une partie, partagez le code à 5 caractères, et affrontez d'autres joueurs directement dans le navigateur — sans compte, sans rien installer. Duels ou mêlée générale, de 2 à 12 joueurs.
- **Carte aléatoire.** Réglez la carte sur Aléatoire et personne ne connaît le champ de bataille avant le lancement du combat — même pas vous.

### Améliorations

- La carte se choisit désormais dans une pop-up depuis l'écran d'équipe, pour pouvoir regarder le champ de bataille sans quitter votre équipe.
- L'écran de victoire raconte l'histoire : l'équipe gagnante avec les Pokemon K.O. grisés, le nombre de tours, et la durée du combat.
- La prévisualisation des dégâts a déménagé sur l'écran d'équipe, à côté du Placement auto — elle se règle désormais par combat, et les deux réglages sont mémorisés pour la prochaine partie.
- En mêlée générale, l'IA joue la table : elle s'acharne sur celui qui mène et lève le pied sur celui qui traîne, plutôt que de traiter tous les adversaires à égalité.
- Le bouton retour et le geste retour du téléphone reculent désormais d'un écran au lieu de quitter le jeu.

### Corrections

- Correction de menus et boîtes de dialogue qui pouvaient rester affichés après avoir été fermés.
- Correction de quelques noms de cartes affichés dans la mauvaise langue.

---

## v2026.8.2 — 29 août 2026 — Contrôles tactile, clavier & manette

### Nouveautés

- **Le jeu est désormais jouable de bout en bout au tactile, au clavier et à la manette.** Tapez une case pour agir, pincez pour zoomer, tapez la boussole pour tourner la caméra ; ou dirigez un curseur de case, parcourez tous les menus et confirmez/annulez au clavier ou à la manette — avec des invites à l'écran qui basculent pour suivre le dernier appareil utilisé. Annuler est désormais atteignable depuis toutes les phases annulables (cinq des six n'avaient aucune issue au tactile).
- **Nouvel écran Contrôles** — réassignez les touches clavier et les boutons manette sur deux emplacements par action, avec capture de touche en direct, échange automatique des conflits, réinitialisation par section et persistance. Les manettes non standards (Switch Pro sur Firefox) fonctionnent une fois mappées ici.
- **Nouveau menu de combat**, ouvert avec Start, Échap ou le bouton ☰ — Reprendre, Paramètres, Contrôles, Recommencer, Abandonner et Quitter, qui vous ramène au menu principal en gardant le combat reprenable. Disponible aussi pendant la phase de placement.
- **Écran de sélection d'équipe repensé** — les formats de combat sont désormais une rangée toujours visible plutôt qu'un menu déroulant, Humain/IA devient une bascule à deux états montrant les deux options, et chaque emplacement de joueur ouvre son propre sélecteur d'équipe. Le Constructeur d'équipe et tous ses sélecteurs sont désormais entièrement utilisables à la manette.
- **Les infobulles d'attaque affichent désormais les valeurs effectives.** La puissance et la précision sont barrées et recalculées pour la météo en cours, le terrain sous le lanceur, Chargeur, Coup d'Main et les morphes de capacité (Ball'Météo, Champlification), avec une mention distincte quand Brûlure divise vos dégâts physiques par deux.
- **Les combats peuvent désormais se terminer par un match nul** quand les deux camps tombent dans la même résolution — une Explosion ou une Destruction qui emporte le dernier adversaire ne donne plus la victoire à l'attaquant.

### Améliorations

- Le panoramique caméra est désormais disponible au clavier : pavé numérique 8/2/4/6 (remappable), avec Maj + flèches en secours pour les portables sans pavé numérique.
- Les contrôles sont découvrables sans manuel — une légende caméra se tient à côté de la boussole, et chaque bouton et liste déroulante de l'écran de combat (ordre de jeu, journal de combat) affiche désormais sa touche ou son bouton en dessous.
- L'espacement et les coins arrondis de l'interface de combat s'adaptent désormais à la police de l'interface, si bien que le menu d'action, l'ordre de jeu et les infobulles restent proportionnés sur grands écrans et en 4K.

### Corrections

- Correction du focus manette qui revenait sur « Retour » à chaque changement de format de combat sur l'écran de sélection d'équipe.
- Correction de deux libellés d'action français privés de leurs accents (« Déplacement », « Annuler déplacement »).

---

## v2026.8.1 — 19 août 2026 — Preview de combat, information ennemie cachée & support mobile

### Nouveautés

- **Panneau de preview de combat** : confirmer une attaque affiche désormais la fourchette de dégâts prédite en PV et en % de vie, un verdict K.O. (« met K.O. », « peut mettre K.O. », « laisse ~X % »), la précision effective, le taux de critique, la probabilité d'effet secondaire, un segment fantôme sur la barre de vie de la cible, une alerte de tir allié et des puces de modificateurs (efficacité de type, attaque de dos, hauteur, terrain) — avec des chevrons pour parcourir toutes les cibles prises dans la zone
- **Panneau d'information de case** : survoler une case nomme désormais son terrain et son altitude, son coût de déplacement, le statut ou les dégâts par tour qu'elle inflige, son bonus de type et ses immunités, plus tous les pièges au sol, champs de terrain et zones globales présents dessus
- **Panneau allié enrichi** : vos Pokemon affichent désormais leurs types, leurs stats effectives (avec les crans de stats), leur talent et leur nature
- **Information ennemie cachée** : les PV ennemis s'affichent désormais en pourcentage seul, et leur objet tenu et leur talent restent masqués derrière `???` jusqu'à ce qu'ils se trahissent en jeu (Restes qui soignent, Intimidation à l'entrée, Statik qui paralyse…). Le champ de bataille lui-même reste entièrement visible — ce qui manque, c'est la connaissance du set adverse, pas la vue sur lui
- **Tooltip d'attaque enrichi** : le recul, le drain et l'auto-K.O. sont désormais explicités, ainsi que le coût de Charge Time chiffré (avec la surcharge de Pression), le type nommé et la probabilité de chaque effet secondaire ; l'affichage des types est désormais cohérent et entièrement traduit dans toute l'interface
- **Anneaux d'aura au sol** : les 6 auras (Protection, Mur Lumière, Brume, Rune Protect, Requiem, Brouhaha) dessinent désormais un anneau coloré permanent autour de leur zone, qui suit son lanceur et s'empile quand plusieurs se recouvrent — plus besoin de survoler chaque lanceur pour savoir ce qui protège une case. Brouhaha gagne aussi sa propre pastille de barre de vie
- **Support mobile** : toute l'interface se réduit désormais sur téléphone en paysage (avec une invite à tourner l'écran en portrait), plus une bascule plein écran, une application installable (manifeste web et icônes), et un verrou de veille d'écran pour que l'affichage ne s'endorme plus en plein combat
- **Reprise d'un combat en cours** : si l'onglet est rechargé ou déchargé par le téléphone, une entrée « Reprendre le combat » au menu principal restaure le combat exactement où il s'est arrêté — positions, PV, jauges, pièges et journal de combat inclus
- 6 nouveaux sets vitrine (209 au total) autour de Faux-Chage, Ruse, Anti-Air, Poursuite, Corps Perdu et Attraction

### Améliorations

- IA plus fine : elle se place désormais délibérément pour aligner une éjection hors de l'arène, et évite de stationner au bord quand un ennemi peut l'éjecter
- Les écrans de menu sont désormais mémorisés après un rechargement, l'application rouvre là où vous l'aviez laissée

### Corrections

- Zone Magique neutralise désormais tous les effets d'objets tenus restants (Veste de Combat, Ballon, Lunettes Filtre, Grosse Racine, Dé Pipé, Croc Rasoir, Pierre Royale, Spray Gorge, Herbe Mental, verrouillage Choix, Dégommage…)
- Nombreux correctifs de mise en page mobile : la timeline ne dépasse plus, le menu d'action et l'indicateur de tour s'adaptent à l'écran, les zones tactiles gardent une taille utilisable, et les libellés de l'écran de placement ne se cachent plus sous la barre de gestes
- Le genre d'un Pokemon laissé non défini au Constructeur d'équipe est désormais tiré depuis la graine du combat, il ne change plus à la reprise d'un combat

---

## v2026.7.3 — 23 juillet 2026 — Terrains liquides, décors voxel & portée en hauteur

### Nouveautés

- Les attaques tirées depuis un point haut gagnent désormais une portée supplémentaire (jusqu'à +2 cases en tirant en contrebas)
- Les Pokemon de type Plante sont désormais immunisés aux capacités poudre (Poudre Dodo, Para-Spore, Poudre Toxik, etc.)
- Boul'Armure double désormais la puissance de Roulade et Ball'Glace tant qu'elle est active (se cumule avec leur montée en boule de neige)
- Les cases d'eau et de lave s'affichent désormais comme des bassins translucides et encaissés — les Pokemon au sol pataugent dans l'eau peu profonde ou s'enfoncent dans l'eau profonde, tandis que les volants planent au-dessus ; les surfaces s'animent avec des reflets, une lueur et des ondulations, avec de l'écume le long du rivage
- Les décorations de carte sont désormais de vrais objets voxel 3D qui ondulent au vent
- 51 pré-évolutions manquantes de la Gen 1 ont désormais les bons noms français et anglais

### Améliorations

- Le zoom caméra passe désormais par 3 niveaux discrets avec un lissage fluide
- Les objets tenus affichent désormais leur icône officielle dans le panneau d'information au lieu d'un émoji générique
- Les sélecteurs du Team Builder recherchent désormais à la fois dans les noms français et anglais, tolérants aux accents et fautes de frappe
- Les effets météo affichent désormais des icônes vectorielles nettes
- IA plus futée : elle pèse désormais le coût en temps de ses actions (fini le spam d'attaques lentes et faibles quand un K.O. est à portée) et valorise mieux les capacités de perturbation d'objet contre les cibles à forte valeur

### Corrections

- Les Pokemon volants transitionnent désormais en douceur entre vol et marche aux limites de case, et se reposent correctement selon le terrain (au sol sur terre ferme, en vol stationnaire au-dessus des liquides)
- Les capacités de contact multi-frappes s'arrêtent désormais si l'attaquant tombe K.O. en cours de route (recul au contact)
- Le recul d'Orbe Vie s'applique désormais une fois par attaque, plutôt qu'une fois par frappe
- Zone Magique désactive désormais correctement davantage d'effets d'objet tenu tant qu'un Pokemon s'y trouve
- L'indicateur de boussole conserve désormais une taille et une position fixes à l'écran
- Suppression des artefacts de rendu en demi-bloc restants sur les cases liquides

---

## v2026.7.2 — 18 juillet 2026 — Morphing, ring-outs & Gen 1 quasi complet

### Nouveautés

- **Le Morphing débarque** — Métamorph rejoint le roster avec la capacité Morphing et le talent Imposteur. En copiant sa cible, il en devient une réplique complète : même espèce, mêmes stats, mêmes attaques, même talent et même typage jusqu'à la fin du combat (Imposteur se déclenche tout seul à l'entrée).
- **Nouvelle carte : Le Mur** — une arène de glace pyramidale pensée pour les projections hors de l'arène. Les attaques à recul (Draco-Queue, Coud'Krâne, Draco-Charge) peuvent éjecter un Pokemon du plateau ou l'envoyer glisser sur la glace jusqu'à un mur, un piège ou droit dans le vide pour un K.O.
- **Le contenu Gen 1 est quasi complet** — ajout des 9 dernières attaques apprenables (Relâche, Avale, Prio-Parade, Piège de Venin, Rayon Lune, Aurore, Partage Garde, Métalaser, Grêle) et des 7 derniers talents (Récolte, Délestage, Piège Sable, Gaz Inhibiteur, Fouille, Prédiction, Anticipation), plus une fournée de nouveaux objets tenus. Chaque Pokemon du roster dispose désormais de sa panoplie complète.
- **14 nouveaux sets prêts à jouer** — des builds compétitifs emblématiques comme un Ronflex Cognobidon, un Colossinge Mitra-Poing, un Ectoplasma Coup Bas ou un Kangourex Bluff, jouables directement depuis la liste des sets.

### Améliorations

- **Une IA bien plus futée** — une refonte en trois passes apprend à l'IA des dizaines de tactiques qu'elle ignorait : elle traque désormais les projections hors de l'arène sur Le Mur (recul vers une chute ou une glissade = K.O.), grimpe pour frapper en surplomb, exploite la manipulation de stats, la perturbation d'objets, les coups de sacrifice/auto-K.O., la redirection, la manipulation de talents, les moves de soin et de résurrection, ainsi que le contrôle de la vitesse et du terrain — au lieu de simplement choisir le plus gros coup brut.
- **Team-building élargi** — de nouveaux objets tenus (Bandeau, Dé Pipé, Pierrallégée, objets renforçant les pièges, et d'autres) et des attaques de boost multi-alliés (Grondement, Magné-Contrôle) ouvrent de nouvelles stratégies.

---

## v2026.7.1 — 11 juillet 2026 — 500 capacités, K.O. en un coup & interactions d'objets

### Nouveautés

Une énorme mise à jour de contenu : le roster de capacités franchit le cap des **500 capacités** (411 → 500), avec **89 nouvelles capacités** réparties sur une douzaine de nouvelles familles, plus **8 nouveaux talents** et **12 nouveaux objets tenus**.

- **K.O. en un coup** — Abîme (Fissure), Glaciation (Sheer Cold), Guillotine et Empal'Korne (Horn Drill), réinventées en formes tactiques (ligne, cône, cible unique). Elles mettent K.O. instantanément au contact, avec une panoplie complète de contres : Fermeté (Sturdy) accorde l'immunité totale, Ceinture Force (Focus Sash) / Ténacité (Endure) laissent la cible à 1 PV, Protection (Protect) bloque, Clonage (Substitute) absorbe le coup.
- **Sacrifice et self-K.O.** — Explosion, Explo-Brume (Misty Explosion), Souvenir (Memento), Tout ou Rien (Final Gambit), ainsi que le **premier move de résurrection** du jeu, Vœu Soin (Healing Wish) — ressuscite un allié K.O. à 50% de ses PV max, ou soigne intégralement un allié vivant. Lien du Destin (Destiny Bond) et Rancune (Grudge) punissent celui qui met le lanceur K.O.
- **Capacités de manipulation d'objet tenu (12)** — volez, retirez, échangez, lancez ou dévorez l'objet tenu de la cible : Sabotage (Knock Off), Larcin (Thief), Implore (Covet), Tour de Magie (Trick), Passe-Passe (Switcheroo), Dégommage (Fling), Picore (Pluck), Piqûre (Bug Bite), Calcination (Incinerate), Gaz Corrosif (Corrosive Gas), Recyclage (Recycle) et Éructation (Belch).
- **Capacités de copie de move** — Métronome (Metronome) et Blabla Dodo (Sleep Talk) déclenchent une capacité aléatoire (le plateau révèle la forme de la capacité tirée avant de viser, sans en dévoiler le nom) ; Mimique (Mirror Move), Photocopie (Copycat), Copie (Mimic) et Gribouille (Sketch) copient la dernière capacité utilisée par un adversaire.
- **Capacités de manipulation de type** — Conversion, Conversion 2, Copie-Type (Reflect Type), Détrempage (Soak) et Flamme Ultime (Burn Up) changent le typage d'un Pokemon en plein combat.
- **Capacités de manipulation de talent** — Soucigraine (Worry Seed), Suc Digestif (Gastro Acid), Imitation (Role Play) et Échange (Skill Swap) écrasent, suppriment, copient ou échangent les talents à la volée.
- **Capacités de manipulation de stats** — Buée Noire (Haze), Boost (Psych Up), Bain de Smog (Clear Smog), Renversement (Topsy-Turvy), Permugarde (Guard Swap), Permuforce (Power Swap), Permuvitesse (Speed Swap) et Permucœur (Heart Swap) pour réinitialiser, copier, inverser ou échanger les crans de stats.
- **Capacités de champ global** — Gravité (Gravity), Zone Étrange (Wonder Room) et Zone Magique (Magic Room) en grandes zones de rayon 3, et Vent Arrière (Tailwind) en effet de vent global.
- **Capacités de phazing** — Cyclone (Whirlwind), Hurlement (Roar) et Projection (Circle Throw) éjectent une cible vers sa zone de spawn.
- **Capacités de verrouillage multi-tour** — Mania (Thrash), Danse Fleurs (Petal Dance), Colère (Outrage) et Grand Courroux (Raging Fury) vous enchaînent 2-3 tours de rage forcée ; Brouhaha (Uproar) ajoute une aura anti-sommeil ; Ball'Glace (Ice Ball) est un clone snowball de Roulade.
- **Capacités de priorité et de timing** — Bluff (Fake Out), Escarmouche (First Impression), Coup Bas (Sucker Punch), ainsi que des capacités de charge réactive qui s'arment si l'on est frappé : Mitra-Poing (Focus Punch), Bec-Canon (Beak Blast), Carapiège (Shell Trap).
- **Capacités axées sur les coups critiques** — Puissance (Focus Energy) et Affilage (Laser Focus) pour des crans de critique supplémentaires, Yama Arashi (Storm Throw) pour un critique garanti, Dark Lariat (Darkest Lariat) pour ignorer les crans défensifs de la cible, et Cri Draconique (Dragon Cheer) pour booster le taux de critique d'un allié.
- **Capacités de dégâts utilitaires** — Faux-Chage (False Swipe, ne met jamais K.O.), Croc Fatal (Super Fang, divise les PV actuels par deux), Ruse (Feint, traverse Protection), Anti-Air (Smack Down, cloue les Volants au sol), Poursuite (Pursuit, double les dégâts dans le dos) et Corps Perdu (Vital Throw, ne rate jamais).
- **Capacités de buff et de statut** — Malédiction (Curse), Bâillement (Yawn), Cognobidon (Belly Drum), Acupression (Acupressure), Attraction (Attract) et Vol Magnétik (Magnet Rise, lévite pendant 5 tours, survole la lave, l'eau profonde et les pièges).
- **Capacités de ciblage grille** — Par Ici (Follow Me), Poudre Fureur (Rage Powder), Après Vous (After You) et Interversion (Ally Switch), réinterprétées pour la grille tactique.

**Nouveaux talents (8)** : Sans Limite (Sheer Force), Sérénité (Serene Grace), Brise Moule (Mold Breaker), Gloutonnerie (Gluttony), Tension (Unnerve), Moiteur (Damp), Cœur Soin (Healer), Glu (Sticky Hold).

**Nouveaux objets tenus (12)** : Veste de Combat (Assault Vest), Grosse Racine (Big Root), Herbe Mental (Mental Herb), Ballon (Air Balloon), Lunettes Filtre (Safety Goggles), Pare-Effet (Protective Pads), Talisman Sain (Clear Amulet), Gant de Boxe (Punching Glove), Spray Gorge (Throat Spray), Métronome (Metronome), Bouton Fuite (Eject Button), Carton Rouge (Red Card).

### Corrections

- Le texte d'efficacité de type qui chevauchait le chiffre de dégâts sur les coups multiples / secondaires est corrigé.
- L'aperçu de charge qui s'affichait à tort pour les capacités qui sautent leur tour de charge en plein soleil (ex : Lance-Soleil sous soleil) est corrigé.

---

## v2026.6.4 — 22 juin 2026 — Gen 1 complet, 92 objets, 95 talents & nouvelles mécaniques

### Nouveautés

- **Roster Gen 1 complet** — 150 Pokemon jouables, toutes les pré-évolutions sont désormais incluses (Métamorph exclu). Le movepool de chaque pré-évolution est dérivé de son learnset officiel.
- **92 objets tenus** (42 → 92 au total) — le système d'objets tenus devient un levier stratégique complet :
  - **Objets boost de type (18)** : plaques élémentaires et encens, chacun accorde ×1.2 au type correspondant
  - **Baies anti-type (18)** : chacune divise par 2 les dégâts super-efficaces d'un type donné ; consommée au contact
  - **Baies de pincement (4)** : augmentent une stat de +1 quand les PV tombent à 25% ou moins
  - **Baies soin-statut (7)** : soignent un statut spécifique en fin de tour
  - **Objets de réaction au coup reçu (4)** : Bulbe, Pile, Boule de Neige, Lichen Lumineux — augmentent une stat quand le porteur est touché par le type déclencheur ; consommés
  - **Roches de durée météo (3)** : Roche Humide, Roche Lisse, Roche Glace — prolongent leur météo de 5 à 8 tours
  - **Graines de terrain (4)** : Graine Électrik, Graine Herbe, Graine Psychique, Graine Brume — augmentent une stat déclenchée sur le champ correspondant ; consommées
  - **Objets précision** : Loupe (+10% précision), Lentille Zoom (+20% si le porteur agit après la cible)
  - **Objets évasion** : Poudre Claire et Encens Doux (−10% sur la précision des attaques entrantes)
  - **Objets flinch** : Roche Royale et Croc Rasoir (+10% de chances d'apeurer sur tout move offensif sans flinch propre)
  - **Autres** : Orbe Toxique, Bandeau Muscle, Lunettes Sages, Grelot Coque
- **95 talents** (52 → 95 au total) — 42 nouveaux talents Gen 1, répartis en trois tiers :
  - *Tier A* : Téméraire, Rivalité, Lentiteintée, Régé-Force, Sniper, Colérique, Acharné, Battant, Inconscient, Querelleur, Multi-Coups
  - *Tier B* : Cœur de Coq, Lumiattirance, Vaccin, Baigne Sable, Rideau Neige, Phobique, Mue, Hydratation, Cuvette, Corps Gel, Écaille Spéciale, Cœur Noble, Sécheresse, Impassible
  - *Tier C* : Engrais, Brasier, Torrent, Essaim, Force Soleil, Force Sable, Peau Sèche, Feuille Garde, Envelocape, Armurouillée, Pieds Confus, Pied Véloce, Anti-Bruit, Télécharge, Peau Miracle, Agitation, Analyste, Puanteur, Suintement, Boom Final, Infiltration
  - Tous les talents sont sélectionnables dans le Constructeur d'équipe pour tout Pokemon qui les possède naturellement
- **Pièges au sol** — nouvelle catégorie de capacités : posez des pièges case par case pour miner le terrain sur plusieurs tours ; les pièges se déclenchent quand un ennemi entre sur une case piégée :
  - **Picots (Spikes)** — dégâts à l'entrée (1/8, 1/6 ou 1/4 PV selon le nombre de couches)
  - **Pièges de Roc (Stealth Rock)** — dégâts à l'entrée proportionnels à l'efficacité de type Roche
  - **Pics Toxik (Toxic Spikes)** — empoisonne (1 couche) ou empoisonne gravement (2 couches) à l'entrée
  - **Toile Gluante (Sticky Web)** — réduit la Vitesse de −1 à l'entrée
  - **Tour Rapide (Rapid Spin)** et **Anti-Brume (Defog)** suppriment les pièges à proximité
- **Distorsion (Trick Room)** — crée une zone statique en diamant (rayon Manhattan 3) pendant 5 tours de l'horloge du lanceur. Dans la zone, l'ordre des actions est inversé : les Pokemon lents agissent avant les rapides. Entrer ou sortir de la zone modifie votre position dans la timeline, ce qui en fait un enjeu tactique permanent.
- **Capacités différées et décompte** :
  - **Prescience (Future Sight)** — cible une case (portée 4) ; frappe tout ce qui se trouve dans un rayon 1 autour de cette case 2 tours plus tard ; l'offense est figée au lancer, la défense recalculée à l'impact
  - **Requiem (Perish Song)** — attache un décompte de 3 tours à tous les Pokemon dans l'aura mobile du lanceur (rayon 2) ; tout Pokemon dont le compteur atteint 0 est mis K.O., lanceur compris
  - **Balance (Pain Split)** — moyenne instantanée des PV entre le lanceur et la cible
  - **Effort (Endeavor)** — ramène les PV de la cible au niveau de ceux du lanceur (uniquement si la cible en a davantage)
  - **Coup d'Main (Helping Hand)** — accorde à un allié adjacent un boost ×1.5 sur sa prochaine capacité offensive
- **Capacités de contrôle** :
  - **Possessif (Imprison)** — les ennemis ne peuvent plus utiliser de capacités que le lanceur connaît ; l'effet disparaît si le lanceur est mis K.O.
  - **Dissonance Psy (Psychic Noise)** — Psy Spéciale 75, pattern Cône ; perce le Clonage (capacité sonore) ; applique un Blocage-Soin de 2 tours sur les cibles touchées (bloque l'utilisation de capacités de soin et les soins entrants)
  - **Dépit (Spite)** — inflige une pénalité CT unique à la cible (sa prochaine action coûte 350 CT supplémentaires) ; bloqué par le Clonage
- **Nouvelles capacités à puissance variable** :
  - **Hommage Posthume (Last Respects)** — puissance multipliée par (1 + nombre d'alliés tombés au combat)
  - **Branchicrok (Fishious Rend)** et **Prise de Bec (Bolt Beak)** — infligent le double de dégâts contre une cible qui n'a pas agi depuis la dernière action du lanceur

### Améliorations

- **Dash directionnel** — nouvelle option de déplacement : foncez dans l'une des 4 directions cardinales sans cibler un ennemi. Complète les capacités Hit-and-Run existantes.
- **Roulade (Rollout) snowball** — les dégâts et la portée augmentent à chaque tour consécutif d'utilisation.
- **Couleurs de prévisualisation d'attaque** alignées par intention — tooltip et surbrillance au sol correspondent toujours.
- **Curseur épuré** — un unique surlignage voxel remplace le système de curseur multi-variantes.

### Corrections

- L'animation de K.O. attend désormais la fin de l'animation de dégâts avant de jouer.
- Les indicateurs de Coup d'Main et Requiem apparaissent maintenant comme badges dans le panneau d'info au lieu d'icônes sur la barre de PV.
- Le double K.O. est désormais résolu correctement en match nul au lieu de provoquer un plantage.

### Distribution

- Les sprites Gen 1 sont regroupés en 3 fichiers, maintenant le jeu bien en-dessous de la limite de 1000 fichiers d'itch.io.
- Les chemins d'assets sont maintenant relatifs, ce qui corrige l'affichage sur itch.io et GitHub Pages.

---

## v2026.6.3 — 16 juin 2026 — Renderer Babylon.js & Rotation de caméra

### Nouveautés

- **Nouveau moteur de rendu Babylon.js** — le combat tourne désormais sur un moteur 3D isométrique complet (Babylon.js 8). Les sprites Pokemon sont des billboards 2D-HD posés sur un terrain 3D extrudé, pour une image plus nette et lisible qu'avec l'ancien renderer plat. Les unités cachées derrière un terrain en hauteur restent visibles sous forme de contour coloré (effet X-ray), afin de ne jamais perdre de vue votre équipe.
- **Rotation de caméra** — appuyez sur **← / →** pour faire pivoter la vue par paliers de 90°. Utilisez les quatre angles pour voir autour des collines, piliers et autres reliefs qui bloqueraient la vue.
- **Affichage plein écran** — le jeu remplit désormais toute la fenêtre du navigateur et s'adapte automatiquement à toutes les résolutions, sur bureau comme sur mobile.

---

## v2026.6.2 — 12 juin 2026 — Champs de Terrain, Capacités de Soin & Capacités Réactives

### Nouveautés

- **Nouveau système de champs de terrain** : certaines capacités peignent une zone de terrain (diamant de rayon 3) qui reste sur place pendant que le lanceur se déplace. Se trouver dans la zone modifie le comportement des capacités — boosts, soin, immunités aux statuts et barrière anti-dash.
- **4 capacités poseurs de champ** : Champ Herbu, Champ Électrifié, Champ Brumeux, Champ Psychique.
  - *Herbu* : +1/16 PV/tour + boost capacités Plante
  - *Électrifié* : immunité Sommeil + boost capacités Électrik
  - *Brumeux* : protection statuts et confusion + dégâts Dragon divisés par 2
  - *Psychique* : bloque les attaques Dash + boost capacités Psy
- **6 capacités réactives au champ** : Gliss'Herbe, Monte-Tension, Vaste Pouvoir, Explo-Brume, Champlification, Force Nature.
- **11 capacités de soin** (nouveau rôle support/healer) : E-Coque, Paresse, Racines, Anneau Hydro, Vibra Soin, Fontaine de Vie, Vœu, Aromathérapie, Vole-Force, Dévorêve, Boule Pollen.
- **17 capacités à déclencheur réactif** (dégâts dépendant d'événements récents) : Avalanche, Vendetta, Assurance, Voix Envoûtante, Feu Envieux, Écho, Chant Canon, Poing de Colère, Vengeance, Trépignement, Ronflement, Dernier Recours, Chargeur, Baston, Aire d'Herbe / Aire de Feu / Aire d'Eau.
- **Objet tenu Champ'Duit (Terrain Extender)** : étend la durée d'un champ de terrain de 5 à 8 tours.
- **2 nouvelles capacités** : Baston, Boue-Bombe.

### Améliorations

- Les Pokemon Endormis qui connaissent une capacité utilisable uniquement en sommeil (Ronflement) reçoivent désormais un tour restreint au lieu d'être complètement sautés.
- Les zones de champ de terrain affichent un contour coloré, un effet de lueur et un compteur de tours visible sur le terrain.

---

## v2026.6.1 — 5 juin 2026 — 354 Capacités, Clonage & Mécaniques Avancées

### Nouveautés

- **Plus de 180 nouvelles capacités** — le roster de capacités a presque doublé, atteignant désormais **354 capacités**
- **Clonage (Substitute)** — dépensez des PV pour créer un leurre qui absorbe les coups, les statuts et les baisses de stats. Les capacités sonores le contournent
- **Provoc (Taunt)** — force la cible à n'utiliser que des capacités offensives pendant 3 tours ; les capacités de statut, setup et soutien sont bloquées
- **Encore** — oblige la cible à répéter sa dernière capacité utilisée pendant plusieurs tours
- **Entrave (Disable)** — bloque une des capacités de la cible, la rendant inutilisable pendant plusieurs tours
- **Capacités à puissance conditionnelle** dont la force dépend de l'état du combat : Façade, Représailles, Choc Venin, Acrobatie, Force Ajoutée, Boule Élek, Gyroballe, Saumure, Essorage, Giclédo et bien d'autres
- **Capacités basées sur le poids** : Balayage, Nœud Herbe, Tacle Lourd, Tacle Feu — la puissance varie selon la différence de poids entre l'attaquant et la cible
- **Capacités d'inversion de stat** : Bodypress inflige des dégâts avec la Défense du lanceur au lieu de l'Attaque ; Tricherie utilise la stat d'Attaque de la cible
- **Capacités signature et avancées** : Choc Mental, Onde Mentale, Lyophilisation (super efficace contre l'Eau quel que soit son type), Triple Axe, Saut de Pied, Coup de Pied Axe

### Améliorations

- Nouveaux écrans de chargement avec barre de progression et astuces de jeu qui défilent
- Sandbox : contrôle des deux équipes en manuel, réglage des paliers Précision/Esquive, sélection des capacités via des cartes

### Corrections

- Les noms EN de capacités n'affichent plus les slugs internes bruts (ex: rock-slide, confuse-ray)
- Écran noir corrigé à l'entrée en combat et prévisualisation de carte qui n'apparaissait pas
- Clignotement de police corrigé sur les boutons du menu au premier chargement

---

## v2026.5.2 — 23 mai 2026 — Barrières, Capacités de charge & Hit-and-Run

### Nouvelles capacités

- **Protection (Reflect)** — pose une aura de Protection mobile (r3 autour du lanceur). Les attaques physiques infligent ×0.5 dégâts au lanceur et à ses alliés dans le rayon. L'aura suit le lanceur en déplacement. Dure 5 tours (8 avec Argile Lumière).
- **Mur Lumière (Light Screen)** — identique à Protection mais pour les attaques spéciales.
- **Casse-Brique (Brick Break)** — ×2 dégâts contre le lanceur d'une aura active, et détruit immédiatement toutes ses auras. Dégâts normaux (toujours réduits par les écrans si applicable) contre les alliés protégés qui ne sont pas le lanceur.
- **Relais (Baton Pass)** — transfère tous les 7 paliers de stat (Attaque, Défense, Atq Spé, Déf Spé, Vitesse, Précision, Esquive) à un allié adjacent, puis remet à zéro les paliers du lanceur. Les paliers négatifs se transfèrent aussi.
- **Tête de Masse (Skull Bash)** — charge 2 tours. Tour 1 : augmente la Défense du lanceur de +1. Tour 2 : attaque physique Normale 130 de puissance.
- **Tranche-Ciel (Sky Attack)** — charge 2 tours. Tour 2 : attaque physique Vol 140, avec un taux de coup critique augmenté et 30% de chances de provoquer un Flinch.
- **Tranche-Vent (Razor Wind)** — charge 2 tours. Tour 2 : attaque spéciale Normale 80 avec taux critique augmenté, frappe en Cône r3 devant le lanceur.
- **Demi-Tour (U-turn)** — Insecte Physique 70. Frappe une cible dans r1, puis repli sur une case vide dans r4 autour du lanceur. Pas de repli si l'attaque rate ou est bloquée par Abri.
- **Échange Volt (Volt Switch)** — Électrik Spécial 70. Même principe que Demi-Tour, sans contact, portée r2.
- **Demi-Tour Aqua (Flip Turn)** — Eau Physique 60. Même principe que Demi-Tour, contact, portée r1.

### Nouvelles mécaniques

- **Auras barrières (Protection / Mur Lumière)** — contrairement aux jeux principaux, les écrans sont mobiles : l'aura suit le lanceur sur le champ de bataille. Les alliés dans un rayon r3 (distance Manhattan) bénéficient de la réduction de dégâts. Quittez le rayon et la protection cesse jusqu'au retour. Les coups critiques percent les écrans.
- **Ciblage Hit-and-Run** — Demi-Tour, Échange Volt et Demi-Tour Aqua introduisent un flux en 2 phases : choisissez d'abord la cible, puis la case de repli (surlignée en cyan). Si aucune case libre n'est disponible, le Pokemon reste sur place.
- **Flinch** — nouveau statut volatile. Un Pokemon qui Flinche perd son Déplacement et son Action pour ce tour, mais peut encore choisir son orientation.
- **Indicateur d'état de charge** — l'icône ⚡ apparaît désormais de façon persistante sur la barre de PV d'un Pokemon en cours de charge, pour voir d'un coup d'œil qui se prépare à frapper.

### Améliorations

- Les tooltips de capacités affichent maintenant le tag "2 tours de charge" sur les 11 capacités de charge, avec la note "(instant sous Soleil)" pour Lance-Soleil.
- Le panneau d'info affiche un badge "Charge {capacité}" quand un Pokemon est en tour de charge.
- **ID des capacités normalisés** en kebab-case dans tout le code (aucun impact gameplay).
- **Sandbox Studio refondu** — nouvelle interface avec un adversaire Dummy jouable, idéal pour tester les mécaniques en direct.

### Distribution

- **Page itch.io en ligne** — [kekel87.itch.io/pokemon-tactics](https://kekel87.itch.io/pokemon-tactics) — mise à jour automatique à chaque release.
- GitHub Pages toujours disponible sur [kekel87.github.io/pokemon-tactics](https://kekel87.github.io/pokemon-tactics).

---

## v2026.5.1 — 20 mai 2026 — Roster Gen 1 complet + Constructeur d'équipe

### Roster

- **81 Pokemon jouables** — toutes les évolutions finales Gen 1 (Florizarre, Dracaufeu, Tortank...) ainsi que les trois oiseaux légendaires (Artikodin, Électhor, Sulfura), Mewtwo, Mew et toutes les autres espèces finales Gen 1. Métamorph (Ditto) **n'est pas encore jouable**.
- **Genres** : les Pokemon ont désormais un genre ♂, ♀ ou asexué selon les ratios officiels. Affiché par des symboles colorés dans le panneau d'info.

### Constructeur d'équipe

- **Interface Constructeur d'équipe complète** : depuis le menu principal, créez et sauvegardez des équipes de 6 Pokemon
- Pour chaque slot : choisissez l'**espèce**, le **talent**, l'**objet tenu**, la **nature**, **4 capacités** et répartissez vos **Points de Stat** (PS)
- **Sets OP prédéfinis** (1 à 3 par Pokemon) pour appliquer un set compétitif en un clic
- **Import/export Pokemon Showdown** : collez une équipe Showdown pour l'importer, ou copiez votre équipe pour la partager
- Sauvegarde automatique dans le navigateur (localStorage) avec indicateur "Sauvegardé"
- À la sélection d'équipe : choisissez une équipe sauvegardée ou générez une équipe aléatoire ; au placement, choisissez quels Pokemon déployer

### Talents

- **52 talents** implémentés — chaque Pokemon possède un talent passif qui s'active automatiquement
- En vedette : Intimidation, Lévitation, Multiécaille (Dracolosse), Soin Naturel (Staross), Cran (Machoc), Calque (Porygon), Pression (légendaires + Mewtwo), Œil Composé (Aéromite), Garde Magique (Alakazam), Joli Sourire (Rondoudou) avec vérification du genre, Torche (Pyroli), Absorb'Eau (Aquali), Absorb'Volt (Voltali), Macho (Léviator, Scarabrute), Aucun Garde (Mackogneur) et bien d'autres

### Natures

- **25 natures** avec modificateurs ±10% sur les stats (PV jamais affectés). Configurées dans le Constructeur d'équipe.

### Objets tenus

- **22 objets tenus** : Ceinture Choix, Foulard Choix, Lentilles Choix, Restes, Orbe Vie, Ceinture Force, Ceinture Expert, Casque Gonflé, Police Faiblesse, Lentilles Portée, Baie Sitrus, Herbe Blanche, Boue Noire, Orbe Flamme, Baie Salace, Gemme Normale, Roc Chaleur, Poireau, Os Épais, Ballon Lumineux, Bottes Glissantes, Éviolite

### Points de Stat (PS)

- Les EV sont remplacés par des **Points de Stat** dans l'interface : 1 PS = 8 EV, maximum 66 au total, 32 par stat. IV fixés à 31.
- Quatre presets SP par Pokemon : Attaquant Phys, Attaquant Spé, Tank Phys, Tank Spé

### Météo

- **Système météo complet** : Soleil, Pluie, Tempête de Sable, Neige
- Modificateurs de puissance : Feu/Eau ×1.5 ou ×0.5 selon la météo
- Précision overrides : Tonnerre Vrai / Ouragan 100% sous Pluie, Blizzard 100% sous Neige
- Bonus défensifs : Roche +50% DéfSpé sous Sable, Glace +50% Déf sous Neige
- Sable inflige 1/16 PV/tour aux types non-Roche/Sol/Acier
- Lance-Soleil se charge 1 tour — tire instantanément sous Soleil, puissance divisée par 2 sous Pluie/Sable/Neige
- Météore change de type et double sa puissance sous météo active
- **Guerre des Météos** : si deux Pokemon activent une météo au même tour, le plus lent l'emporte
- Roc Chaleur étend la durée du Soleil de 5 à 8 tours
- Chlorophylle / Nage Rapide / Voile Sable s'activent sous la météo correspondante

### Corrections

- La caméra ne dérivait plus à l'écran en mode 12v1 ou enchaînements de tours rapides — corrigé
- La prévisualisation de la sélection de carte affichait une image noire — corrigé
- La précision de Croc de Mort était incohérente selon l'ordre des tests — corrigé
- 10 Pokemon (lignes Roucool, Rattata, Piafabec/Rapasdepic, Paras/Parasect, Aspicot/Coconfort) n'avaient pas de moves level-up et TM — corrigé dans le pipeline de données
- Le ratio de genre de Kangourex (Kangaskhan) corrigé à exclusivement femelle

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
