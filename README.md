# BLACK

**Un assistant IA de bureau qui écoute, parle, se souvient et agit sur la machine, avec la reconnaissance et la synthèse vocales exécutées en local sur le GPU.**

![Electron](https://img.shields.io/badge/Electron-34-47848F?logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-voice%20server-009688?logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.8%20cu128-EE4C2C?logo=pytorch&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-GPU-2496ED?logo=docker&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-CLI-D97757)
![Tests](https://img.shields.io/badge/tests-84%20vitest-6E9F18)
![Code](https://img.shields.io/badge/code-priv%C3%A9-lightgrey)
![Statut](https://img.shields.io/badge/statut-utilis%C3%A9%20au%20quotidien-brightgreen)

> Anciennement « Stitch ». Ce dépôt est une **vitrine** : il présente le projet, son architecture et ses choix techniques. Le code source reste privé. Textes à jour sur le code du 14 novembre 2026 (commit `1948e43`).

---

## En bref

- **Un vrai assistant vocal sur un poste Windows** : mot d'éveil, dictée avec aperçu en direct, réponse parlée qui démarre dès la première phrase générée, interruption à la voix.
- **Le CLI Claude Code sert de moteur de raisonnement**, piloté comme un sous-processus persistant en NDJSON (`stream-json`), avec un canal d'autorisation interactif branché sur l'interface. L'application n'appelle aucune API directement.
- **Toute la partie audio reste sur la machine**, dans **deux conteneurs Docker GPU** exposés uniquement sur `127.0.0.1` (31 octobre 2026) : l'écoute (`black-stt`, faster-whisper, port 8761) et la synthèse (`black-voice`, Qwen3-TTS en streaming avec voix clonée, port 8760). Chacun démarre **à la demande** et s'arrête après 15 minutes sans requête ; la dictée ne lance que l'écoute.
- **La mémoire, c'est Ciel**, la base de connaissances voisine : à chaque message, Ciel fournit les souvenirs, la fiche du projet et les passages de documentation et de code pertinents, avec leurs sources, dans un budget de 2,5 s. Depuis le 7 novembre 2026, BLACK n'a plus de mémoire locale.
- **Des « mains »** : 21 outils MCP maison (projets locaux, rappels vocaux, capture d'écran, graphe de code, mémoire, contrôle à distance, avancement des sessions), plus les serveurs MCP de Ciel, de Radar et de publications-agent, et un graphe de code de tous les projets du poste.
- **Un poste de pilotage des sessions Claude Code** : toutes les sessions de la machine, rangées par projet dans un seul arbre ; suivi en direct depuis les journaux du CLI (sans hook), reprise dans BLACK ou retour au terminal, 2 à 4 sessions côte à côte, sous-agents et leur avancement, vue d'ensemble des tokens et des limites, questions de Claude sous forme de formulaire à choix.
- **Ce qui vient des autres projets arrive dans BLACK** : sujets « à la une » de Radar et publications préparées par publications-agent en popups, notifications Windows qui restent à l'écran jusqu'à ce qu'on les ferme, schémas, graphiques, images et pages HTML affichés dans la discussion.
- **Tenu par 84 tests automatisés** (vitest, 16 fichiers, tous verts au relevé du 10 décembre 2026 sur le commit `1948e43`), sans réseau ni carte graphique.

<a href="assets/demo.mp4"><img src="assets/demo.gif" alt="Aperçu de la démo" width="760"></a>

*Aperçu animé du film (35,5 s). **[Vidéo en qualité HD](assets/demo.mp4)**, effets sonores sans musique. Film black-motion du 21 octobre 2026 : nouvelle interface, sessions, questions à choix. Images : interface réelle (renderer du dépôt) alimentée par des données de démonstration ; le passage voix est accéléré ×1,6. Le film date d'avant l'onglet « connaissance », la voix à la demande et la mémoire par Ciel (montrés par les captures du 25 octobre plus bas), et d'avant les ajouts de novembre décrits dans ce document.*

---

## Fonctionnalités clés

### Sessions : toutes les sessions Claude Code au même endroit
Plusieurs sessions Claude Code tournent en parallèle sur le poste, une par projet, plus une session « manager » à la racine de `work/`. BLACK les rassemble dans la barre de gauche, devenue l'**arbre projets → sessions** et la seule navigation de l'application : BLACK (le chef) en haut, puis `work` (le manager), puis les projets épinglés et ceux qui ont une session vivante ; `lab/` et `archives/` repliés en bas.

- **Lecture des journaux, sans hook** : Claude Code écrit déjà chaque session dans un fichier JSONL. BLACK les lit en lecture seule, par blocs, et ne relit que les lignes ajoutées (toutes les 2 s quand la vue est ouverte, toutes les 30 s sinon). Titre, récap, projet (relié au MANIFEST), modèle, branche, outils appelés, sous-agents et tokens en sortent.
- **États** : active (activité depuis moins de 2 min, ou outil sans résultat), en attente de toi (fin de tour depuis moins de 30 min), inactive. Alertes en notification : session bloquée sur un outil depuis plus de 5 min, limite de 5 h au-delà de 80 %.
- **Zone principale pilotée par la sélection** : le fil d'une session pilotée par BLACK, le **suivi** en lecture seule d'une session ouverte dans un terminal (récap, tokens par heure, frise des sous-agents, derniers outils), ou la **fiche d'un projet** (ligne du MANIFEST, état git, tickets et jalons GitHub, sessions).
- **Un seul pilote à la fois** : « piloter dans BLACK » reprend la session avec tout son historique (`--resume`), « rendre au terminal » ouvre un `cmd` sur la même session. Une session de projet pilotée par BLACK tourne dans le dossier du projet avec ses propres outils et sa mémoire, comme dans un terminal, sans les outils de BLACK.
- **Côte à côte** : Ctrl+clic (ou le bouton grille) affiche 2 à 4 sessions en même temps.
- **Sous-agents** : sous leur session dans l'arbre (état, mini-barre d'avancement, durée), en satellites dans la constellation, et dans un **panneau Agents** (modèle, effort, avancement, remplissage du contexte, coût estimé aux prix publics de l'API, dernier outil). L'avancement vient de deux outils, `progress` et `step`, que les agents de BLACK appellent eux-mêmes.
- **Éteindre une session** : le process Claude s'arrête (arbre de process compris), la discussion est estompée et ne compte plus comme active ; rien n'est supprimé, un message la rallume.
- **Vue d'ensemble** : sessions actives, sous-agents, tokens depuis minuit et sur 24 h ou 7 jours, relecture du cache à part, limites de 5 h et de la semaine, constellation animée des projets et de leurs sessions, tokens par projet. Pas de dollars : des tokens et des pourcentages.
- **Délégation et MANIFEST** : « Black, dis à Radar de… » envoie le message à la session du projet (lancée ou reprise au besoin) ; `/manifest_update` relève l'état de chaque projet (git, dernière session, tickets ouverts et jalons GitHub lus par `gh`) et propose les lignes du tableau de bord, que l'on valide une à une avant une écriture atomique.

**Défi résolu** : certains journaux font de 100 à 220 Mo et un projet lance des milliers de sessions automatiques (3 497 sessions en 7 jours, 1,2 Go, relevé du 20 octobre). Lecture incrémentale, lignes inutiles écartées sans être analysées, sessions automatiques regroupées sur une ligne dépliable : 24 h de journaux lues en ~9 s (9 Mo de mémoire), 7 jours en ~23 s (23 Mo). Un ménage supprime les journaux automatiques de plus de 6 jours, jamais une session ouverte à la main ni une discussion de BLACK.

### Onglet « connaissance » : la constellation de Ciel
Troisième onglet (`Ctrl`+`3`), il affiche la base de connaissances de **Ciel**, un projet voisin qui indexe la documentation, le code et la mémoire de tous les projets du poste. La vue est une constellation : chaque **projet est une planète** (son nuage de points), chaque **technologie partagée un astéroïde**, les liens (connaît, pilote, sert, consomme, reprend de, utilise) sont des courants, et les faits extraits par un LLM et encore à valider sont signalés. Au-dessus : indicateurs (projets, nœuds, arêtes, souvenirs, faits à valider, écarts, dernière extraction), calques mémoire / projets / code, filtres, recherche d'un nœud ou question en langage naturel, recherche de chemin entre deux nœuds. La fiche d'un nœud, ouverte depuis la recherche ou la constellation, donne ses attributs, ses sources et ses voisins ; une source citée s'ouvre à la bonne ligne dans VS Code.
- **Le renderer ne fait aucune requête réseau** : les requêtes JSON et le flux d'événements (SSE) de Ciel passent par le process principal, en IPC. Aucun CORS à ouvrir chez Ciel, aucune règle CSP à élargir ; le chemin demandé ne peut pas changer d'hôte.
- **Ciel arrêté ou partiel** : un bouton le lance, un bandeau dit quand ses embeddings ou son reclasseur manquent, et la vue revient d'elle-même quand il répond.
- **Allégée pour rester fluide** : 60 images par seconde pendant une interaction et 1,5 s après, 20 au repos, 8 en mode « calme » ; résolution plafonnée à 1,5 ; budget de 600 particules par image pour les courants.

**Défi résolu** : afficher un graphe dense de nœuds animés dans un onglet de plus sans alourdir toute l'application. Les animations des vues cachées (`visibility: hidden` ou `opacity: 0`, que l'`IntersectionObserver` ne voit pas) sont mises en pause par un contrôle de visibilité du style (`checkVisibility`) : plus de rendu en arrière-plan pour les onglets non affichés.

### Mémoire et contexte : Ciel
Le contexte joint à chaque message (souvenirs, fiche du projet, faits, passages de documentation et de code, anciens échanges, chacun avec sa source) est demandé à Ciel, y compris dans les sessions de projet ; le profil du prompt système aussi (le dernier reçu est gardé pour les démarrages où Ciel ne répond pas encore). Les outils `memory_*` et la relecture automatique écrivent directement dans Ciel. Le voyant **CIEL** du panneau de droite dit où l'on en est : vert (Ciel répond), orange (Ciel dégradé), gris (Ciel hors service : les messages partent sans contexte).

**Défi résolu** : ne pas faire attendre l'utilisateur derrière un service voisin. Le contexte a un budget de 2,5 s : Ciel bloqué ne retient le message que 2,5 s, Ciel arrêté pas du tout (deux cas tenus par des tests). Du 25 octobre au 7 novembre, une mémoire locale tenue en double servait de repli ; elle a été retirée parce que ce miroir, resynchronisé toutes les 5 minutes, ne servait plus.

### Voix à la demande, en deux conteneurs
L'écoute (faster-whisper pour la dictée et le mot d'éveil) et la synthèse (Qwen3-TTS) sont deux serveurs séparés depuis le 31 octobre 2026. En mode **à la demande** (défaut ; *Réglages → Voix → Démarrage de la voix*, l'ancien comportement reste disponible sous « Toujours »), ni Docker Desktop ni les conteneurs ne sont lancés au démarrage de BLACK. L'écoute démarre au premier usage du micro (`Ctrl`+`M`, bouton micro) ; la synthèse seulement quand BLACK doit parler, ou **par Tiktoker**, qui s'en sert pour ses rendus. Chaque conteneur s'arrête après **15 minutes sans requête**, l'activité étant celle du serveur lui-même (champ `inactif_s` de son `/health`) : l'usage par un autre programme compte aussi. Un interrupteur **« BLACK parle »** met les réponses en texte seulement ; la synthèse est alors rendue au bout de 2 minutes sans requête. Un bouton « couper la voix » arrête les conteneurs à la main. Le mot d'éveil ne fonctionne qu'écoute démarrée.

**Défi résolu** : ne pas arrêter une voix qu'un autre programme utilise, et ne pas occuper la carte graphique avec Qwen3-TTS pour une simple dictée. BLACK surveille l'inactivité de chaque serveur, pas ses propres appels.

### Radar, Publications et notifications
- **Radar « à la une »** : BLACK réveille Radar (projet de veille voisin, en usage ponctuel) aux heures de veille, lance la collecte avec ses analyses et suit le job ; les sujets marquants arrivent en **popup** (ouvrir, vu, plus tard), jamais à la voix, avec relances des non lus et rien pendant les heures calmes.
- **Publications** : les posts LinkedIn préparés par publications-agent (jamais publiés par BLACK) sont lus toutes les 10 minutes quand son service répond ; une publication à relire ou bloquée ouvre une popup.
- **Point du jour et brainstorm** : le point du jour (parlé si « BLACK parle » est actif) reprend la veille de Radar depuis le point précédent ; un brainstorm, à l'heure réglée, part des nouvelles captées pour enrichir le fichier d'idées.
- **Notifications Windows** qui restent à l'écran jusqu'à ce qu'on les ferme, et dont le clic ouvre la bonne vue de BLACK, même longtemps après (adresses `black://`).

### Visuels dans la discussion
Claude peut répondre avec un schéma Mermaid, un graphique (bloc `chart`, rendu par Recharts), une page HTML ou une image du disque, affichés dans le fil aux couleurs du mode en cours. Les pages HTML sont servies dans un cadre isolé (`sandbox`), sans réseau ni même origine ; les images passent par un schéma dédié qui n'accepte que des images d'un disque local, jamais un partage réseau.

### Lancer un projet : choix des services, dépendances, gardien
- **Fenêtre de choix des services** : le bouton de lancement d'un projet qui a plusieurs services (Radar, Tiktoker…) ouvre une fenêtre avec, par service, son port et son état (arrêté, démarre, en marche, en erreur), une case cochée par défaut, les raccourcis « tout », « back seul », « front seul » et « Lancer la sélection ». Demandé à la voix ou par écrit, le lancement ne passe pas par la fenêtre (« lance le back de Radar » ne démarre que le back).
- **Dépendances** : un service attend que sa base Docker soit prête avant de démarrer (Ciel, Radar), et peut lancer d'abord les services d'un autre projet, sous condition d'une valeur de son `.env` (Tiktoker lance VITA quand une famille y est basculée).
- **Gardien** : Ciel, dont BLACK et les sessions dépendent, est vérifié chaque minute et relancé s'il tombe, jamais s'il a été arrêté à la main.
- **Redémarrer la session** : un bouton relance le processus Claude de la discussion en reprenant la session (`--resume`), sans rien perdre. Quand la reprise d'une discussion rendue au terminal est refusée parce que son journal a bougé il y a moins de 2 minutes, **« reprendre quand même »** reprend la session et renvoie le dernier message.

### Capture d'écran sans clignotement
BLACK ne se cache plus pour se capturer : la fenêtre est exclue de la capture par la protection d'affichage de Windows (`WDA_EXCLUDEFROMCAPTURE`, Windows 10 2004 et plus) le temps de la prise, puis la protection est levée. Avant, la fenêtre était masquée pendant 250 ms puis réaffichée, d'où un fondu visible.

### Questions de Claude en formulaire
Quand Claude pose une question à choix (`AskUserQuestion`), BLACK l'affiche comme un formulaire : options avec leur description, choix multiples si besoin, champ « autre réponse », puis « répondre ». Les réponses repartent au CLI, question par question. Une question ou une autorisation encore sans réponse est réaffichée quand on revient sur la discussion (ou dans la grille), et un message écrit pendant l'attente y répond au lieu d'interrompre Claude.

**Défi résolu** : la question arrivait comme une demande d'autorisation ordinaire, et le bouton « envoyer », devenu « interrompre » au même endroit, coupait la session au moindre double-clic. « Interrompre » n'agit plus qu'1,2 s après son apparition.

### Conversation vocale en flux
Black commence à parler **avant que la réponse ne soit terminée**. Les fragments de texte du modèle passent dans un segmenteur de phrases incrémental ; chaque phrase complète part en synthèse pendant que la suivante s'écrit, et le serveur renvoie du PCM au fil de la génération. Un trait `---` seul sur sa ligne arrête la lecture pour le reste du message : BLACK dit le court avant, écrit le détail après.

**Défi résolu** : découper du texte qui arrive token par token sans couper sur `3.5`, `M.` ou `etc.`, ne jamais lire un bloc de code, et enchaîner les morceaux audio sans trou (deux boucles indépendantes, synthèse et lecture, la phrase n+1 se fabrique pendant que la phrase n est lue).

### Ce qui s'affiche et ce qui se prononce
L'écran reçoit le markdown rendu ; la voix reçoit un texte nettoyé : titres, emphase, tableaux, liens et emoji retirés, symboles dits en toutes lettres, abréviations développées, `2.8.0` lu « 2 point 8 point 0 ».

**Défi résolu** : mesuré par aller-retour synthèse puis transcription, le markdown brut était lu littéralement (« dièse dièse… ») et les `**` corrompaient la phrase entière.

### Mot d'éveil sans modèle dédié
Un second flux micro à 16 kHz est découpé en énoncés par énergie (seuil adaptatif, pré-roll, fin après 700 ms de silence, 10 s maximum), puis transcrit par le Whisper déjà chargé, avec des *hotwords*. Dire « Black » coupe la parole et l'action en cours ; « Black, … » envoie une commande, y compris pendant une réponse.

**Défi résolu** : filtrer les hallucinations de Whisper sur le bruit (génériques de sous-titres, boucles de mots répétés) qui, sans garde-fou, partaient au modèle comme de vraies commandes.

### Voix clonée, stable d'une phrase à l'autre
Qwen3-TTS 1.7B (fork streaming, `torch.compile` et CUDA graphs) clone un échantillon préparé automatiquement : séparation voix/musique (Demucs), sélection des phrases les plus nettes par Whisper, normalisation.

**Défi résolu** : le timbre dérivait d'une phrase à l'autre. Graine fixe, échantillonnage resserré sur le prédicteur de codes et **contrôle qualité en ligne** : le début de chaque phrase est comparé à la voix de référence par l'encodeur de locuteur avant d'être joué, et régénéré s'il s'en écarte.

### Graphe de code des projets locaux
Les projets du poste sont indexés en graphe (fichiers, fonctions, composants, imports, appels, rendus JSX), avec une recherche hybride (BM25 et vecteurs BGE-M3, fusion RRF), exposé à l'agent par des outils `code_*`. Ciel importe cet index en lecture seule : les vecteurs ne sont calculés qu'une fois. Mesuré fin septembre 2026 : 14 projets, environ 1 150 fichiers, 6 700 symboles et 21 000 arêtes, premier index en ~2 min, passe incrémentale de 0,1 à 0,2 s par projet.

**Défi résolu** : trouver la bonne zone de code sans faire lire des fichiers entiers à l'agent, avec un parseur Python ligne à ligne vérifié contre `ast` sur plus de 2 100 définitions (0 écart). Depuis le 7 novembre, une empreinte par projet évite de relire ou de réécrire un index inchangé au démarrage (avant, tous les index étaient rechargés puis réécrits, et Ciel réimportait tout le code) ; un index sans recherche depuis 15 minutes est retiré de la mémoire et relu du disque à la demande suivante.

### Autorisations dans l'interface
Chaque action sensible apparaît comme une carte (autoriser, toujours autoriser, tout ce serveur MCP, refuser) et le CLI **attend vraiment** la réponse. Lire l'agenda ou les mails ne demande rien ; envoyer un mail ou supprimer un événement passe toujours par une carte.

**Défi résolu** : en mode non interactif, le CLI refuse seul et ne le signale qu'après coup. Black active un canal de contrôle sur stdio (`--permission-prompt-tool stdio` et une poignée de main `initialize`) pour recevoir les demandes et y répondre.

### Tenue de la fenêtre
- **Rendu mort, fenêtre rechargée** : quand le processus de rendu meurt (mémoire saturée, plantage), la fenêtre restait vide dans la barre des tâches. Elle est maintenant rechargée, trois fois en cinq minutes au plus, avec la raison et l'heure notées dans un journal.
- **Fuite de mémoire du rendu** : en développement, React enregistre une mesure de performance à chaque rendu ; elles s'accumulaient sans limite (9 millions en deux heures, 9 Go, jusqu'à la mort du rendu, relevé du 11 novembre 2026). Elles sont vidées toutes les 30 s.
- **Charge au repos** : les animations ne sollicitent plus le navigateur à la fréquence de l'écran (orbe à 30 images/s, 60 quand la voix l'anime, courbes à 15, quatre réveils par seconde quand elles sont cachées) ; le relevé du système (toutes les 3 s) ne prévient que les blocs qui l'affichent et ne tourne pas fenêtre masquée ; un relevé inchangé ne fait plus recalculer l'interface. Relevé du 13 novembre 2026, en développement (fenêtre 3073×1657, écran à 136 Hz) : le rendu tient au repos autour de 600 Mo et d'un quart de cœur.

### Assistant du quotidien
- **Point du jour** à la première ouverture : veille de Radar, agenda, mails importants, état de la machine, priorité du moment.
- **Rappels vocaux** locaux, en plus des événements créés dans l'agenda via les connecteurs claude.ai.
- **Pilotage des projets locaux** (12 projets déclarés au 10 décembre 2026) : lancer, arrêter et ouvrir un projet depuis l'arbre ; les services lancés écrivent dans leur propre journal et survivent à un arrêt brutal de BLACK ; un front dont le port est ouvert mais qui ne répond plus est signalé « figé » ; sur un port partagé, seul le service qui le tient vraiment est affiché en ligne ; « Ouvrir » envoie au navigateur l'interface du projet, pas son API.
- **Nouveau projet depuis BLACK** (bouton ou « Black, crée un projet… ») : dossier, README, PROJECT, TODO, dépôt git local, ligne ajoutée au MANIFEST, puis une session ouverte dans le dossier.
- **Vision d'écran** : capture à la demande de l'agent ou par raccourci global, sans masquer la fenêtre.
- **Trois modes de modèle** (Sonnet, Opus 5.5, Fable 5.1), chacun avec sa couleur d'interface et son effort de raisonnement réglable, basculables à la voix sans perdre le contexte.
- **Interface** (refondue le 21 octobre 2026) : barre de titre avec l'état de l'agent, palette de commandes Ctrl+K (sessions, projets, actions), orbe de l'agent qui réagit à la voix, système en matrices de points, zoom de l'interface ; icône de la fenêtre et de la zone de notification à la teinte du mode.
- **Contrôle à distance** : une commande vocale ouvre une session Claude Code pilotable depuis le téléphone, avec les mêmes consignes et les mêmes outils, chaque action sensible étant validée à distance.
- **Tableau de bord** (panneau agent) : CPU, RAM, GPU/VRAM, conteneurs et services en ligne, tokens du jour, quotas d'usage Claude et leurs réinitialisations, et, juste dessous, la **consommation Codex** (session de 5 h et semaine de l'abonnement ChatGPT, lues dans les journaux de Codex, sans appel réseau), résumé des sessions, prochain rappel.

| Discussion et arbre projets → sessions | Question de Claude en formulaire |
|---|---|
| ![Discussion](assets/screens/01-discussion.png) | ![Question à choix](assets/screens/04-question-choisie.png) |
| **Suivi d'une session ouverte dans un terminal** | **Vue d'ensemble** |
| ![Suivi de session](assets/screens/06-suivi-session.png) | ![Vue d'ensemble](assets/screens/08-vue-ensemble.png) |
| **Côte à côte** | **Fiche d'un projet** |
| ![Côte à côte](assets/screens/12-cote-a-cote.png) | ![Fiche projet](assets/screens/07-fiche-projet.png) |
| **Choix des services d'un projet** (25 oct.) | **Panneau de droite : voyant CIEL, voix à la demande** (25 oct.) |
| ![Fenêtre des services](assets/screens/15-services.png) | ![Panneau de droite](assets/screens/16-panneau-droit.png) |

*Interface réelle (renderer React du dépôt, non modifié) affichée dans un navigateur avec un pont simulé et des données de démonstration : aucune donnée personnelle. Captures du 21 octobre 2026, et du 25 octobre pour celles marquées ainsi ; elles ne montrent pas les ajouts de novembre (voix en deux conteneurs, popups, visuels dans la discussion, conso Codex).*

---

## Architecture

```mermaid
flowchart LR
    subgraph APP["Black.exe - Electron"]
        direction TB
        subgraph R["Renderer - React 19"]
            HUD["Orbe, panneau agent, palette Ctrl+K, popups"]
            TREE["Arbre projets → sessions, suivi, grille, agents"]
            CHAT["Fil, visuels, autorisations, questions à choix"]
            KNOW["Onglet connaissance : constellation de Ciel"]
            VOICE["useVoice : dictée, segmenteur, file audio"]
            WAKE["useWakeWord : énoncés 16 kHz"]
        end
        PRE["Preload - contextBridge isolé"]
        subgraph M["Main process - Node"]
            SESS["ClaudeSession : un process par discussion"]
            TOOLS["Serveur d'outils HTTP local avec jeton"]
            MEMC["memory.ts : contexte et mémoire par Ciel"]
            CG["Graphe de code : BM25, vecteurs, RRF"]
            OPS["Projets, gardien, rappels, métriques, écran, distant"]
            SES["sessions.ts : lecture des journaux"]
            WATCH["Veilles Radar et Publications, notifications"]
            CIPC["ciel.ts : relais IPC et SSE"]
        end
    end

    subgraph CIEL["Ciel - projet voisin, 127.0.0.1"]
        direction TB
        CAPI["API 8770 : contexte, mémoire, graphe, SSE, MCP"]
        CEMB["Embeddings BGE-M3 sur GPU - 8771"]
    end

    JSONL["Journaux Claude Code : un JSONL par session"]
    TERM["Sessions ouvertes dans des terminaux"]
    NEIGH["Radar et publications-agent : API locales, MCP stdio"]

    CLI["claude.exe - stream-json"]
    MCP["black-mcp.cjs - relais MCP stdio"]
    CONN["Connecteurs claude.ai : agenda, mails, docs"]

    subgraph DOCKER["Docker GPU - à la demande, arrêt après 15 min sans requête"]
        STTC["black-stt 127.0.0.1:8761 : faster-whisper, BGE-M3 en repli"]
        TTSC["black-voice 127.0.0.1:8760 : Qwen3-TTS 1.7B streaming"]
    end

    R <-->|"IPC"| PRE
    PRE <-->|"IPC"| M
    SESS <-->|"NDJSON stdin et stdout"| CLI
    TERM --> JSONL
    CLI --> JSONL
    SES -->|"lecture seule, incrémentale"| JSONL
    CLI -->|"JSON-RPC"| MCP
    MCP -->|"HTTP + jeton"| TOOLS
    CLI --> CONN
    CLI -->|"MCP en HTTP"| CAPI
    CLI -->|"MCP stdio"| NEIGH
    TOOLS --> MEMC
    TOOLS --> CG
    TOOLS --> OPS
    SESS -->|"contexte du tour, 2,5 s"| MEMC
    MEMC <-->|"HTTP JSON"| CAPI
    CG -->|"embed"| CEMB
    CG -.->|"repli si l'écoute tourne"| STTC
    KNOW <-->|"IPC, jamais de réseau direct"| CIPC
    CIPC <-->|"HTTP JSON + SSE"| CAPI
    WATCH --> NEIGH
    VOICE <-->|"audio direct, hors IPC"| STTC
    VOICE <-->|"PCM en flux, hors IPC"| TTSC
    WAKE -->|"WAV"| STTC
```

Détails, flux de données et séquences : voir [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## Stack technique

| Couche | Technologies |
|---|---|
| Application de bureau | Electron 34, electron-vite 3, Vite 6 |
| Interface | React 19, TypeScript 5.7, Tailwind CSS 4, shadcn/ui (Radix), react-markdown + remark-gfm, Mermaid 11, Recharts 2, Motion ; visuels canvas maison (orbe, constellation) ; polices Inter et JetBrains Mono embarquées |
| Moteur de raisonnement | Claude Code CLI en sous-processus (`stream-json` en entrée et en sortie) |
| Outils de l'agent | Serveur MCP maison (relais stdio vers HTTP local), serveur MCP de Ciel (HTTP), de Radar et de publications-agent (stdio), connecteurs claude.ai |
| Mémoire et connaissance | Ciel (projet voisin) : API locale JSON et flux SSE, relayés par le process principal ; vue graphe sur canvas (constellation) |
| Serveurs voix | Python 3.12, FastAPI, uvicorn, deux conteneurs (écoute, synthèse) |
| Reconnaissance vocale | faster-whisper `large-v3-turbo` (CTranslate2) |
| Synthèse vocale | Qwen3-TTS 1.7B (fork streaming, `torch.compile`), XTTS-v2 conservé en secours |
| Embeddings | BGE-M3 (1024 dimensions), servis par Ciel sur le GPU ; repli sur le conteneur d'écoute (BGE-M3 sur processeur, chargé au premier appel) |
| Préparation de voix | Demucs + Whisper, image Docker dédiée |
| Calcul | PyTorch 2.8 cu128 (GPU Blackwell) |
| Exécution | Docker Desktop (WSL 2) avec réservation GPU, venv local en alternative |
| Tests | Vitest 3 (`npm run check` : vérification des types puis tests), `electron` et `claude.exe` remplacés par des faux |

Taille du code au 14 novembre 2026 (commit `1948e43`, fichiers suivis par git, compté le 10 décembre), hors composants shadcn générés et fichiers de déclaration : environ 32 300 lignes de TypeScript (128 fichiers, dont 18 pour l'onglet « connaissance »), plus 19 fichiers de tests, et 1 850 lignes de Python (9 fichiers).

---

## Choix d'ingénierie

### 1. Un CLI comme moteur, pas une API
- **Problème** : obtenir un agent complet (outils, sessions reprenables, connecteurs, gestion du contexte) sans réécrire une boucle agentique.
- **Solution** : piloter `claude.exe` en `--input-format stream-json --output-format stream-json`, un process vivant par discussion, alimenté au fil de l'eau. La session reste chaude entre les tours, les tokens arrivent en flux, la reprise passe par `--resume`.
- **Compromis** : dépendance à un format de sortie et à un canal d'autorisation non documentés. Le risque est isolé dans un seul module et tenu par un test en boîte noire : un faux `claude.exe` rejoue une vraie sortie enregistrée (arguments, contexte de Ciel, événements, coût et jetons, autorisations, interruption, reprise), à réenregistrer après une mise à jour du CLI.

### 2. L'audio ne passe pas par l'IPC Electron
- **Problème** : faire transiter des mégaoctets d'audio du serveur Python vers le renderer en passant par le main process ajoute des copies et de la latence.
- **Solution** : le renderer parle directement aux serveurs voix sur la boucle locale ; seul le texte passe par l'IPC. Le serveur de synthèse renvoie du PCM 16 bits en streaming, programmé morceau par morceau en Web Audio.
- **Compromis** : deux canaux à maintenir (IPC et HTTP local). La sécurité des serveurs voix repose sur leur exposition limitée à `127.0.0.1`, pas sur une authentification.

### 3. Fiabiliser une synthèse vocale stochastique
- **Problème** : avec un échantillonnage par défaut, le timbre changeait d'une phrase à l'autre ; avec un échantillonnage trop serré, certaines phrases ne produisaient que du silence ou ne s'arrêtaient jamais. Une phrase de chauffe générait jusqu'à la limite du modèle (10 000 trames), ce qui faisait durer le démarrage 8 à 13 minutes.
- **Solution** : réglages différenciés (modèle principal aux valeurs d'origine, prédicteur de codes resserré), graine fixe, durée maximale par phrase proportionnelle à sa longueur, et vérification de ressemblance au locuteur sur les 1,6 premières secondes (seuil 0,965), avec nouvel essai sur la graine suivante. Démarrage ramené à 62 s ; verdict du début identique à celui de la phrase entière dans 23 cas sur 24.
- **Compromis** : le premier son passe d'environ 0,25 s à environ 0,95 s. La constance de la voix a été jugée plus importante que ces 0,7 s.

### 4. Isoler le GPU dans un fil dédié
- **Problème** : erreurs de segmentation et assertions dans les CUDA graphs quand plusieurs requêtes arrivaient en parallèle (FastAPI exécute les routes synchrones dans un pool de threads), alors que les CUDA graphs sont liés au fil qui les a capturés.
- **Solution** : tout Qwen3-TTS tourne dans un fil GPU unique alimenté par une file de tâches, la transcription est protégée par son propre verrou, et BGE-M3 est déplacé sur le processeur pour libérer la carte. Test de charge : 4 synthèses simultanées et 178 requêtes d'embeddings en parallèle, sans plantage ; VRAM ramenée à 7,7 Go (relevé de fin septembre, serveur unique).
- **Compromis** : pas de parallélisme GPU entre requêtes vocales, acceptable pour un usage mono-utilisateur. Depuis le 31 octobre, l'écoute et la synthèse sont deux conteneurs : une dictée ne charge plus Qwen3-TTS, et les embeddings viennent d'abord du service de Ciel sur le GPU.

### 5. Index de code : JSON + index maison plutôt qu'une base vectorielle
- **Problème** : une recherche hybride fiable dans une application Electron, sans dépendance native à recompiler à chaque montée de version.
- **Solution** : index par projet en JSON, vecteurs en binaire, BM25 maison avec découpage des identifiants, fusion RRF (k = 60) qui ne compare que des rangs ; une empreinte par projet évite toute relecture d'un index inchangé. Sans service d'embeddings, la recherche bascule en BM25 seul. Un test de précision interroge l'index sur le code de BLACK lui-même : chaque question type doit trouver son fichier au rang relevé ou mieux.
- **Compromis** : l'index chargé tient en mémoire, ce qui convient à l'échelle d'un poste personnel ; les index inutilisés depuis 15 minutes sont déchargés pour limiter ce coût.

### 6. Suivre les sessions par leurs journaux, sans hook
- **Problème** : voir toutes les sessions Claude Code de la machine (celles de BLACK et celles ouvertes dans des terminaux) sans installer de hook ni toucher à la configuration globale du CLI.
- **Solution** : lire en lecture seule les journaux JSONL que le CLI écrit déjà, de façon incrémentale, et compter chaque réponse une seule fois (une réponse coupée en plusieurs lignes partage son identifiant). La règle « un seul pilote à la fois » évite que BLACK et un terminal écrivent dans la même session.
- **Compromis** : le format des journaux n'est pas documenté. Une session restée ouverte au repos dans un terminal n'écrit plus rien : BLACK ne peut pas la détecter et demande une confirmation avant de la reprendre. Une demande d'autorisation en attente ressemble, dans le journal, à un outil long.

### 7. Ne pas reconstruire l'image Docker au démarrage
- **Problème** : un `compose up --build` systématique invalidait tout le cache dès que l'image de base changeait, soit environ 3 Go à retélécharger pendant que l'interface affichait seulement « chargement ».
- **Solution** : reconstruction uniquement si l'image manque ; le code Python est monté en lecture seule par-dessus l'image, si bien qu'une modification ne demande qu'un redémarrage du conteneur. Black démarre Docker Desktop s'il est arrêté et affiche l'étape réellement en cours. Mesuré à froid le 21 octobre : voix prête en 40 s.
- **Compromis** : les reconstructions volontaires ne sont pas encore reproductibles tant que l'image de base n'est pas épinglée par digest.

### 8. Une seule mémoire, celle de Ciel
- **Problème** : confier le contexte et la mémoire à un service voisin (Ciel) sans que BLACK devienne lent quand ce service l'est.
- **Solution** : le contexte de chaque tour est demandé à Ciel dans un budget de 2,5 s ; au-delà, ou si Ciel est arrêté, le message part sans contexte et le voyant passe au gris. Les écritures (`memory_save`, mises à jour, oublis, relecture automatique) vont directement dans Ciel ; le dernier profil reçu est gardé localement pour le démarrage. La mémoire locale tenue en double du 25 octobre au 7 novembre a été retirée.
- **Compromis** : Ciel hors service, BLACK répond sans souvenirs et ne peut rien enregistrer ; c'est pourquoi un gardien relance Ciel s'il tombe.

### 9. La voix à la demande se surveille côté serveur
- **Problème** : les serveurs voix gardent des modèles en VRAM et en RAM, et Tiktoker se sert aussi de la synthèse. Les laisser tourner en permanence coûte ; les arrêter sur la seule activité de BLACK couperait la voix d'un autre programme.
- **Solution** : deux conteneurs, chacun démarré au premier usage qui le concerne ; arrêt quand le serveur déclare 15 minutes sans requête (`inactif_s` de `/health`), quel que soit l'appelant, avec le dernier usage de BLACK en repli ; synthèse rendue après 2 minutes sans requête quand « BLACK parle » est coupé. Un bouton coupe la voix à la main.
- **Compromis** : le premier usage attend le démarrage du conteneur (environ 40 s à froid, relevé du 21 octobre) et le mot d'éveil ne fonctionne qu'écoute démarrée ; l'ancien comportement reste disponible dans les réglages.

### 10. Le renderer ne parle pas à Ciel
- **Problème** : afficher la base de Ciel dans l'interface sans ouvrir de CORS chez Ciel (l'origine de la fenêtre livrée est `file://`) ni élargir la CSP.
- **Solution** : les requêtes JSON et le flux d'événements passent par le process principal (IPC) ; le chemin demandé est validé pour ne jamais changer d'hôte, les délais sont bornés, et le flux est relu et relayé avec une reconnexion toutes les 3 s.
- **Compromis** : une couche de relais de plus à maintenir ; le module de l'onglet est une copie du front de Ciel, dont la source de vérité reste le projet Ciel.

### 11. Des animations à la cadence utile
- **Problème** : une boucle `requestAnimationFrame` qui se rappelle elle-même tourne à la fréquence de l'écran (136 images/s sur l'écran du poste), même quand elle saute des images ou que son canevas est caché, et fait dérouler au navigateur tout son cycle de rendu à chaque appel.
- **Solution** : une boucle commune attend d'abord la durée voulue (minuterie), puis demande une seule image ; chaque visuel choisit sa cadence (orbe à 30 images/s, 60 quand la voix l'anime, courbes à 15) et ne se réveille que quatre fois par seconde quand il est caché. Le halo des pastilles est animé en échelle et opacité, composé par la carte graphique, au lieu d'un `box-shadow` repeint à chaque image.
- **Compromis** : une cadence par visuel à choisir et à tenir ; elle est vérifiée par des tests (cadence de l'orbe, réveils canevas caché, coup de pouce au début d'une interaction).

---

## État du projet

**Utilisé au quotidien** sur un poste Windows 11 avec GPU NVIDIA.

Ce qui fonctionne et a été testé en conditions réelles :
- pont Claude (session persistante, streaming, reprise, coût par tour) ; autorisation « autoriser » contre le vrai CLI ;
- voix sous Docker de bout en bout : dictée, aperçu en direct, synthèse Qwen3-TTS en flux, voix clonée ;
- mot d'éveil et commandes vocales, testés par audio injecté comme faux micro ;
- graphe de code, relecture automatique de la mémoire, point du jour, rappels, pilotage des projets, modes, tableau de bord ;
- contrôle à distance (lancement et exposition des outils vérifiés) ;
- sessions et arbre projets → sessions (étapes 1 à 15 du plan, 21 octobre 2026) : vérification de types et essai dans l'application lancée après chaque étape ; totaux vérifiés (somme des cartes = somme des projets = total) ;
- mémoire et contexte par Ciel, en usage depuis le 25 octobre 2026.

Tests automatisés : 84 tests vitest en 16 fichiers, tous verts au relevé du 10 décembre 2026 (commit `1948e43`), lancés avant chaque push. Ils couvrent le pont Claude en boîte noire sur une sortie enregistrée, la fluidité (texte transmis dès sa ligne, budget de Ciel), ce que la voix prononce sur un corpus de référence, la précision de la recherche de code, la conso Codex, la garde du rendu, la purge des mesures de React, la cadence des animations et le relevé du système.

En cours ou à faire :
- essayer dans BLACK relancé les fonctions livrées du 24 au 26 octobre (capture sans masquer la fenêtre, redémarrage et reprise de session, fenêtre des services, onglet « connaissance » contre la vraie API de Ciel, effort par mode, éteindre une session), jusqu'ici vérifiées hors de l'application ;
- essayer la voix à la demande en conditions réelles (démarrage à froid, arrêt après 15 minutes, bouton « couper la voix ») ;
- cliquer pour de vrai « toujours autoriser », « refuser » et « tout ce serveur MCP » ;
- valider le mot d'éveil au vrai micro dans des conditions variées (distance, bruit, voix basse) et l'interruption vocale sans casque ;
- épingler l'image Docker de base par digest ;
- produire un installeur (configuré, jamais généré) ;
- sessions : détecter une session ouverte au repos dans un terminal, distinguer une autorisation en attente d'un outil long ;
- latences de bout en bout de la voix : à mesurer de façon systématique ;
- onglet « connaissance » : mesurer le coût réel de la constellation (CPU, GPU) sur la base complète de Ciel ;
- plusieurs moteurs de raisonnement interchangeables (Claude Code CLI, Codex CLI, API Claude, API OpenAI) : planifié, non commencé.

---

Profil GitHub : [github.com/Mohamed-Sadadou](https://github.com/Mohamed-Sadadou)

© Mohamed Sadadou, tous droits réservés
