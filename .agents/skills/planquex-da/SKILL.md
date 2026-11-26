---
name: planquex-da
description: "Planquex DA — bible de style et gabarit de prompt des illustrations de cartes Planquex (Le Bureau des Planqués). À charger avant d'écrire un prompt, de juger une illustration ou de composer une carte."
---

# Planquex DA — Bible de style

Les chemins (`style/…`, `data/…`, `tools/…`, `out/…`, `docs/…`) et le CLI `pqs` sont ceux du **Studio**, un dépôt séparé du jeu (cloné dans `$PLANQUEX_STUDIO`). Sans le Studio, la bible de style et les interdits restent valables pour juger une image.

## Style (D5)
- 2D, contours noirs épais
- Aplats de couleur, très peu d'ombrage
- Visages grotesques et expressifs
- Proportions exagérées, poses comiques
- Satire du monde de l'entreprise

## Interdits (`$PLANQUEX_STUDIO/AGENTS.md` §3)
- 100 % original : aucun personnage, décor ou réplique d'une œuvre existante, pas de parodie
- Aucune image d'une œuvre existante comme référence
- Ne jamais nommer d'œuvre, de série ou d'auteur dans un prompt (refusé par `pqs gen`)
- Pas de marque, de logo ou de texte dans l'illustration ; le nom ne s'écrit jamais dans l'image (la carte l'affiche)
- La chute vise le système et les postures, jamais une personne réelle, une entreprise existante ou un groupe protégé

## Noms (planquex2, 13/11/2026)
- 222 Planqués ont un nom inventé (mot-valise phonétique, à ne pas corriger). Source : `cartes.json` ; ne jamais le modifier depuis le studio.
- Le jeu de mots de chaque nom est copié dans `data/jeux-de-mots.json` (`python3 -I tools/import-jeux-de-mots.py`) et injecté dans le prompt (`{gag}`).
- Les variantes ★ ♛ portent le nom de leur base mais méritent une image propre ; un COMEX s'écrit « nom COMEX ».

## Gabarit de prompt
`style/v3/prompt.txt`, le style « série TV » choisi par le mainteneur le 14/11/2026, est actif. Le gabarit change selon le genre de la carte : `prompt-objet.txt` pour OBJET et OUTIL, `prompt-lieu.txt` pour LIEU. Le choix est automatique (`templateFor`).
Variables : `{nom}` `{poste}` `{sujet}` `{ambiance}` `{factions}` `{gag}` `{rang}` `{apparence}`. Les anciens gabarits sont gardés pour la traçabilité : v1, v2 et `style/essais/`.

## Apparence
Corps, âge, peau, cheveux, tête et expression sont tirés de façon stable pour chaque personnage. Les variantes ★, ♛ et COMEX gardent le look de leur base. Les retouches à la main vont dans `data/apparences.json` (elles priment sur le tirage), où les 7 personnages des références sont figés. Le sexe suit le texte de la scène (« Il » ou « Elle »).
On n'exagère jamais les traits ethniques : pas de grande bouche édentée, de visage allongé ni de traits animaux. Refuse toute image qui ressemble à une caricature raciale.

## Référence de style
`R=$(ls style/v3/refs/*.jpg | paste -sd,)`, puis `pqs gen <id> --ref "$R"` passe par `gflow image i2i`. Seules nos propres images sont acceptées, sous `out/` ou `style/*/refs/`. Chaque référence ajoute environ 20 s. Avec 3 références, le style tient (`docs/vitesse-gflow.md`).
Pour plusieurs cartes : `pqs lot <ids…> --ref "$R" --count 2 [--profils p1,p2]`.

## Mesures
`python3 -I tools/style-metrics.py <image|dossier>` : couleurs, détail, épaisseur du trait, fond uni, saturation, et nombre de cibles v2 atteintes. Ces chiffres aident la revue mais ne la remplacent pas.
Aperçu pour une carte : `pqs cards show <carte-id>`.

## Planches de revue
`python3 -I tools/planche-phares.py prompt out/planche-X.jpg [phares|pilote]` : vignettes numérotées, pour que le mainteneur choisisse par numéro.

## Composition
`pqs preview <carte-id> [--image illu.png]` → `out/preview/<carte-id>.png` (420×600, rendu ×2).

## Exagération (décision du 14/11)
Les yeux exorbités sont admis pour quelques personnages (1 sur 7, tirage indépendant du teint), jamais avec une bouche grande ouverte en hurlement. À la relecture, refuser toute image dont l'exagération tombe sur des traits liés à l'origine (lèvres, nez, cheveux) plutôt que sur l'expression, les yeux ou la posture. Voir `docs/pilote-3.md`.
