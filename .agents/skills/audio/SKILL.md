---
name: audio
description: Guide pour l'intégration et la création des bruitages et ambiances sonores de Planquex (combat, Arrivage, interface, factions). Module apps/web/src/audio/, génération locale avec ComfyUI (Stable Audio 3, ACE-Step) et scripts/sons/.
argument-hint: "[action, événement ou faction à sonoriser]"
---

# Skill Audio

Sujet : $ARGUMENTS

## Cadre

- **Philosophie** : bruitages organiques de bureau et de bureaucratie (clavier, tasse posée, agrafeuse, soupir, téléphone, chaise qui craque, papier, enveloppe déchirée). Voir la direction artistique plus bas.
- **Implémentation** (`apps/web/src/audio/`) : socle Web Audio (`contexte.ts`, bus `sons`, `musique` et `ambiance`) ; bruitages (`bruitages.ts`, une recette synthétisée par son) ; musique (`musique.ts`) ; ambiance du plateau (`ambiance.ts`) ; fichiers (`fichiers.ts`). Un son ou une piste déclaré dans `FICHIERS_BRUITAGES` / `FICHIERS_MUSIQUES` se joue depuis son fichier dès qu'il est chargé ; sinon, ou si le fichier manque, la recette synthétisée sert de repli.
- **Musique en fichiers** : chaque piste (bureau, combat, Arrivage) est une boucle sans couture, coupée sur un nombre entier de mesures (voir plus bas) ; en combat la tension ouvre un filtre passe-bas (étouffé au calme, brillant quand ça chauffe).
- **Ambiance du plateau** (24/11/2026) : un fond de bureau discret pendant le combat (ventilation, clavier derrière la cloison), en solo comme en PvP. C'est une couche à part, pas une piste : elle joue **avec** la musique de combat, sur son bus et avec son réglage (Réglages → Son → Ambiance, coupée ou réglée seule). `App.tsx` l'allume quand la piste de l'écran est `combat` (`ambiancePlateau`). Fichier `public/son/ambiance/plateau.mp3` déclaré dans `FICHIER_AMBIANCE` ; tant qu'il n'est pas chargé, ou s'il manque, un souffle synthétisé le remplace (`composerSouffle`). Niveau (mesuré, réglages par défaut) : le fond quinze décibels sous la musique de combat, sa touche de clavier la plus forte quatorze décibels sous la crête d'un bruitage — un clavier lointain ne doit jamais se prendre pour le clic d'un bouton. Pas de grave (il ronfle sous la musique étouffée du combat calme et un téléphone ne le rend pas), pas de bruit isolé (il se remarquerait à chaque tour de boucle).
- **Chaque annonce a son bruit** : `sons.test.ts` joue quarante vraies parties et échoue si une annonce du moteur reste muette sans être mon propre geste (déjà sonné au toucher) ni dans `ANNONCES_MUETTES` (muette exprès, avec sa raison). Un nouveau fait annoncé = une entrée dans `SON_INFO`, de préférence un son existant.
- **Faits sans annonce** : un fait du moteur qu'aucune annonce ne porte (le café produit par la Machine au début du tour) sort son bruit par `sonsDesFaits(faits)` (`combat/sons.ts`), appelé par le plateau avec les faits de la dernière action (magasin solo et `EtatPvp.faits`). Ne pas y remettre un fait qui a déjà son annonce : il sonnerait deux fois (`sons.test.ts` joue une vraie partie et vérifie qu'un café produit ne fait sonner le gargouillis qu'une fois, et qu'une Machine déjà vide ensuite ne sonne pas).
- **Fichiers déclarés** : `fichiers.test.ts` vérifie que chaque nom de `FICHIERS_BRUITAGES` a bien son WAV dans `apps/web/public/son/bruitages/` ; un nom déclaré sans fichier retombe silencieusement sur la recette synthétisée.
- **Accessibilité** : bruitages, musique et ambiance se coupent et se règlent séparément (Réglages → Son) ; un réglage enregistré avant l'ambiance la fait suivre la musique (coupée avec elle) ; le Banc d’écoute (♫ → Banc d’écoute) fait entendre chaque son à l'échelle du jeu.

