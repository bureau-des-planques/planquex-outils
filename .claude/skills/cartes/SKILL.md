---
name: cartes
description: Règles pour reprendre, améliorer ou créer des cartes de Planquex — stats, coûts en café, effets, textes, identifiants. À utiliser dès qu'on touche packages/data ou qu'on écrit une carte.
---

# Cartes

Base : les cartes de l'ancien dépôt (`../planquex/src/data/`, accessible au mainteneur seulement ; leur version reprise est dans `packages/data/src/cartes.json`). On les améliore, on ne les réinvente pas.

## Ce qu'on garde

- La **faction** et le **texte d'ambiance** d'une carte existante. Une scène de bureau, la chute vise le système.
- L'intitulé d'origine, qui devient le **poste** (sous-titre). Le **nom** affiché est inventé : voir « Noms ».
- Les identifiants : kebab-case, préfixe de faction, suffixes `-ex`, `-star`, `-star2`, `-star3`, `-crown`.
- Les dix factions, leurs Vulnérabilités et les huit raretés.

## Ce qu'on peut changer

- Seuil, Pressions, coûts, Talent, coût de Rotation, pour coller aux courbes ou corriger un déséquilibre.
- Un effet, s'il était un contournement des limites de l'ancien moteur.
- Ajouter des cartes là où les règles en demandent : Outils, Lieux, Présidence, doubles factions, porteurs des mots-clés maison.

## Noms

- Un mot-valise français tiré du poste et de l'illustration : « Délégator — Directeur adjoint », « Cochecase — Préventeur ».
- Un vrai mélange de lettres (recouvrement, élision), pas deux mots collés.
- Lignées mixtes : environ 70 % des évolutions n'ont pas de racine commune ; une racine ne se partage qu'au sein d'une famille. Les variantes ★ et ♛ portent le nom de la base ; COMEX et Présidence restent des mentions accolées.
- 12 caractères au plus (racine), unique dans le set. Aucun nom ni suffixe du jeu de référence, aucune personne ou entreprise réelle.
- Valider avec `pnpm run noms`.
- L'identifiant ne change jamais : il nomme aussi le fichier d'illustration.

## Courbes

Celles de `../planquex/docs/CARD-SPEC.md` §2 (ancien dépôt) font foi ; sans accès, demande-les au mainteneur. Repères : une Pression à 1 café fait 10 à 30, à 2 cafés 40 à 80, à 3 cafés 70 à 120 ; à partir de 3 cafés un effet coûte 20 à 40 de dégâts. Un Planqué paie au moins 1 café de sa faction par Pression. Un COMEX est plus fort sans être obligatoire.

## Écriture

- Français, phrase complète : « Ce Planqué… », « le Planqué adverse… ». États avec majuscule.
- Le texte dit exactement ce que le moteur fait. Pas d'effet écrit que le moteur n'applique pas.
- Un effet nouveau = une entrée dans la table d'effets du moteur + un test, avant la carte.
- Un Talent ne donne pas d'avantage de cartes net sans coût.
- **Petits textes** (satire du système, jamais d'une personne réelle ni d'un groupe) : une carte porte son `ambiance` ; chaque Pression porte la sienne (`pressions[].ambiance`, 8 à 22 mots, une ou deux phrases, jamais ouverte par « Il » ou « Elle » : `genreDe` s'en sert) ; chaque carte de base a un dossier du personnel dans `packages/data/src/dossiers.json` (25 à 50 mots, 2 à 4 phrases, qui ne répète pas l'ambiance). Une variante ★ ou ♛ lit le dossier de sa base. `packages/data/src/textes.test.ts` fait respecter tout cela.

## Tracer

Chaque carte modifiée ou créée : une ligne dans `docs/CARTES-CHANGEMENTS.md` — identifiant, avant, après, raison. Un lot de plus de dix cartes passe par `/equilibre`.

Une idée de carte, de Pression, de règle ou de nom qu'on écarte ou qu'on reporte va dans `docs/RESERVE.md`, une ligne avec sa source. Avant d'inventer, regarde d'abord la réserve.
