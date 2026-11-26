# planquex-outils

Les skills et les agents qui servent à développer **Planquex** (Le Bureau des Planqués), le jeu de cartes satirique, avec un assistant de code : Claude Code, Codex ou un autre outil qui lit les skills.

Ce dépôt ne contient pas le jeu. Le jeu est dans un dépôt privé (`bureau-des-planques/planquex2`) : demande l'accès au mainteneur. Les skills et agents d'ici se lancent **dans un clone du jeu** : ils citent ses fichiers (`docs/REGLES.md`, `packages/engine`, `pnpm run check`…).

## Contenu

```
.claude/skills/   skills pour Claude Code
.claude/agents/   agents (sous-agents) pour Claude Code
.agents/skills/   les mêmes skills, pour Codex et les autres outils
NETTOYAGE.md      ce qui a été retiré avant publication
```

`.claude/skills/` et `.agents/skills/` contiennent exactement les mêmes fichiers.

## Installer

Dans les commandes, `PLANQUEX_JEU` est le chemin de ton clone du jeu, par exemple :

```sh
export PLANQUEX_JEU=~/code/planquex2
git clone https://github.com/bureau-des-planques/planquex-outils.git
cd planquex-outils
```

Le dépôt du jeu est la source : il contient déjà sept de ces huit skills et quatre de ces cinq agents, dans leur version de travail. Ce dépôt-ci en est une copie nettoyée pour la publication. Il ne contient que les skills et agents écrits pour le jeu ; les skills d'autres auteurs s'installent en plugins (voir « Plugins à installer »).

### Claude Code

Dans ton clone du jeu, n'ajoute que ce qui lui manque, `planquex-da` (skill et agent) : ne recopie pas les autres, tu écraserais les fichiers suivis du jeu et ton arbre ne serait plus propre.

```sh
cp -r .claude/skills/planquex-da "$PLANQUEX_JEU/.claude/skills/"
cp .claude/agents/planquex-da.md "$PLANQUEX_JEU/.claude/agents/"
```

Ces deux fichiers ne sont pas suivis par le jeu : ne les commite pas dans le jeu sans l'accord du mainteneur.

Pour avoir les skills et agents dans tous tes projets, installe-les plutôt au niveau de l'utilisateur :

```sh
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r .claude/skills/. ~/.claude/skills/
cp -r .claude/agents/. ~/.claude/agents/
```

Relance Claude Code. Un skill s'appelle avec `/nom` (par exemple `/verif`), et Claude peut aussi le charger seul quand la tâche correspond. Un agent se demande par son nom : « lance l'agent arbitre sur mon diff ». Quand un skill existe à la fois dans le jeu et chez toi, celui du jeu est la référence.

### Codex et les autres outils

Codex lit les skills du dossier `.agents/skills/` du dépôt ouvert : ceux du jeu y sont déjà. Il ne manque que `planquex-da` :

```sh
cp -r .agents/skills/planquex-da "$PLANQUEX_JEU/.agents/skills/"
```

Pour une installation au niveau de l'utilisateur, le dossier dépend de l'outil et de sa version : vois sa documentation.

