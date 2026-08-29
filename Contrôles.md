🇫🇷 **Français** | 🇬🇧 [English](Controls)

# Contrôles

Pokemon Tactics se joue intégralement au **tactile, au clavier et à la manette** — choisissez celui que vous préférez, ou changez en pleine partie. Les invites de touches et de boutons à l'écran s'adaptent automatiquement au dernier appareil utilisé.

---

## Tactile

| Geste | Action |
|-------|--------|
| **Tapez une case** | Sélectionner un Pokemon, se déplacer, ou confirmer une cible (alimente aussi le survol, donc les panneaux d'info et la prévisualisation de dégâts apparaissent dès le premier tap) |
| **Appuyez et glissez** | Déplacer la caméra |
| **Pincement (pinch)** | Zoom, par les 3 mêmes crans que la molette souris et le clavier |
| **Tapez la boussole** (coin haut-gauche) | Faire pivoter la caméra de 90° (toujours dans le même sens) |
| **Bouton Annuler** (à l'écran) | Revenir en arrière depuis un déplacement, le sous-menu d'attaque, le ciblage, ou le sélecteur d'orientation |

**Viser une capacité à motif directionnel** (cône, ligne, dash, fauche...) ouvre l'aperçu déjà affiché dans l'orientation actuelle de votre Pokemon. Taper une direction *différente* la prévisualise ; retaper la *même* direction lance l'attaque — un seul tap suffit donc dès que le défaut affiché vous convient.

Annuler n'était auparavant atteignable qu'au clavier (`Échap`) ou à la manette (`B`) — cinq des six phases annulables n'avaient aucune issue sur téléphone. Le bouton Annuler à l'écran couvre désormais les six.

---

## Clavier (touches par défaut)

| Action | Principale | Secondaire |
|--------|-----------|------------|
| Déplacer le curseur | Flèches directionnelles | `W` `A` `S` `D` |
| Confirmer / fin de tour (depuis le menu d'action) | `Espace` | `Entrée` |
| Annuler | `Échap` | — |
| Cibler suivant / précédent (preview AoE) | `Tab` | `Maj` + `Tab` |
| Rotation caméra gauche / droite | `Q` | `E` |
| Zoom avant / arrière | `R` | `F` |
| Zoom niveau 1 / 2 / 3 | `1` `2` `3` | — |
| Panoramique caméra (4 directions) | Pavé numérique `8` `2` `4` `6` | `Maj` + flèches (portables sans pavé numérique) |
| Défilement de l'ordre de jeu haut / bas | `Page ↑` / `Page ↓` | — |
| Défilement du journal de combat haut / bas | `Maj` + `Page ↑` / `Page ↓` | — |
| Afficher/masquer le journal de combat | `J` | — |
| Ouvrir le menu de combat | *(aucune par défaut — `Échap` l'ouvre déjà quand il n'a plus rien à annuler)* | — |

`Échap` est fixe et ne peut pas être réassignée — c'est toujours l'issue d'une capture de touche en cours. Toutes les autres actions ci-dessus se remappent ; voir [Réassignation](#réassignation--écran-de-contrôles) ci-dessous.

---

## Manette (touches par défaut, mapping standard)

| Action | Bouton |
|--------|--------|
| Déplacer le curseur | Croix directionnelle ou stick gauche |
| Confirmer | `A` |
| Annuler | `B` |
| Cibler suivant / précédent (preview AoE) | `X` / `Y` |
| Rotation caméra gauche / droite | `LB` / `RB` |
| Zoom avant / arrière | `RT` / `LT` |
| Panoramique caméra | Stick droit (inversion possible dans **Paramètres**) |
| Défilement de l'ordre de jeu gauche / droite | Maintenir `R3` (clic stick droit) + croix gauche / droite |
| Défilement du journal de combat haut / bas | Maintenir `R3` + croix haut / bas |
| Afficher/masquer le journal de combat | `Select` |
| Ouvrir le menu de combat | `Start` |

`B` est fixe, pour la même raison qu'`Échap`. Le curseur et le panoramique caméra sont des entrées analogiques (croix/stick et stick), donc annoncés plutôt que réassignables ; les niveaux de zoom absolus (`1`/`2`/`3` au clavier) n'ont pas d'équivalent manette — utilisez les gâchettes de zoom à la place.

---

## Réassignation — écran de Contrôles

Accessible depuis **Menu principal → Paramètres → Contrôles**, ou depuis le **menu de combat** à tout moment pendant un combat.

- **Deux emplacements clavier et un emplacement manette par action.** Cliquez une case, puis appuyez sur la touche ou le bouton voulu — la capture est en direct, et s'annule à tout moment.
- **Échange automatique des conflits** : réassigner une touche déjà utilisée par une autre action déplace le binding de cette dernière au lieu de laisser deux actions sur la même touche.
- **Réinitialisation par section**, ou **réinitialisation complète**.
- **Les lignes non réassignables restent affichées, jamais masquées** — un axe, un stick ou un geste de bouton maintenu est annoncé plutôt que proposé à la capture : l'écran sert donc aussi de référence complète de tout ce que le jeu accepte.
- **Les manettes non standards** (par exemple une manette Switch Pro sur Firefox, que le navigateur ne mappe pas au layout standard) fonctionnent une fois que vous en assignez vous-même les boutons ici.
- Vos réassignations sont conservées d'une session à l'autre (sauvegardées dans votre navigateur).

---

## Menu de combat

Ouvrez-le avec `Start`, `Échap` (quand il n'y a plus rien à annuler), ou le bouton `☰` à l'écran.

| Entrée | Ce qu'elle fait |
|--------|------------------|
| **Reprendre** | Referme le menu, retour au combat |
| **Paramètres** | Langue, bascule de la prévisualisation de dégâts, plein écran, et un raccourci vers **Contrôles** |
| **Contrôles** | L'écran de réassignation ci-dessus, sans quitter le combat |
| **Recommencer** | Rejoue le même combat depuis le placement (derrière une confirmation) |
| **Abandonner** | Termine le combat définitivement et retourne au menu principal (derrière une confirmation) |
| **Quitter** | Retourne au menu principal en gardant le combat **reprenable** depuis l'entrée « Reprendre le combat » du menu principal |

Ce n'est **pas une pause** — le combat continue de tourner derrière le menu (l'IA joue toujours ses tours). Pendant la **phase de placement** (avant le début du combat), aucune sauvegarde reprenable n'existe encore, donc « Quitter » y est l'unique sortie destructrice et demande une confirmation.

---

## Découvrabilité

- Une **légende caméra** se tient à côté de la boussole et détaille les touches de rotation et de zoom pour l'appareil en cours.
- Chaque bouton de l'écran de combat et chaque liste défilante (ordre de jeu, journal de combat) affiche sa touche ou son bouton **en dessous**.
- Toutes ces invites basculent automatiquement entre les glyphes souris, clavier, tactile et manette pour suivre le dernier appareil utilisé — aucune bascule manuelle nécessaire.