## Générer des sons (en local, sur GPU)

Outil : **ComfyUI**, installé chez toi. Dans la suite, `$COMFYUI_DIR` est le dossier de ton installation (celui qui contient `main.py`) et `$COMFYUI_MODELES` le fichier `extra_model_paths.yaml` qui indique où sont tes modèles (voir le README de ce dépôt).
- Bruitages : **Stable Audio 3 small SFX** (≈ 1 s par son). Licence Stability Community (gratuite sous 1 M$ de revenu annuel).
- Musique : **Stable Audio 3 small music** (choisi pour la v1) ou **ACE-Step 1.5 turbo** (Apache 2.0).

0. Les scripts Python (`preparer.py`, `verifier-boucles.py`) demandent numpy et soundfile, absents du Python du système : `uv run --with numpy --with soundfile python scripts/sons/…`.
1. Lancer ComfyUI sans fenêtre :
   `cd "$COMFYUI_DIR" && <python de ton environnement ComfyUI> main.py --listen 127.0.0.1 --port 8188 --extra-model-paths-config "$COMFYUI_MODELES" --output-directory <dossier> --disable-auto-launch`
   Si le démarrage tombe sur `ModuleNotFoundError: comfy_aimdo.storage` (vu le 24/11 : le code de ComfyUI est plus récent que son environnement), ne pas toucher à l'installation : poser les deux paquets attendus par `requirements.txt` dans un dossier à part (`uv pip install --python <python de ton environnement ComfyUI> --target <dossier> --no-deps comfy-aimdo==0.6.0 comfy-kitchen==0.2.41`) et lancer avec `PYTHONPATH=<dossier>`.
2. **Prompt en anglais**, décrivant la matière, le geste et la pièce (« a heavy rubber stamp slammed on a wooden desk, short reverb of an empty office »). Pas de nom de marque, pas de musique existante.
3. Générer trois variantes (graines 1, 2, 3) : `python3 scripts/sons/generer.py lot.json`, où `lot.json` est une liste de `{kind: "sfx" | "music" | "ace", name, prompt, seconds, seed}` (+ `bpm`, `key` pour `ace`).
4. Faire écouter les variantes au mainteneur du jeu à côté de la version synthétisée ; il choisit.
5. Préparer le fichier retenu : `python3 scripts/sons/preparer.py bruitage <source> <nom>` (mono, silences retirés, sonie calée sur les sons synthétisés) ou `python3 scripts/sons/preparer.py musique <source> <piste> [marge]` (boucle sans couture en MP3, coupée sur un nombre entier de mesures ; reporter la durée de boucle affichée dans `FICHIERS_MUSIQUES`).
   Ambiance : `python3 scripts/sons/preparer.py ambiance <source> plateau` (mono, grave retiré sous 130 à 220 Hz, raies adoucies, crêtes arrondies, boucle par fondu enchaîné sans chercher de mesure ; reporter la durée affichée dans `FICHIER_AMBIANCE`).
6. Déclarer le nom dans `FICHIERS_BRUITAGES` ou `FICHIERS_MUSIQUES` (`fichiers.ts`).
7. `pnpm run check`, puis écouter dans le jeu.

`scripts/exporter-bruitages.mts [nom…]` rend les recettes synthétisées en WAV (pour comparer) ; attention, il écrit dans `apps/web/public/son/bruitages/` et écrase un fichier du même nom.

## Boucles musicales : calage sur les mesures

Une boucle qui ne tombe pas sur une mesure entière décale le rythme à chaque raccord : le thème repart un temps trop tôt ou trop tard. `preparer.py musique` le mesure et coupe juste :

