# Journal du nettoyage (26/11/2026)

Ce dépôt a été construit à partir des skills et agents du dépôt du jeu et de ceux du mainteneur. Ce journal dit ce qui a été retiré ou remplacé avant publication. Les valeurs retirées ne sont pas recopiées ici.

## Fichiers modifiés

| Fichier | Retiré ou remplacé | Par |
|---|---|---|
| `skills/accessibilite/SKILL.md` | La liste de qui joue à l'alpha (cercle personnel du mainteneur). | « tous les joueurs ». |
| `skills/audio/SKILL.md` | Le modèle de carte graphique de la machine du mainteneur. | « en local, sur GPU ». |
| `skills/audio/SKILL.md` | Trois chemins personnels de l'installation ComfyUI (dossier d'installation, dossier des modèles, Python de l'environnement). | `$COMFYUI_DIR`, `<python de ton environnement ComfyUI>`, expliqués dans le README. |
| `skills/audio/SKILL.md` | Le chemin du fichier de configuration des modèles, avec l'identifiant d'instance de l'application ComfyUI du mainteneur. | `$COMFYUI_MODELES`, expliqué dans le README. |
| `skills/audio/SKILL.md` | Le prénom du mainteneur. | « le mainteneur du jeu ». |
| `skills/cartes/SKILL.md` | Rien de sensible. Les renvois à l'ancien dépôt (privé, absent chez un contributeur) sont annotés. | Note « accessible au mainteneur seulement » et renvoi vers `packages/data/src/cartes.json`. |
| `skills/illustration/SKILL.md` | Deux chemins personnels du Studio, dans le dossier personnel. | `$PLANQUEX_STUDIO`, expliqué dans le README. |
| `skills/tranche/SKILL.md` | L'appel à l'agent `ancien-depot`, non partagé. | « demande au mainteneur (ou à son agent `ancien-depot`) ». |
| `skills/planquex-da/SKILL.md` | Deux mentions du prénom du mainteneur. | « le mainteneur ». |
| `skills/planquex-da/SKILL.md` | Rien de sensible. Ajout d'une note : les chemins sont ceux du dépôt du Studio. | Note en tête, `$PLANQUEX_STUDIO`. |
| `agents/planquex-da.md` | Un chemin personnel du Studio. | `$PLANQUEX_STUDIO/AGENTS.md`. |
| `agents/planquex-da.md` | Une autorisation de génération réelle d'images valable pour le mainteneur seul (elle consomme ses comptes de génération). | « seulement avec l'accord du mainteneur du jeu ». |
| `agents/inspecteur-interface.md` | La mention du téléphone personnel du mainteneur. | « Le téléphone de référence ». |
| `agents/juge-animation.md` | Deux mentions du prénom du mainteneur. | « un humain qui les regarde », « l'humain qui t'a lancé ». |

Les mêmes changements valent pour `.claude/skills/` et `.agents/skills/`, qui sont identiques.

Aucun skill de tiers n'est recopié : ils s'installent en plugins (README, « Plugins à installer »).

## Non repris

| Élément | Raison |
|---|---|
| Skill `deploy` | Déploiement sur le serveur de production du mainteneur : son infrastructure, son accès. |
| Agent `ancien-depot` | Lit l'ancien dépôt, privé et présent seulement chez le mainteneur. |
| Skill du wiki du projet | Dépend d'un outil local du mainteneur, non partagé. |
| Dossier `.orca/` et `orca.yaml` | Kit tiers ([vankhangfet/orca-sdlc-kit](https://github.com/vankhangfet/orca-sdlc-kit), MIT) d'orchestration d'agents, propre à l'outil du mainteneur ; il reste dans le jeu. |
| Hooks et réglages `.claude/settings*.json`, `.claude/hooks/` | Propres à la machine du mainteneur (chemins, permissions) ; ceux du jeu sont dans le dépôt du jeu. |
| Skills de Matt Pocock (`tdd`, `diagnosing-bugs`, `implement`, `revue-pocock`…), `impeccable`, `vercel-react-best-practices` | Skills de tiers : ils s'installent en plugins, avec la commande officielle donnée dans le README, au lieu d'être copiés. |
| `skills-lock.json` | Sert à l'outil d'installation des skills du jeu. |

## Vérifications

- Recherche par motifs (chemins personnels, adresses, noms d'hôtes, comptes, mots liés aux secrets) sur tout le dépôt avant le commit ; chaque occurrence restante est expliquée dans le rapport de préparation.
- Aucun outil de détection de secrets (gitleaks, trufflehog) n'était installé sur la machine de préparation.
