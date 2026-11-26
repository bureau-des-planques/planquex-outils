---
name: verif
description: Vérifie que Planquex fonctionne vraiment — typecheck, tests, build, revue des règles, puis une partie jouée dans le navigateur. Avant un commit, après une tranche, ou quand quelque chose semble cassé.
---

# Vérification

1. `pnpm run check`. S'il échoue, corrige avant d'aller plus loin.
2. Si le moteur a changé : agent `arbitre` sur le diff.
3. Agent `testeur-jeu` pour la partie en navigateur.
4. Si une animation, un reflet ou une mise en scène a changé : agent `juge-animation` sur les scènes concernées.
5. Corrige ce qui est bloquant ou contraire aux règles ; le reste va dans `docs/PLAN.md`, section « À corriger ».

Lance les agents 2, 3 et 4 en parallèle. Une tranche n'est pas finie tant qu'on ne l'a pas vue tourner.