1. **Tempo** : enveloppe d'énergie par fenêtres de 1024 échantillons (pas de 256), autocorrélation, peigne sur 1 à 4 temps, affinage sur les pics lointains (jusqu'à 40 temps), puis médiane. Un prior autour de 120 BPM évite de prendre une mesure pour un temps.
2. **Temps fort** : grille des temps au pas de 2 ms, poids = attaques + énergie grave (passe-bas), puis la mesure sur quatre la plus lourde. La source est tournée pour commencer sur ce temps fort.
3. **Coupe** : le plus grand nombre entier de mesures qui laisse `FONDU_BOUCLE` (2 s) après la coupe ; fondu enchaîné de ces 2 s, puis marge de 0,1 s de chaque côté (le lecteur boucle sur `[MARGE_MUSIQUE, MARGE_MUSIQUE + boucle]`, voir `music.ts`).
4. **Reporter** la durée affichée dans `FICHIERS_MUSIQUES` (`fichiers.ts`), sans les marges.
5. **Vérifier** : `python3 scripts/sons/verifier-boucles.py` relit la durée déclarée dans `fichiers.ts`, refait la mesure de tempo de `preparer.py` et contrôle quatre choses par piste : fichier = boucle + 2 × 0,1 s de marge, nombre entier de mesures, saut d'échantillon au rebouclage (comparé à la distribution `|diff|` de la piste, pas à son RMS), et temps fort en tête. Sortie verte = rien à recaler.

Retravailler un MP3 déjà préparé : `python3 scripts/sons/preparer.py musique <source> <piste> 0.1` retire d'abord les deux marges de 0,1 s du fichier, sinon elles compteraient comme du son à boucler. Sans 3e argument, la source est prise en entier (rendu ComfyUI brut).

Mesures du 14/11/2026 (sources ComfyUI d'origine introuvables : tempo relevé sur les MP3 livrés),
revérifiées le 16/11/2026 avec `verifier-boucles.py` — mêmes tempos, durées déclarées justes :

| Piste | Tempo | Mesure (4/4) | Boucle | Mesures | Fichier | Écart au raccord | Avant |
|---|---|---|---|---|---|---|---|
| Bureau | 96 BPM | 2,499 s | 35,002 s | 14,01 | 35,202 s | 12,6 ms | 38,124 s (15,25 mesures) |
| Combat | 115 BPM | 2,087 s | 35,480 s | 17,00 | 35,680 s | 0,6 ms | 38,124 s (18,27 mesures) |
| Arrivage | 144 BPM | 1,667 s | 35,007 s | 21,00 | 35,207 s | 1,8 ms | 38,124 s (22,87 mesures) |

Au rebouclage, le saut d'échantillon reste dans la distribution ordinaire des écarts voisins (79e à
88e centile) et la boucle repart sur un temps fort (96,8e à 99,6e centile des phases) : le raccord ne
claque pas. L'écart du Bureau (12,6 ms sur 14 mesures) est l'incertitude du tempo relevé, pas une
coupe ratée.

Le raccord s'écoute avant/après en enchaînant les 3 dernières secondes de la boucle à ses 3 premières
(exemples datés : `docs/etudes/son/t9/raccords/`).

## Ambiance du plateau : générer et vérifier

- Modèle **SFX**, 30 s, un prompt de texture et non d'évènement. Les prompts « room tone » sortent presque tout sous 150 Hz (inaudible au téléphone) ; celui qui marche nomme ce qui s'entend : `distant computer keyboard typing and soft mouse clicks in a quiet open-plan office, gentle air conditioner hiss, occasional paper rustle, crisp and airy, no voices, no music`.
- Choisir sans écouter, sur des mesures : des touches réparties sur toute la boucle (pas de trou de plus de 2 s, pas de coup isolé plus fort que les autres), pas de coup sourd dans le grave, pas de sifflement tenu (une raie qui dure frotte avec la musique).
- `python3 scripts/sons/verifier-boucles.py ambiance` contrôle la boucle livrée : durée déclarée, raccord, niveau (−27 dB RMS), crêtes, grave sous 150 Hz, régularité par quart de seconde.
- Variantes et note d'écoute du 24/11 : `docs/etudes/son/ambiance-24-11/` (graine 5 en place ; graines 2 et 7 à côté). Banc d'écoute → « Ambiance du plateau » pour l'entendre hors combat.

