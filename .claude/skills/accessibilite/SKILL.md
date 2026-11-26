---
name: accessibilite
description: Vérification et application des critères d'accessibilité WCAG 2.2 niveau AA pour Planquex — contrastes, navigation au clavier, attributs ARIA, lisibilité mobile et respect du mouvement réduit.
argument-hint: "[écran ou composant à auditer]"
---

# Skill Accessibilité (WCAG 2.2 AA)

Sujet : $ARGUMENTS

## Engagements

L'alpha de Planquex vise et vérifie le niveau **WCAG 2.2 AA** pour tous les joueurs.

## Points de contrôle

1. **Contrastes de couleurs** :
   - Texte normal : contraste minimum de 4.5:1 avec le fond (particulièrement important sur les cartes et les badges de faction sur Tailwind v4).
   - Texte en gros (titres) ou éléments d'interface actifs : minimum 3:1.
2. **Navigation au clavier et focus** :
   - Tous les boutons, cartes interactives et éléments de collection doivent être atteignables au clavier (`tabindex`, focus visible stylé).
   - Pas de piège au clavier (focus trap non intentionnel).
3. **Lecteurs d'écran et sémantique** :
   - Boutons et tuiles de combat dotés d'attributs `aria-label` clairs (ex. « Poser le Planqué X au Poste » plutôt que « Poser »).
   - Annonces de combat lisibles par les lecteurs d'écran (voir `annonces.ts`).
4. **Mouvement réduit** :
   - Respect de `prefers-reduced-motion` pour les animations de Pression, d'Arrivage et de transitions d'interface.

## Procédure d'audit

1. Inspecter le composant ou l'écran spécifié.
2. Vérifier les contrastes de texte via les outils de devtools ou Playwright.
3. Tester la navigation tabulée au clavier sur l'écran.
4. Corriger tout manquement avant de valider la tranche ou la finition.
