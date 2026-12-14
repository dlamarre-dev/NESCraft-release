# NESCraft

*[English](README.md)*

Bac à sable à la première personne pour la **NES**, dans l'esprit d'un Minecraft
rudimentaire. Le monde est une grille de cases rendue en pseudo-3D par
raycasting. On coupe des arbres, on creuse la mine, on fabrique des outils et on
construit une cabane : murs, porte, toit, meubles, torches. Le monde est
sauvegardé.

- Cartouche **MMC3** (mapper 4, type TKROM), 256 Ko de PRG-ROM, CHR-ROM et 8 Ko
  de PRG-RAM avec pile (sauvegarde).
- Écrit entièrement en assembleur 6502 (ca65 / ld65).
- Testé sur **Mesen 2** ; cible : NES NTSC réelle avec un Everdrive N8 Pro.

## Bande-annonce

[▶ Voir la bande-annonce (47 s)](nescraft_trailer_fr.mp4)

## Jouer

Téléchargez `nescraft.nes` dans la [dernière version](../../releases/latest).
Le jeu démarre en anglais : choisissez **LANGUE** (*LANGUAGE*) dans le menu de
l'écran titre pour passer au français (le choix est gardé).

- **Émulateur** : Mesen (recommandé), FCEUX, Nestopia, RetroArch… (mapper 4,
  MMC3). La partie est sauvegardée automatiquement (fichier `.sav` de l'émulateur).
- **Vraie NES** : avec une cartouche flash comme l'Everdrive N8 Pro.

---

## Contrôles

### En jeu

![Guide des commandes — manette NES](docs/controls.jpeg)

| Bouton | Action |
|---|---|
| **Croix ▲ / ▼** | Avancer, reculer |
| **Croix ◄ / ►** | Tourner |
| **B maintenu + ◄ / ►** | Pas latéral (la pose est alors annulée) |
| **A** | Un coup sur le bloc, l'ennemi ou le mouton visé avec l'outil choisi (la main sinon : elle ne casse que les arbres). La main sur une porte l'ouvre ou la ferme ; sur un établi, un coffre ou une fournaise, l'utilise ; sur un lit, propose de dormir jusqu'au matin ; sur la grotte ou l'échelle, on descend dans la mine ou on en remonte. Avec de la viande choisie : la mange (crue : un demi-cœur, cuite : 2 cœurs) |
| **B** (au relâchement) | Pose l'objet choisi contre la face visée, ou devant soi si rien n'est visé. Une porte posée prolonge le bloc visé (panneau perpendiculaire à la face visée) |
| **Select** | Entre dans le mode sélection ou en sort |
| **Start** | Pause |

### Mode sélection (Select)

| Bouton | Action |
|---|---|
| **◄ / ►** | Case précédente / suivante de l'inventaire (le joueur ne bouge pas) |
| **A** ou **Select** | Confirme le choix : retour au jeu |
| **B** | Petit menu sous l'inventaire : **FABRIQUER** (grille 2×2), **JETER** (la case entière disparaît, après confirmation NON / OUI), **ANNULER** |

### Écrans du coffre, de la fabrication et de la fournaise

| Bouton | Action |
|---|---|
| **Croix** | Déplace le curseur |
| **A** | Coffre : prend l'objet. Fabrication : pose une unité de la case courante de l'inventaire ; sur le résultat, fabrique. Fournaise : pose le minerai ou le combustible, prend les lingots |
| **B** | Coffre : range la case courante. Fabrication : reprend une unité |
| **A sur SORTIR** ou **Start** | Retour au jeu (la grille et la fournaise reviennent dans l'inventaire) |
| **Select** | Mode sélection de l'inventaire (choisir l'objet à poser) ; **A** y confirme le choix, **B** propose de jeter la case (NON / OUI) |

### Menu de pause (Start)

**▲ / ▼** pour choisir, **A** pour valider, **Start** ou **B** pour reprendre.

- **REPRENDRE**
- **RETOUR AU DEPART** : point de départ de l'île
- **RECOMMENCER** : l'île redevient celle d'origine (avec confirmation)
- **NOUVEAU MONDE** : une autre île au hasard (avec confirmation)
- **MUSIQUE OUI / NON**
- **ECRAN TITRE** : retour à l'écran titre (la partie est déjà sauvegardée)

### Écran titre

**Start** (ou A) fait apparaître le choix de la partie (**▲ / ▼**, **A** pour
valider, **B** pour revenir) : **CONTINUER** ou **EFFACER** (avec confirmation)
s'il y a une sauvegarde, sinon **NOUVELLE PARTIE** ; puis **LANGUE** (A passe
de l'anglais, langue par défaut, au français et inversement ; le choix est
gardé) et **CREDITS**. Une
seule sauvegarde : la PRG-RAM de 8 Ko du MMC3 n'en tient pas plus. Elle garde
environ 1000 cases modifiées ; au-delà, les arbres abattus les plus loin sont
oubliés (ils repoussent) pour faire place aux nouvelles constructions.

