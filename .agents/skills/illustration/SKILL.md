---
name: illustration
description: Illustrations de cartes de Planquex — elles se font dans le Studio (dépôt séparé, `$PLANQUEX_STUDIO`), pas dans ce dépôt. À lire avant de toucher une image de carte ou les champs nom, poste, image de cartes.json.
argument-hint: "[carteId, faction ou lot à illustrer]"
---

# Illustrations

Sujet : $ARGUMENTS

Les illustrations ne se génèrent plus dans ce dépôt. Elles se font dans le **Studio** (dépôt séparé, cloné dans `$PLANQUEX_STUDIO`), avec l'agent `planquex-da` et le CLI `pqs` (style, prompts, génération, composition).

Dans ce dépôt :
- ne touche ni aux fichiers de `apps/web/public/illustrations/`, ni aux champs `nom`, `poste` et `image` de `packages/data/src/cartes.json` : le Studio travaille en parallèle ;
- une demande d'illustration se traite dans le Studio ; ici, on se limite à dire quelle carte (identifiant) et pourquoi ;
- les jeux de mots des noms, pour le Studio : `docs/noms-pour-illustrations.md`.

Ce qui reste vérifiable ici, une fois une image livrée par le Studio :
- le fichier porte exactement l'identifiant de la carte ;
- dans `CarteVue`, le cadre n'empiète ni sur le nom ni sur le Seuil et les Pressions, en 420 × 900 ;
- l'image n'est pas trop lourde pour un téléphone.

Ton : la satire vise les rôles, les postures et le système. Jamais une personne réelle, une entreprise existante ou un groupe protégé.