## Direction artistique (13/11/2026)

Le son est une **blague de bureau**, pas un effet de jeu vidéo. Chaque bruitage doit pouvoir se décrire par une scène de bureau reconnaissable, et la chute vise **le système et les postures** (process, réunionite, jargon, fausse bienveillance, hiérarchie), jamais une personne réelle, une entreprise existante ou un groupe.

Principes :
- **Le sérieux appliqué au dérisoire** : un geste minuscule sonne comme une cérémonie (un café attaché = tasse posée avec une solennité de signature de contrat ; une Intervention = coup de tampon officiel suivi d'un « ding » de validation).
- **Le gadget qui rate** : les sons du « progrès » d'entreprise sont légèrement ratés (notification qui bégaie, jingle qui finit sur une fausse note, larsen du mégaphone).
- **L'euphémisme sonore** : la violence est toujours dégonflée — un craquage n'est pas une explosion mais une chaise de bureau qui cède, un soupir, une agrafeuse vide qui claque dans le vide.
- **Court et sec** : la chute tient en moins d'une seconde ; jamais de son qui « dure » pour faire rire.

Par famille de Pression (`combat/familles.ts`, légende entre guillemets) :
| Famille | Factions | Scène | Son |
|---|---|---|---|
| tampon | Direction, RH | « Visé, tamponné. » | coup de tampon lourd et définitif, léger écho de bureau vide (la décision est prise, inutile de discuter) |
| paperasse | Management, Amélioration continue | « Pièces jointes : 47. » | liasse qu'on fait tomber sur un bureau, puis feuilles qui glissent une à une (ça n'en finit pas) |
| mégaphone | Syndicat, Atelier | « Prise de parole. » | « clac » de mise sous tension + larsen bref, la prise de parole s'étouffe aussitôt |
| notification | Support, Intérim | « Ticket réouvert. » | jingle de notification inventé, deux notes, la seconde un poil fausse ; répété vite, il agace |
| bienveillance | QVT, SSE | « C'est pour ton bien. » | carillon mièvre trop doux, comme un bol tibétain de salle de pause, qui appuie un peu trop |

Moments clés :
- **Stress reçu** : soupir ou grincement de chaise, plus appuyé selon le montant.
- **Craquage** : la chaise cède (craquement + chute molle), puis un silence d'une fraction de seconde.
- **Intervention marquée** : tampon « VALIDÉ » + petit « ding » de photocopieuse.
- **Relève / Rotation** : roulettes de chaise de bureau qui glissent.
- **Café** : tasse posée sur le bureau ; la Machine à café = gargouillis bref (fichier `machineCafe.wav`, graine 1 du 16/11 : la Machine tousse, trois gouffres d'eau, un filet dans le gobelet).
- **Début de tour** : bip de badgeuse.
- **Victoire** : mini-fanfare de pot de départ (deux notes de kazoo/cuivre synthétique, pas une fanfare épique) ; **défaite** : « tûûût » de fin d'appel, ou soupir collectif.
- **Arrivage** : enveloppe interne déchirée ; révélation rare = applaudissements polis de séminaire, plus fournis selon la rareté (à l'essai : un clap ; Distingué et au-delà : salve + « ding »).
- **Comité** : post-it collé (scotch qui se décolle à moitié), vote = clic de stylo bille.

Ambiance du plateau : **l'open space qui tourne tout seul** — la ventilation, quelqu'un qui tape encore derrière la cloison. Aucune voix, aucun évènement qui raconte quelque chose : c'est le bureau quand personne ne regarde.

Musique : **musique d'attente d'entreprise inventée** (« votre appel est important pour nous »), kitsch, mid-tempo, harmonie lisse avec une note qui « dérape » de temps en temps ; en combat, la même gaieté forcée sous tension (une basse insistante, un hi-hat de tableur). Jamais de mélodie existante, même pastichée de près.