Un vieux code bien connu, entré avant Start, a son petit effet sur la nouvelle
partie suivante…

### Musiques et sons

Trois morceaux originaux : le jour (et l'écran titre), calme ; la nuit, le
danger guette ; la mine, lugubre. Le morceau change à la tombée de la nuit et
dans la mine.

Effets : coups et blocs cassés, épée, porte qui grince ou claque, bloc posé,
fabrication (avec une petite fanfare la première fois qu'on fabrique un
objet), feu de la fournaise, bouchées quand on mange, cris des bêtes proches (bêlements, grognements,
glapissements) et leurs cris de mort, « tink » quand le coup ne fait rien (bloc
incassable, outil trop faible). Avec un seul demi-cœur, il clignote et on
entend battre son cœur.

---

## Recettes

Les formes peuvent être placées n'importe où dans la grille, comme dans
Minecraft. La grille **2×2** s'ouvre avec Select, B, FABRIQUER ; la grille **3×3**
avec la main (A) sur un **établi**. Une recette de plus de 2 cases de large ou
de haut demande l'établi.

Légende : `B` bois, `P` planches, `S` bâton, `R` pierre, `C` charbon, `F` lingot
de fer, `L` laine, `·` case vide.

### Matériaux

| Résultat | Forme | Grille |
|---|---|---|
| 4 planches | `B` | 2×2 |
| 4 bâtons | `P`<br>`P` | 2×2 |
| 4 briques | `R R`<br>`R R` | 2×2 |
| 4 torches | `C`<br>`S` | 2×2 |

### Construction et meubles

| Résultat | Forme | Grille |
|---|---|---|
| Établi | `P P`<br>`P P` | 2×2 |
| 6 toits | `P P P` | établi |
| 3 portes | `P P`<br>`P P`<br>`P P` | établi |
| Chaise | `S ·`<br>`P P`<br>`S S` (ou son reflet) | établi |
| Coffre | `P P P`<br>`P · P`<br>`P P P` | établi |
| Lit | `L L L`<br>`P P P` | établi |
| Fournaise | `R R R`<br>`R · R`<br>`R R R` | établi |

### Outils

Bois (`P`), pierre (`R`) ou fer (`F`) pour la tête, toujours des bâtons pour le
manche. Les haches acceptent aussi leur reflet.

| Résultat | Forme | Grille |
|---|---|---|
| Hache | `X X`<br>`X S`<br>`· S` | établi |
| Pioche | `X X X`<br>`· S ·`<br>`· S ·` | établi |
| Épée | `X`<br>`X`<br>`S` | établi |

`X` = `P` (bois), `R` (pierre) ou `F` (fer).

Usure : bois 32 coups, pierre 64, fer 128 ; un outil rangé au coffre en
ressort neuf. Il faut une pioche pour la pierre et la brique, une pioche de
pierre pour le minerai de fer.

### Fournaise

La main (A) sur une fournaise ouvre son écran : **minerai de fer** dans la case
du minerai, **combustible** dans la sienne (charbon : 4 lingots, bois : 2,
planches : 1). Un lingot de fer toutes les 4 s tant que l'écran est ouvert. La
**viande crue** se met aussi dans la case du minerai : elle donne de la viande
cuite au même rythme.

## Mine

L'entrée de la mine (une grotte dans une butte de rochers) est cachée quelque
part sur chaque île, loin de la zone de départ : il faut explorer pour la
trouver. On y trouve du charbon et du minerai de fer.

## Le dragon

Une **entrée dorée** est cachée sur chaque île, plus loin que la grotte. Elle
mène à une salle mystérieuse : un bloc d'or (seule la pioche de fer en vient à
bout) garde une porte de fer, derrière laquelle attend le dragon de l'île.

Le dragon, vert et or, marche dans son arène, crache des boules de feu (un
cœur chacune) et mord de près. Seules les épées de **pierre** et de **fer** le
blessent (le fer frappe plus fort). Blessé, il s'agite : plus rapide, plus de
feu, puis il vire au rouge et or. Vaincu, il laisse un **diamant** : le prendre
(A) termine l'aventure, avec le temps de jeu. Mourir dans l'arène ne coûte
rien : on revient dans la salle avec tout son inventaire.

## Moutons

Vingt-deux moutons errent sur chaque île, le jour. La nuit, ils se cachent, sauf
celui qu'on a déjà sous les yeux. Tués, ils donnent souvent de la **viande** et
parfois de la **laine** (pour le lit), puis un autre réapparaît ailleurs.
