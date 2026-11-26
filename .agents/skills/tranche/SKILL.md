---
name: tranche
description: Implémente la prochaine tranche non cochée de docs/PLAN.md, ou celle donnée en argument, de bout en bout. En mode plan, présente seulement le plan de la tranche.
argument-hint: "[numéro ou nom de tranche]"
disable-model-invocation: true
---

# Tranche

Cible : $ARGUMENTS — sinon la première case non cochée de `docs/PLAN.md`.

En mode plan : présente règles concernées, fichiers touchés, tests prévus, ce qu'on verra à l'écran, puis attends. Sinon, exécute.

1. Relis la partie de `docs/REGLES.md` concernée.
2. Avant d'écrire une zone qui existait déjà dans l'ancien Planquex, demande au mainteneur (ou à son agent `ancien-depot`, qui n'est pas partagé ici) ce qui est récupérable. Reprendre un bon morceau vaut mieux que le réécrire.
3. Moteur : types, actions, réducteur, effets. Une règle maison va dans son propre module, activable.
4. Tests du moteur à graine fixe pour chaque règle ; tests des routes ou messages serveur ajoutés.
5. Écran minimal pour jouer la mécanique. Fonctionnel avant joli ; le téléphone (420 × 900) d'abord.
6. `/verif`.
7. Si la tranche touche une règle maison ou des stats de cartes : `/equilibre`.
8. Coche la tranche, commit local nommé d'après elle.

Ambiguïté de règle : l'hypothèse la plus simple, une ligne dans `docs/DECISIONS.md`, on continue.

Termine en deux lignes : ce qui marche, la tranche suivante.
