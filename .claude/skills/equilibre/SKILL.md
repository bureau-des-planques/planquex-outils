---
name: equilibre
description: Mesure par simulation l'effet d'une règle maison ou d'un changement de cartes sur l'équilibre de Planquex. À utiliser avant de garder une règle maison, après un rééquilibrage, ou quand un Deck ou une faction semble dominer.
argument-hint: "[module de règle, carte ou faction à mesurer]"
---

# Équilibrage

Sujet : $ARGUMENTS

1. Lance `pnpm run simulate` sur au moins 5 000 parties IA contre IA, graines fixées, deux fois : **avec** et **sans** le changement. Pour une règle maison, c'est son module activé puis coupé.
2. Relève : taux de victoire du premier joueur, taux par faction et par Deck type, durée moyenne en tours, part de parties à égalité, part de parties finies avant le tour 4.
3. Compare aux seuils :
   - premier joueur entre 45 % et 55 % ;
   - aucune faction au-delà de 60 % contre l'ensemble ;
   - durée moyenne qui ne bouge pas de plus de 2 tours ;
   - moins de 5 % de parties finies avant le tour 4.
4. Verdict en un mot — **garder**, **ajuster**, **retirer** — avec les chiffres dans un petit tableau. Si « ajuster », propose une seule modification chiffrée.
5. Une ligne dans `docs/DECISIONS.md` avec le verdict et les deux chiffres clés.

Si le simulateur n'existe pas encore ou ne sait pas jouer la règle, dis-le : pas de verdict sans mesure.