Codex ne connaît pas les agents de Claude Code. Les fichiers de `.claude/agents/` sont des consignes en Markdown : donne-les comme consigne à un sous-agent ou à une nouvelle session (« lis `.claude/agents/arbitre.md` et fais ce qu'il dit sur mon diff »).

Avant tout travail, l'outil doit lire `CLAUDE.md` et `AGENTS.md` à la racine du jeu. Ce sont les règles du projet.

### Variables utilisées par certains skills

| Variable | Sert à | Utilisée par |
|---|---|---|
| `PLANQUEX_STUDIO` | Chemin du clone du **Studio**, le dépôt séparé des illustrations (CLI `pqs`, bible de style, gabarits de prompt). Accès sur demande au mainteneur. | `illustration`, `planquex-da` (skill et agent) |
| `COMFYUI_DIR` | Dossier de ton installation de ComfyUI, celui qui contient `main.py`. | `audio` |
| `COMFYUI_MODELES` | Ton fichier `extra_model_paths.yaml` de ComfyUI, qui dit où sont tes modèles. | `audio` |

Sans le Studio ni ComfyUI, ces skills restent utiles : ils donnent les règles de style et de son, et la façon de vérifier un résultat.

### Prérequis du jeu

- Node et **pnpm** (`npm install` est refusé par le jeu), puis `pnpm install` dans le clone.
- `testeur-jeu` utilise le serveur MCP Playwright, en mode headless. `inspecteur-interface` et `juge-animation` lancent Chromium par script (`playwright-core`).
- `equilibre` utilise `pnpm run simulate` ; `juge-animation` utilise `pnpm run filmer`.

## Se servir des outils sur le jeu

Le chemin habituel d'un changement :

1. `/tranche` (ou le skill `implement` du plugin de Matt Pocock, avec une spec) : moteur, tests, écran.
2. `/verif` : `pnpm run check`, puis les agents `arbitre`, `testeur-jeu` et, si une animation a changé, `juge-animation`.
3. `/equilibre` si une règle maison ou des stats de cartes ont bougé.
4. Le skill `code-review` du plugin de Matt Pocock pour relire la branche avant de la proposer (dans le jeu, sa copie s'appelle `revue-pocock`).

Travaille sur ta propre branche, jamais sur `main`. Le mainteneur relit et fusionne.

## Skills du jeu

| Skill | À quoi il sert |
|---|---|
| `accessibilite` | Vérifier et corriger un écran selon WCAG 2.2 AA : contrastes, clavier, ARIA, mouvement réduit. |
| `audio` | Ajouter ou créer un bruitage, une musique ou l'ambiance : module `apps/web/src/audio/`, génération locale, direction artistique sonore. |
| `cartes` | Reprendre, améliorer ou créer une carte : stats, coûts en Café, effets, textes, noms, identifiants. |
| `equilibre` | Mesurer par simulation l'effet d'une règle maison ou d'un changement de cartes, avec un verdict chiffré. |
| `illustration` | Ce qu'on peut toucher, ou pas, quand une illustration de carte est en jeu (elles se font dans le Studio). |
| `planquex-da` | La bible de style des illustrations : trait, interdits, gabarit de prompt, relecture d'une image. |
| `tranche` | Implémenter la prochaine tranche de `docs/PLAN.md` de bout en bout. |
| `verif` | Vérifier que le jeu marche vraiment : typecheck, tests, build, règles, partie jouée dans le navigateur. |

## Plugins à installer

Des skills d'autres auteurs, utiles pour contribuer. Ils ne sont pas recopiés ici : installe-les avec la commande officielle de chaque projet (relevée dans leur README le 26/11/2026). Installés en plugin, ils se mettent à jour seuls ; installés par `npx`, ils se mettent à jour à la main.

| Plugin | Source et licence | Ce qu'il apporte au jeu |
|---|---|---|
| Skills de Matt Pocock | [mattpocock/skills](https://github.com/mattpocock/skills), MIT | `tdd`, `diagnosing-bugs`, `implement`, `code-review`, `codebase-design`, `domain-modeling`, `grilling`, `prototype`, `research`, `handoff`, `writing-for-agents`… |
| Superpowers | [obra/superpowers](https://github.com/obra/superpowers), MIT | Méthodes de travail pour agents de code (plan, tests, débogage, revue). |
| Impeccable | [pbakaus/impeccable](https://github.com/pbakaus/impeccable), Apache-2.0 | Design d'interface : `critique`, `audit`, `polish`, détecteur de défauts d'interface. |
| React best practices de Vercel | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Règles de performance React (`vercel-react-best-practices`). |

### Claude Code

```sh
# Matt Pocock
claude plugin install mattpocock-skills@claude-plugins-official
```

Dans Claude Code :

```text
/plugin install superpowers@claude-plugins-official
/plugin marketplace add pbakaus/impeccable
```

puis ouvre `/plugin` et installe Impeccable.

### Codex

```sh
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

Superpowers : dans Codex, `/plugins`, cherche « superpowers », puis « Install Plugin ».

### Les autres outils

```sh
npx impeccable install                  # à la racine du clone du jeu ; tous les outils
npx skills add vercel-labs/agent-skills # Vercel ; tous les outils
npx skills@latest add mattpocock/skills # Matt Pocock, pour Cursor, OpenCode, pi…
```

Ne mets pas un même projet à la fois en plugin et par `npx skills` pour le même outil : tu aurais chaque skill en double. Le README de chaque projet donne les commandes pour les autres outils.

Dans le jeu, certains skills de Matt Pocock, d'Impeccable et de Vercel existent déjà en copie (`revue-pocock` est le `code-review` de Matt Pocock renommé). Avec le plugin, les deux versions cohabitent : demande au mainteneur laquelle utiliser.

## Agents

| Agent | À quoi il sert |
|---|---|
| `arbitre` | Relit un changement du moteur contre `docs/REGLES.md` et liste chaque écart de règle. Ne modifie rien. |
| `testeur-jeu` | Joue les parcours dans Playwright comme un testeur de l'alpha et rapporte les défauts avec preuves. |
| `inspecteur-interface` | Cherche les défauts d'ergonomie sur de vraies tailles de téléphone : zones mortes, boutons manquants, noms incohérents, interface qui saute. |
| `juge-animation` | Juge une animation ou le reflet des cartes sur un film image par image (`pnpm run filmer`). |
| `planquex-da` | Directeur artistique : prépare les prompts et relit les illustrations selon la bible de style (avec le Studio). |

## Les règles du jeu à respecter

Les règles complètes sont dans `CLAUDE.md`, `AGENTS.md`, `DESIGN.md` et `docs/REGLES.md` du jeu. L'essentiel :

- **Vocabulaire du jeu, sans exception** : Planqué, Entrant, COMEX, Seuil, Stress, craquer, Rebut, Café, Pression, Intervention, Poste, Banc, Rotation… Pas d'anglais de joueur (« tempo », « burst »), et **aucun terme de marque du jeu de référence**, ni dans le code, ni dans les données, ni à l'écran.
- **Ton satirique** : la satire vise les postures, les process et le système. Jamais une personne réelle, une entreprise existante ou un groupe protégé.
- **Bible de style** (skill `planquex-da`) : dessin 2D, contours noirs épais, aplats, visages grotesques et expressifs, proportions exagérées. 100 % original : aucune œuvre existante, aucune marque, aucun texte dans l'image. On exagère l'expression, les yeux ou la posture, jamais des traits liés à l'origine.
- **Son** (skill `audio`) : une blague de bureau, pas un effet de jeu vidéo ; court et sec ; jamais de mélodie existante.
- **Règles** : `docs/REGLES.md` est la seule référence du moteur. Chaque règle maison est un module activable, validé par `/equilibre`.
- **Code** : le moteur est pur (ni React, ni Node, ni `Math.random`) ; aucune règle de jeu dans les composants ; une carte est une donnée, un effet est une entrée de la table d'effets, avec son test.
- **Illustrations** : ne touche ni aux champs `nom`, `poste` et `image` de `packages/data/src/cartes.json`, ni aux dossiers d'illustrations : le Studio y travaille.
- **Fichiers `.env`** : jamais lus, jamais copiés, jamais commités.
- **Avant de proposer un travail** : `pnpm run check` doit passer.
- Langue : français.

## Licence

Le contenu de ce dépôt (skills du jeu, `planquex-da`, agents, ce README) est sous licence MIT : voir `LICENSE`. Les plugins de tiers gardent leur propre licence.
