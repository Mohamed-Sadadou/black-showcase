# BLACK — Architecture

Ce document détaille les composants de Black, les flux de données entre eux et les points techniques difficiles. Pour la présentation générale, voir le [README](./README.md). État du code : 14 novembre 2026 (commit `1948e43`).

---

## 1. Vue d'ensemble

Black se compose de quatre ensembles de processus et s'appuie sur un projet voisin, Ciel :

| Ensemble | Rôle | Technologies |
|---|---|---|
| **Application de bureau** | interface, orchestration, outils, graphe de code, veilles et notifications | Electron 34 : main process Node, renderer React 19, preload isolé |
| **Moteur de raisonnement** | un process `claude.exe` par discussion (BLACK ou session de projet), plus des process ponctuels (relecture mémoire, quotas, contrôle à distance) | Claude Code CLI en `stream-json` |
| **Sessions du poste** | les sessions Claude Code ouvertes dans des terminaux, suivies par leurs journaux | fichiers JSONL du CLI, lus en lecture seule |
| **Serveurs voix** | écoute (transcription, embeddings en repli) et synthèse, séparées depuis le 31 octobre 2026 | FastAPI, Python 3.12, PyTorch 2.8 cu128, dans deux conteneurs Docker GPU (`black-stt`, `black-voice`) ou un venv local, **démarrés à la demande** |
| **Ciel** (projet voisin, `work/ciel`) | la mémoire de BLACK : contexte de chaque tour, souvenirs, graphe de tous les projets, embeddings BGE-M3 sur le GPU | API locale JSON et flux SSE (127.0.0.1:8770), serveur MCP servi par cette API (`/mcp`), service d'embeddings (127.0.0.1:8771) |

Quatre principes structurent l'ensemble :

1. **Le moteur est un process, pas une API.** Le process reste vivant entre les tours ; le contexte n'est pas rechargé et les tokens arrivent en flux.
2. **L'audio ne passe pas par l'IPC.** Le renderer appelle directement les serveurs voix sur la boucle locale.
3. **L'écran et la voix reçoivent deux textes différents.** Markdown rendu d'un côté, texte nettoyé de toute syntaxe de l'autre.
4. **Ciel est la mémoire, mais ne fait jamais attendre.** Le renderer ne lui parle jamais directement (IPC) ; le contexte d'un tour a un budget de 2,5 s, au-delà duquel le message part sans contexte.

```mermaid
flowchart TB
    subgraph RENDERER["Renderer - Chromium"]
        direction LR
        HUD["Panneau agent : orbe canvas, usage Claude et Codex, système, popups Radar et Publications"]
        TREE["ProjectTree, SessionFollow, ProjectCardView, GridPanel, AgentsPanel"]
        OVR["OverviewPanel : constellation canvas, tokens"]
        CHAT["ChatPanel : markdown sans HTML brut, visuels, cartes outils, autorisations, questions"]
        KN["KnowledgePanel : constellation de Ciel, fiches, recherche"]
        SD["ServicesDialog : choix des services d'un projet"]
        UV["useVoice : dictée, aperçu, file de synthèse"]
        UW["useWakeWord : veille vocale"]
        LIB["lib : segmenter, speech, frameLoop, metricsStore, perfTrim"]
    end

    subgraph MAIN["Main process - Node"]
        direction LR
        CS["claude.ts et ndjson.ts : ClaudeSession"]
        ST["store.ts : discussions JSON"]
        TL["tools.ts : outils mcp black"]
        MM["memory.ts, memoryReview.ts : mémoire par Ciel"]
        CGE["codegraph et hybrid.ts : parseurs, liens, moteur"]
        PR["projects.ts, serviceGuard.ts, reminders.ts, metrics.ts"]
        RM["remote.ts : contrôle à distance"]
        VO["voice.ts : deux serveurs, Docker ou venv"]
        US["usage.ts, codexUsage.ts : quotas"]
        SE["sessions.ts : journaux Claude Code"]
        HD["handoff.ts, delegate.ts, manifestUpdate.ts"]
        CI["ciel.ts, cielclient.ts : relais IPC et SSE"]
        WT["radarWatch.ts, publicationsWatch.ts, brief.ts, notify.ts"]
        MD["media.ts : black-media et black-page"]
        RG["rendererGuard.ts : rendu mort, fenêtre rechargée"]
    end

    subgraph CIEL["Ciel - 127.0.0.1"]
        direction LR
        CA["API 8770 : contexte, mémoire, graphe, SSE, MCP"]
        CE["Embeddings BGE-M3 GPU - 8771"]
    end

    subgraph STT["black-stt - 127.0.0.1:8761 - à la demande"]
        direction LR
        S["POST stt"]
        E["POST embed - repli, BGE-M3 sur processeur"]
    end

    subgraph TTS["black-voice - 127.0.0.1:8760 - à la demande"]
        direction LR
        T["POST tts et tts stream"]
        G["POST gpu release, voices design"]
    end

    RENDERER <-->|"IPC via preload"| MAIN
    UV --> S
    UV --> T
    UW --> S
    CGE --> CE
    CGE -.->|"repli si l'écoute tourne"| E
    VO -->|"health : inactif_s"| STT
    VO -->|"health : inactif_s"| TTS
    KN <-->|"IPC"| CI
    CI <-->|"HTTP JSON + SSE"| CA
    MM <-->|"contexte, memory"| CA
    CS -->|"MCP en HTTP"| CA
```

---

## 2. Le pont vers le moteur de raisonnement

`ClaudeSession` encapsule un process `claude.exe` par discussion, lancé dans un répertoire de travail dédié (son « espace de travail », qui contient ses consignes permanentes).

**Lancement** (options principales) :

```
claude --print
       --input-format stream-json --output-format stream-json
       --verbose --include-partial-messages
       --model <modèle> --effort <niveau> --permission-mode <mode>
       --permission-prompt-tool stdio
       --append-system-prompt <persona + profil + priorités>
       --allowedTools <outils pré-approuvés>
       --mcp-config <config du jour>
       --session-id <uuid>  |  --resume <session>
```

**Protocole.** Chaque tour utilisateur est une ligne JSON sur stdin ; le CLI répond en NDJSON sur stdout :

| Message | Traitement |
|---|---|
| `system/init` | récupère l'identifiant de session, stocké dans la discussion |
| `stream_event` | deltas de texte et de raisonnement, envoyés au fil et au segmenteur vocal |
| `assistant` / `user` | appels d'outils et résultats, affichés en cartes dépliables |
| `control_request` `can_use_tool` | demande d'autorisation, affichée en carte |
| `rate_limit_event` | mise à jour en direct des quotas de session et de semaine |
| `result` | fin de tour : coût, durée |

### Canal d'autorisation

```mermaid
sequenceDiagram
    participant UI as Renderer
    participant M as Main - ClaudeSession
    participant C as claude.exe
    M->>C: control_request initialize
    UI->>M: message utilisateur
    M->>C: ligne JSON user sur stdin
    C-->>M: control_request can_use_tool
    M-->>UI: carte d'autorisation
    Note over C: le CLI attend la réponse
    UI->>M: autoriser, toujours, ou refuser
    M->>C: control_response allow avec entrée d'origine, ou deny
    C-->>M: tool_use puis tool_result
    C-->>M: result : coût et durée
```

Points d'attention :
- la réponse `allow` doit renvoyer l'entrée d'origine de l'outil, sinon il s'exécute sans paramètres ;
- « toujours autoriser » alimente la liste `--allowedTools` des lancements suivants et un ensemble en mémoire pour le process courant ; la liste est révocable dans les réglages ; « tout ce serveur MCP » autorise d'un coup tous les outils d'un serveur (`mcp__<serveur>`) ; dans une session de projet, le choix est gardé dans le projet ;
- à la mort du process ou à l'interruption, les cartes orphelines sont retirées ;
- une demande encore sans réponse est gardée côté main et réaffichée quand on revient sur la discussion (ou dans la grille) ;
- un message écrit pendant l'attente répond à la demande au lieu d'interrompre le tour.

### Questions à choix

Quand Claude appelle `AskUserQuestion`, la demande passe par le même canal `can_use_tool`, mais l'interface la reconnaît et affiche un **formulaire** : pour chaque question, ses options (avec description), un choix unique ou multiple, et un champ « autre réponse ». « Répondre » renvoie un `allow` dont les réponses (question → libellé choisi) accompagnent l'entrée d'origine ; « ignorer » renvoie un `deny` et Claude continue sans. Le bouton « interrompre », qui remplace « envoyer » pendant un tour, n'agit qu'1,2 s après son apparition : un double-clic sur « envoyer » ne coupe plus la session.

### Robustesse
- **Interruption** : sous Windows, tuer le parent ne tue pas l'arbre ; l'arrêt passe par `taskkill /T /F`. Le process interrompu est détaché immédiatement, et le message suivant part dans un process neuf avec `--resume`. Les événements tardifs de l'ancien process sont ignorés.
- **Reprise ratée** : si `--resume` échoue rapidement (session purgée), l'identifiant est oublié et le dernier message est rejoué sur une session neuve, sans doublon dans l'historique. Un indicateur distingue un arrêt volontaire (interruption, changement de mode) d'une session expirée.
- **Coût par tour** : le CLI renvoie un coût **cumulé depuis le lancement du process**. La session garde le cumul et n'enregistre que l'écart ; recalculé sur l'historique, l'affichage passait de 3,52 $ (erroné) à 1,51 $.
- **Changement de modèle** : le modèle ne se change qu'au lancement. Chaque session est arrêtée, immédiatement si elle est au repos, à la fin du tour sinon, puis relancée avec `--resume` au message suivant, contexte intact.
- **Heure locale** : chaque message porte une ligne d'horodatage invisible dans le fil, sans laquelle une session ouverte depuis des heures ignore l'heure réelle.
- **Effort par mode** : chaque mode a son modèle et son effort de raisonnement (`--effort`), changeables depuis le composeur, Ctrl+K ou les réglages, appliqués au message suivant.
- **Contrat tenu par un test** : le découpage du flux (`ndjson.ts`) et toute la session sont testés en boîte noire, avec un faux `claude.exe` qui rejoue une vraie sortie enregistrée : arguments, persona, contexte de Ciel, événements vers la fenêtre, coût et jetons, autorisations, interruption, reprise, session de projet. Le flux est aussi découpé en morceaux de 1 à 100 000 caractères sans que le résultat change.

---

## 3. Sessions : le poste de pilotage

Ajouté le 21 octobre 2026 (plan en 15 étapes, un commit par étape ou groupe d'étapes). Organisation à trois niveaux : **BLACK** (le chef, vue globale), une session **manager** à la racine de `work/` (travail transversal), et une session par **projet** dans son dossier.

### Source : les journaux du CLI, sans hook

Claude Code écrit chaque session dans `~/.claude/projects/<dossier>/<session>.jsonl`. `sessions.ts` les lit en lecture seule : rien à installer, aucune configuration globale modifiée.

| Affiché | Tiré du journal |
|---|---|
| Titre, récap | titre généré par Claude, récap de retour ou dernier prompt ; titre jugé périmé après 7 jours, renommage gardé par BLACK sans toucher au journal |
| Projet | dossier de travail, relié au MANIFEST |
| Tokens | usage de chaque réponse (entrée, cache écrit, cache lu, sortie), chaque identifiant de message compté une fois ; le cache lu est affiché à part |
| Activité, sous-agents | blocs `tool_use` (nom, cible, heure) ; fichiers des sous-agents et leurs métadonnées |
| État | active (activité depuis moins de 2 min, ou outil sans résultat), en attente (fin de tour depuis moins de 30 min), inactive |

```mermaid
flowchart LR
    J["Journaux JSONL du CLI"] -->|"découverte toutes les 30 s"| S["sessions.ts"]
    S -->|"relecture des lignes ajoutées : 2 s vue ouverte, 30 s sinon"| S
    S -->|"IPC sessions:get, sessions:detail"| R["Renderer"]
    R --> T["Arbre projets → sessions"]
    R --> F["Suivi, fiche projet, grille 2 à 4"]
    R --> O["Vue d'ensemble : constellation, tokens, limites"]
    S -->|"session bloquée > 5 min, limite 5 h > 80 %"| A["Alertes"]
```

**Volumes.** Certains journaux font de 100 à 220 Mo, et un projet produit des milliers de sessions automatiques (relevé du 20 octobre : 3 497 sessions en 7 jours, 1,2 Go). Lecture par blocs sans bloquer l'interface, ligne incomplète gardée pour le passage suivant, lignes de service écartées sur leur préfixe sans être analysées, sessions automatiques regroupées par projet. Mesuré : 24 h de journaux en ~9 s (9 Mo de mémoire), 7 jours en ~23 s (23 Mo). Un ménage supprime les journaux automatiques de plus de 6 jours (au démarrage puis toutes les 6 h), jamais les sessions ouvertes à la main ni celles liées à BLACK.

### Pilotage, bascule, délégation

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant B as BLACK
    participant J as Journal JSONL
    participant T as Terminal
    U->>B: piloter dans BLACK
    B->>J: le journal bouge-t-il encore ?
    alt session vivante ailleurs
        B-->>U: refus : fermer d'abord le terminal
    else au repos
        B->>B: claude --resume id, historique repris dans le fil
    end
    U->>B: rendre au terminal
    B->>T: cmd avec claude --resume id
    Note over B,T: un seul pilote à la fois, même identifiant, même journal
```

- **Redémarrer la session** (bouton, ou Ctrl+K) : relance le process Claude de la discussion avec `--resume`, les réglages et les autorisations du moment ; pendant un tour, la relance attend la fin du tour. Si la reprise d'une discussion rendue au terminal est refusée (journal modifié il y a moins de 2 minutes), **« reprendre quand même »** reprend la session et renvoie le dernier message.
- Une session de projet pilotée par BLACK tourne dans le dossier du projet, avec ses outils et sa mémoire de projet, **sans** la configuration MCP de BLACK : même comportement que dans un terminal, pas de tokens d'outils ajoutés à chaque tour. Elle reçoit le contexte de son projet par Ciel, pas la ligne d'heure ni le profil.
- **Éteindre une session** : le process Claude s'arrête (arbre de process compris), les demandes en attente disparaissent, la discussion est estompée et ne déclenche plus de rappel ni de relecture mémoire ; un message la rallume avec `--resume`. **Ne plus suivre** retire une session des compteurs sans rien arrêter ; une session ouverte ailleurs n'est jamais tuée.
- **Sous-agents** : sous leur session dans l'arbre, en satellites dans la constellation, et dans le panneau Agents (modèle, effort, avancement, remplissage du contexte, coût estimé aux prix publics de l'API, dernier outil). L'avancement vient des outils `progress` (la session) et `step` (un agent) ; sans rapport, la barre montre le remplissage du contexte.
- **Délégation** : « Black, dis à Radar de… » envoie le message à la session du projet (reprise ou lancée au besoin), « demande au manager de… » à la session de la racine.
- **`/manifest_update`** : commande locale (sans Claude). Pour chaque projet visé : date du dernier code, état git, dernière session, tickets ouverts et jalons GitHub (lus par `gh`, le TODO seulement en repli) ; une fenêtre montre la ligne actuelle et la ligne proposée, on valide ligne par ligne, puis écriture atomique seulement si le MANIFEST n'a pas changé depuis sa lecture, avec un journal avant/après.


---

## 4. Les outils de l'agent

Le CLI reçoit un serveur MCP nommé `black`. Il le lance via un petit script (`black-mcp.cjs`) exécuté par le binaire Electron lui-même (`ELECTRON_RUN_AS_NODE`), ce qui évite d'exiger Node sur la machine. Ce script ne fait que relayer JSON-RPC vers HTTP : toute la logique reste dans le main process, là où vivent les processus enfants, les minuteurs et l'accès à l'écran.

```mermaid
sequenceDiagram
    participant C as claude.exe
    participant R as black-mcp.cjs
    participant T as Main - serveur d'outils
    participant X as Module métier
    C->>R: tools/call en JSON-RPC sur stdio
    R->>T: POST HTTP 127.0.0.1, port aléatoire, jeton
    T->>X: projects, reminders, memory, codegraph, screen, remote
    X-->>T: résultat
    T-->>R: réponse JSON
    R-->>C: résultat JSON-RPC
```

Le port et le jeton sont tirés au sort à chaque démarrage ; la configuration MCP du jour est supprimée à la sortie.

| Famille | Outils |
|---|---|
| Mémoire | `memory_search`, `memory_save`, `memory_update`, `memory_forget` |
| Code | `code_search`, `code_symbol`, `code_neighbors`, `code_overview`, `code_index` |
| Projets locaux | `projects_list`, `project_start`, `project_stop`, `project_logs` |
| Rappels | `reminder_set`, `reminder_list`, `reminder_cancel` |
| Système | `system_status`, `screen_capture`, `remote_control` |
| Sessions | `progress`, `step` (avancement de la session et de ses agents, affiché dans l'interface) |

Soit 21 outils (comptés dans `src/main/tools.ts` au 14 novembre 2026, commit `1948e43`). La configuration du jour déclare aussi les serveurs MCP des projets voisins : `ciel`, servi en HTTP par l'API de Ciel (`127.0.0.1:8770/mcp`, une instance pour toutes les sessions), dont cinq outils de lecture sont pré-approuvés (`ciel_search`, `ciel_ask`, `ciel_project`, `ciel_related`, `ciel_query`), écrire dans sa mémoire ou relancer son extraction restant soumis à une carte ; `radar` (stdio, par son lanceur), quatre lectures dont « à la une » et deux outils qui n'écrivent que chez Radar ; `publications` (stdio), trois outils pré-approuvés qui préparent, listent et suivent des posts, sans jamais publier. Politique d'autorisation : tous les outils `black`, la **lecture** des connecteurs (agenda, mails, documents) et la lecture des projets du poste sont pré-approuvés ; envoyer un mail, modifier ou supprimer un événement, écrire hors de l'espace de travail restent soumis à une carte.

**Contrôle à distance.** L'outil `remote_control` lance `claude remote-control` dans l'espace de travail, en mode d'autorisation `default` : une session Claude Code ouverte depuis le téléphone voit les mêmes consignes et les mêmes outils (fichier `.mcp.json` réécrit à chaque démarrage), et chaque action sensible s'y valide à distance. Le process est arrêté à la sortie de Black.

---

## 5. Mémoire

Depuis le 7 novembre 2026, **la mémoire de BLACK est Ciel**, et Ciel seulement. Du 25 octobre au 7 novembre, la mémoire locale (souvenirs en JSON, épisodes, BM25 et vecteurs) était tenue en double et servait de repli ; elle a été retirée, ce miroir resynchronisé toutes les 5 minutes ne servant plus. Le moteur de recherche hybride maison reste, pour le graphe de code (section 7).

| Niveau | Support | Entrée dans le contexte |
|---|---|---|
| Discussion | JSON par discussion + identifiant de session | reprise de session |
| Profil | souvenirs de type profil, dans Ciel ; le dernier reçu est gardé dans `data/memory/` pour les démarrages où Ciel ne répond pas encore | prompt système (discussions de BLACK) |
| Souvenirs, faits, passages | Ciel (souvenirs typés : profil, préférence, décision, projet, personne, fait, événement ; importance de 1 à 5) | à chaque message, seulement les pertinents |
| Anciens échanges | les discussions de BLACK, importées par Ciel lui-même depuis `data/conversations/` | à chaque message si pertinents |

### Rappel par tour

```mermaid
sequenceDiagram
    participant UI as Renderer
    participant M as Main - recallForTurn
    participant CI as Ciel - POST context
    participant C as claude.exe
    UI->>M: texte de l'utilisateur
    M->>CI: message, client black, session, dossier de travail
    alt réponse sous 2,5 s
        CI-->>M: paquet : profil, fiche du projet, souvenirs, faits, passages, discussions, chacun avec sa source
        M->>M: bloc contexte_ciel, voyant vert ou orange si Ciel est dégradé
    else Ciel bloqué ou arrêté
        M->>M: rien à joindre, voyant gris
    end
    M->>C: message + bloc contexte_ciel, invisible dans le fil
```

- le budget est de 2,5 s : Ciel bloqué ne retient le message que 2,5 s, Ciel arrêté pas du tout (deux cas tenus par des tests) ;
- dégradé (embeddings ou reclasseur de Ciel absents), le paquet partiel est joint avec son avertissement ;
- Ciel garde la trace de ce qu'il a déjà joint dans une session : jamais deux fois le même élément ;
- chaque paquet est journalisé (nombre d'éléments, durée côté BLACK et côté Ciel, éléments déjà joints).

### Écriture et relecture
- **Outils** : `memory_search`, `memory_save`, `memory_update` et `memory_forget` appellent directement les routes de mémoire de Ciel (rappel, enregistrement, correction, oubli), avec un délai d'écriture de 8 s. Les identifiants sont ceux de Ciel (`souvenir:…`).
- **Relecture automatique** : une discussion restée calme 10 minutes et contenant un échange neuf est relue par un process séparé (modèle Haiku, `--tools ""`, `--strict-mcp-config`), avec sous les yeux les souvenirs les plus proches. Il renvoie des opérations JSON (ajouter, corriger, supprimer) que l'application valide puis applique dans Ciel : **le modèle ne touche jamais un fichier**. Ciel injoignable, la discussion est relue au passage suivant. Coût mesuré : environ 0,04 $ par relecture.
- **Migration d'origine** : l'ancien fichier mémoire narratif avait été découpé en 28 souvenirs atomiques (un souvenir déformé sur 28 repéré et corrigé à la relecture manuelle), puis importés dans Ciel le 24 octobre 2026.

---

## 6. Ciel : mémoire, contexte et onglet « connaissance »

Ciel est un projet voisin (`work/ciel`) : une base de connaissances qui relie la documentation, le code, les commits et la mémoire de tous les projets du poste. BLACK s'y branche de trois façons : le contexte et la mémoire (process principal), l'onglet « connaissance » (process principal, en IPC) et les outils MCP de Ciel (le CLI, en HTTP).

```mermaid
flowchart LR
    subgraph R["Renderer"]
        K["KnowledgePanel"]
    end
    subgraph M["Main process"]
        IPC["ciel.ts : ciel:request, ciel:events, ciel:openSource"]
        MEM["memory.ts : contexte, profil, memory_*"]
        REV["memoryReview.ts : relecture Haiku"]
        CLI["claude.ts : paquet joint au message"]
        GU["serviceGuard.ts : gardien"]
    end
    CIEL["API de Ciel 8770"]
    CLAUDE["claude.exe"]
    K <-->|"IPC"| IPC
    IPC <-->|"JSON + SSE"| CIEL
    CLI -->|"contexte du tour"| MEM
    MEM -->|"POST context, budget 2,5 s"| CIEL
    MEM -->|"souvenirs : rappel, ajout, correction, oubli"| CIEL
    REV --> MEM
    CLAUDE -->|"MCP en HTTP : /mcp"| CIEL
    GU -->|"vérifié chaque minute, relancé s'il tombe"| CIEL
```

### Le contexte et la mémoire d'un tour
- **Rappel** : le paquet joint à chaque message est demandé à Ciel, y compris pour les sessions de projet (qui reçoivent le contexte de leur projet, et le profil dans le paquet plutôt que dans leur prompt système). Voir la section 5.
- **Profil** : le profil du prompt système est celui du dernier paquet de Ciel ; les lignes que les filtres de Ciel ont vidées ne sont pas gardées.
- **État** : `/health` de Ciel est lu au plus toutes les 10 s ; le voyant **CIEL** du panneau de droite est vert (Ciel répond), orange (dégradé : embeddings ou reclasseur de Ciel indisponible) ou gris (hors service). Son infobulle donne le dernier paquet joint : nombre d'éléments, durée.
- **Gardien** : Ciel est vérifié chaque minute et relancé s'il tombe, avec un délai croissant si la relance échoue ; jamais s'il a été arrêté à la main (barre « En ligne » ou outil `project_stop`). Sa base Docker est démarrée et attendue prête avant lui.
- **MCP** : le serveur MCP de Ciel est servi par son API (`/mcp`) : une seule instance pour toutes les sessions, au lieu d'un process par session.

### L'onglet « connaissance »
Le module (`components/knowledge`, 18 fichiers TypeScript au 14 novembre 2026) est repris du front de Ciel, dont la source de vérité reste le projet Ciel ; il accepte une source de données injectable.
- **Transport** : le renderer n'ouvre aucune connexion. `createIpcCielSource` envoie les requêtes (`ciel:request`, route, méthode, corps, délai) au process principal, qui les relaie ; le chemin est refusé s'il change d'origine, le délai est borné (300 ms à 60 s). Le flux d'événements `/events` (SSE) est lu côté principal et relayé à la fenêtre, avec une reconnexion toutes les 3 s tant qu'un abonné écoute.
- **Pourquoi par IPC** : l'origine de la fenêtre livrée est `file://` (`Origin: null`) ; passer par le principal évite d'ouvrir un CORS chez Ciel et d'élargir la CSP.
- **Sources citées** : `ciel:openSource` ouvre un fichier à la ligne dans VS Code (si `code` est dans le PATH) ou donne le résumé d'un commit ; une discussion citée est sélectionnée dans l'interface.
- **Ciel arrêté** : l'onglet affiche l'erreur et un bouton « lancer Ciel » (entrée du registre des projets), puis revient seul ; un bandeau signale le mode dégradé.
- **Rendu** : constellation sur canvas, un nuage de points par projet (planète), les technologies partagées en astéroïdes, les liens en courants. Cadence adaptative (60 images/s en interaction et 1,5 s après, 20 au repos, 8 en mode « calme »), résolution plafonnée à 1,5, budget de 600 particules par image pour les courants.

---

## 7. Graphe de code

| Composant | Rôle |
|---|---|
| Parseur TS/JS/TSX | API du compilateur TypeScript sans construire de `Program` (rapide) : fonctions, composants, classes, méthodes, types, imports, appels, rendus JSX |
| Parseur Python | analyse ligne à ligne (chaînes et commentaires masqués, lignes logiques, indentation), vérifiée contre `ast` sur plus de 2 100 définitions, 0 écart |
| Parseur Markdown | documents découpés par titre |
| Liaison | résolution des imports (relatifs, `paths` tsconfig, alias, paquets Python) et des appels par nom |
| Moteur | indexation incrémentale (date de modification, taille, empreinte des morceaux), BM25 global, vecteurs par projet, fusion RRF (k = 60) ; empreinte légère par projet (`.stamp.json`) : un projet inchangé n'est ni relu ni réécrit au démarrage |
| Embeddings | BGE-M3 (1024 dimensions) : d'abord le service de Ciel sur le GPU (127.0.0.1:8771), puis le conteneur d'écoute **seulement s'il tourne déjà** (BLACK ne le démarre jamais pour des embeddings), sinon BM25 seul et vecteurs recalculés plus tard |
| Mémoire du process | un index sans recherche depuis 15 min est retiré de la mémoire du process principal et relu du disque à la demande suivante, jamais pendant une indexation |
| Vues | sorties texte compactes pour les outils `code_*` |

Mesures relevées fin septembre 2026 : 14 projets, environ 1 150 fichiers, 6 700 symboles, 21 000 arêtes, 8 900 morceaux vectorisés, 53 Mo sur disque ; premier index en ~2 min, passe incrémentale sans changement de 0,1 à 0,2 s par projet. Une version de parseur force une relecture complète tout en gardant les vecteurs inchangés.

Les projets sont trouvés par le MANIFEST, y compris ceux rangés dans des sous-dossiers (`lab/`, `archives/`…).

**Ciel importe cet index** en lecture seule : BLACK en est la source, Ciel le consommateur, et les vecteurs ne sont calculés qu'une fois. Avant l'empreinte par projet (7 novembre 2026), tous les index étaient rechargés puis réécrits à chaque lancement, et Ciel, qui détecte les changements par date, réimportait tout le code.

**Précision tenue par un test** : l'index est construit sur le code de BLACK lui-même (8 questions types, embeddings simulés) et chaque question doit trouver son fichier au rang relevé ou mieux.

---

## 8. Chaîne vocale

### Deux serveurs voix

Depuis le 31 octobre 2026, l'écoute et la synthèse sont deux serveurs FastAPI dans deux conteneurs, construits sur la même image de base : BLACK peut écouter (dictée, mot d'éveil) sans que Qwen3-TTS occupe la carte, et chaque moitié se lance, se décharge et s'arrête seule.

| Serveur | Route | Rôle |
|---|---|---|
| les deux | `GET /health` | état détaillé (dont `inactif_s`, secondes depuis la dernière requête), répond immédiatement pendant le chargement des modèles |
| les deux | `GET /ready` | health check Docker (`starting`, `healthy`, `unhealthy`) |
| les deux | `POST /gpu/release` | décharge les modèles du GPU quand un autre programme du poste en a besoin ; rechargés à la requête suivante |
| écoute, `black-stt`, 8761 | `POST /stt` | audio vers texte, avec un mode aperçu rapide (recherche gloutonne, sans VAD) et des *hotwords* |
| écoute | `POST /embed` | vecteurs BGE-M3 sur processeur, en repli du service de Ciel ; modèle chargé au premier appel (une simple dictée ne paie pas ses ~2 Go de RAM) |
| synthèse, `black-voice`, 8760 | `POST /tts/stream` | PCM 16 bits mono au fil de la génération, utilisé par l'interface |
| synthèse | `POST /tts` | WAV complet |
| synthèse | `POST /voices/design` | création de variantes de voix à partir d'une description textuelle |
| synthèse | `POST /voices/reload` | vide le cache des empreintes de voix |

Le conteneur de synthèse garde le nom `black-voice`, que Tiktoker utilise pour démarrer la synthèse de ses rendus.

### Un tour vocal complet

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant R as Renderer - useVoice
    participant V as Écoute - black-stt
    participant T as Synthèse - black-voice
    participant M as Main
    participant C as claude.exe
    U->>R: parle
    loop toutes les 1,5 s
        R->>V: POST stt partial - énoncé depuis le début
        V-->>R: aperçu de transcription
    end
    Note over R: silence détecté par RMS, seuil calibré sur le bruit ambiant
    R->>V: POST stt final
    V-->>R: texte
    R->>M: envoi du message par IPC
    M->>C: message + contexte de Ciel + heure locale
    loop deltas en flux
        C-->>M: stream_event
        M-->>R: delta de texte
        R->>R: segmenteur : phrase complète ?
        R->>T: POST tts stream - phrase nettoyée
        T-->>R: morceaux PCM
        R->>U: lecture Web Audio enchaînée
    end
```

**Aperçu de dictée.** À chaque passe, tout l'énoncé est retranscrit depuis le début en mode rapide (~0,35 s par passe pour un intervalle de 1,5 s). C'est plus de calcul qu'un décodage incrémental, mais Whisper garde tout son contexte et le texte ne se dégrade pas aux jointures.

**Envoi au silence.** Le seuil est calibré sur les 500 premières millisecondes de bruit ambiant et borné ; le décompte ne démarre qu'après avoir entendu parler, si bien qu'un micro ouvert sans parole n'envoie jamais de message vide. Un arrêt manuel dépose le texte dans le champ au lieu de l'envoyer.

**Segmentation.** Le segmenteur ignore les points de décimales et d'abréviations et suspend la lecture dans un bloc de code non refermé ; un trait `---` seul sur sa ligne arrête la lecture pour le reste du message (la consigne de Claude le dit : le court avant, le détail écrit après). Ce que la voix prononce sur un corpus de réponses types est figé dans un instantané de test, et le découpage du flux ne doit jamais le changer. La synthèse et la lecture sont deux boucles indépendantes ; interrompre coupe le flux HTTP, ce qui libère aussi le GPU côté serveur.

### Synthèse : Qwen3-TTS en streaming

| Mesure (GPU portable RTX 5070 Ti, français) | Valeur relevée |
|---|---|
| Premier son d'une phrase, sans contrôle de ressemblance | 0,17 à 0,26 s |
| Premier son avec contrôle de ressemblance | ~0,95 s |
| Facteur temps réel (RTF) | 0,4 à 0,6 |
| Démarrage du serveur, cache de compilation présent | 62 s |
| VRAM avec Whisper et TTS chargés, BGE-M3 sur CPU (serveur unique, fin septembre) | 7,7 Go |

Pistes écartées : le paquet officiel sans vrai streaming (RTF 1,5, plus lent que la lecture) et un moteur d'inférence dédié, plus rapide mais trop lourd pour le poste.

**Contrôle de la voix.** Pour chaque phrase :
1. graine fixe avant génération, prédicteur de codes (timbre) à température resserrée, modèle principal à ses réglages d'origine ;
2. durée maximale proportionnelle à la longueur du texte, pour qu'une génération qui ne trouve pas sa fin ne bloque pas le GPU ;
3. les 1,6 premières secondes sont retenues et comparées à la voix de référence par l'encodeur de locuteur ; sous 0,965 de similarité, ou en cas de silence initial, nouvel essai avec la graine suivante (3 essais au plus).

```mermaid
flowchart TD
    A["Phrase nettoyée"] --> B["Graine n, génération en streaming"]
    B --> C{"Silence au départ ?"}
    C -- "oui" --> R["Graine n+1"]
    C -- "non" --> D["Retenir les 1,6 premières secondes"]
    D --> E{"Similarité au locuteur >= 0,965 ?"}
    E -- "non" --> R
    E -- "oui" --> F["Envoyer le début puis le reste en flux"]
    R --> G{"Essais restants ?"}
    G -- "oui" --> B
    G -- "non" --> F
```

**Fil GPU unique.** Les CUDA graphs capturés par `torch.compile` sont liés à leur fil ; des requêtes servies par le pool de threads de FastAPI provoquaient des erreurs de segmentation. Tout le modèle de synthèse tourne donc dans un fil dédié alimenté par une file de tâches. Test : 4 synthèses simultanées et 178 requêtes d'embeddings en parallèle, aucun plantage.

**Préparation d'une voix clonée** (image Docker séparée) : séparation de la voix et de la musique (Demucs), découpage en phrases et sélection des passages les plus nets par Whisper, normalisation, puis écriture de l'échantillon et de sa transcription, dont le modèle de clonage a besoin.

### Mot d'éveil

```mermaid
flowchart LR
    MIC["Flux micro 16 kHz"] --> VAD["Découpe par énergie : seuil adaptatif, pré-roll, fin à 700 ms, 10 s max"]
    VAD --> WAV["Énoncé en WAV"]
    WAV --> STT["POST stt rapide avec hotwords"]
    STT --> FIL["Filtre anti-hallucinations : génériques, boucles de mots"]
    FIL --> MATCH{"Phrase d'activation ou nom en tête ?"}
    MATCH -- "activation" --> SHOW["Fenêtre révélée, signal sonore, dictée"]
    MATCH -- "nom seul" --> STOP["Coupe parole et tour, fenêtre de 6 s pour la suite"]
    MATCH -- "nom + texte" --> CMD{"Commande locale ?"}
    CMD -- "oui" --> LOC["Quotas, point du jour, modes"]
    CMD -- "non" --> AG["Envoyé à l'agent, interrompt la réponse en cours"]
    MATCH -- "rien" --> LOG["Journalisé pour diagnostic"]
```

Pas de modèle dédié : le Whisper déjà chargé suffit, pour environ 0,2 s de GPU par énoncé. Les variantes de transcription du nom sont tolérées. Le filtre écarte les transcriptions qui ne sont pas de la parole (moins de 35 % de mots distincts, ou un groupe de 2 à 3 mots répété 4 fois), car Whisper boucle sur le bruit, d'autant plus avec des *hotwords*. L'écoute reste active fenêtre cachée (`backgroundThrottling: false`) ; elle demande que le conteneur d'écoute soit démarré, pas celui de la synthèse. Testé en injectant de l'audio comme faux micro Chromium.

---

## 9. Cycle de vie des serveurs voix

Deux modes (*Réglages → Voix → Démarrage de la voix*) : **À la demande** (défaut depuis le 25 octobre 2026) et **Toujours (avec Black)**, l'ancien comportement. Depuis le 31 octobre, le cycle ci-dessous s'applique à chacun des deux conteneurs séparément : la dictée et le mot d'éveil ne lancent que l'écoute, la synthèse n'est lancée que pour parler.

```mermaid
flowchart TD
    S["Démarrage de Black"] --> M{"Mode"}
    M -- "Toujours" --> P
    M -- "À la demande" --> IDLE["Rien n'est lancé : ni Docker Desktop, ni les conteneurs"]
    IDLE --> U{"Premier usage : micro ou Ctrl+M pour l'écoute, réponse à lire pour la synthèse, ou démarrage par Tiktoker"}
    U --> P{"Un serveur répond déjà sur le port ?"}
    P -- "oui" --> REUSE["Réutilisé tel quel"]
    P -- "non" --> D{"Le moteur Docker répond ?"}
    D -- "non" --> DD["Lancer Docker Desktop, attendre 3 min max"]
    DD --> I
    D -- "oui" --> I{"Image présente ?"}
    I -- "oui" --> UP["compose up -d du service"]
    I -- "non" --> BUILD["compose up -d --build, image de base d'abord"]
    UP --> H["Health check GET ready"]
    BUILD --> H
    H --> READY["Prêt, étape affichée dans l'interface"]
    READY --> W["Contrôle toutes les 60 s : inactif_s de chaque serveur"]
    REUSE --> W
    W -- "15 min sans requête, mode à la demande" --> STOP["docker stop black-stt ou black-voice"]
    W -- "synthèse : 2 min sans requête et « BLACK parle » coupé" --> STOP
    STOP --> IDLE
```

- ports liés à `127.0.0.1` uniquement (8761 pour l'écoute, 8760 pour la synthèse), RAM plafonnée par conteneur (5 Go et 8 Go), modèles dans un volume nommé partagé, Hugging Face en mode hors ligne au chargement ;
- le code Python est monté en lecture seule par-dessus l'image : le modifier ne demande qu'un redémarrage, pas une reconstruction (image d'environ 12,6 Go) ;
- **arrêt à la demande** : le contrôle lit `inactif_s` dans `/health`, c'est-à-dire l'inactivité du **serveur** (toute requête POST, de Black comme de Tiktoker) ; le dernier usage de Black ne sert que de repli. Un conteneur déjà debout (lancé avant Black ou par Tiktoker) est surveillé aussi ;
- **« BLACK parle » coupé** : les réponses restent en texte, la dictée et les commandes vocales marchent toujours ; la synthèse est rendue tout de suite si personne d'autre ne s'en sert, sinon par le contrôle minute par minute ;
- **bouton « couper la voix »** : arrête les conteneurs tout de suite, même lancés par Tiktoker (ils redémarreront au prochain usage) ;
- en mode « Toujours », les conteneurs sont arrêtés à la sortie de Black, Docker Desktop est laissé en marche ;
- mesuré à froid (21 octobre 2026, serveur unique), Docker Desktop arrêté au départ : voix prête en 40 s ;
- le mot d'éveil ne fonctionne qu'écoute démarrée ; la mémoire et le graphe de code n'en dépendent pas (embeddings de Ciel).

---

## 10. Interface et sécurité

- Fenêtre sans cadre, raccourci global d'apparition, rangement dans la barre système, instance unique, lancement caché à l'ouverture de session.
- Interface refondue le 21 octobre 2026 à partir d'une maquette HTML : barre de titre avec l'état de l'agent et les modes, arbre projets → sessions, zone principale pilotée par la sélection, panneau agent repliable, palette de commandes Ctrl+K à recherche floue, zoom de l'interface. La couleur d'accent suit le mode ; celle du projet affiché teinte le fil.
- Visuels sur canvas, hors du cycle de rendu React : l'orbe de l'agent (sphère de points, états veille, écoute, réflexion, parole, bandes graves, médiums et aigus lues sur le micro ou sur la voix) et la constellation des sessions (un nuage de points par projet, sessions en orbite, flux quand elles travaillent). Sessions interrogées toutes les 4 s, seulement quand la fenêtre est visible. Le relevé du système (CPU, RAM, GPU, services, toutes les 3 s) vit hors du composant racine (`metricsStore`) : seuls les blocs qui l'affichent se recalculent, et rien n'est relevé quand aucun n'est affiché ou que la fenêtre est masquée.
- Projets lancés depuis l'arbre : chaque service écrit dans son propre journal (il survit à un arrêt brutal de BLACK) ; un front dont le port est ouvert mais qui ne répond plus en HTTP est signalé « figé » ; sur un port déclaré par plusieurs projets, le propriétaire réel est retrouvé par la ligne de commande du process qui écoute ; un service Docker s'arrête par `docker compose stop`, jamais en tuant le process qui tient le port.
- Sécurité : `contextIsolation`, pas de `nodeIntegration`, preload comme seule surface exposée, CSP stricte en production, markdown rendu **sans HTML brut** (le contenu vient du modèle et de sorties d'outils), le main n'accepte que des chemins de captures issus de son propre dossier.
- **Animations des vues cachées** : les vues inactives sont en `visibility: hidden` ou `opacity: 0`, ce que l'`IntersectionObserver` ne voit pas. Les canvas combinent donc cet observateur avec `checkVisibility` (visibilité et opacité du style), relu au plus toutes les 250 ms : un onglet non affiché ne dessine plus rien.
- **Capture d'écran** : BLACK reste affiché ; `setContentProtection(true)` (affichage exclu de la capture, Windows 10 2004 et plus) le temps de la prise, 60 ms d'attente, puis la protection est levée. Avant, la fenêtre était masquée 250 ms puis réaffichée.
- **Fenêtre des services** : un projet à plusieurs services ouvre une fenêtre de choix (cases, raccourcis tout / back seul / front seul, lancer ou arrêter par service) ; l'état est relu toutes les 1,5 s tant qu'elle est ouverte, toutes les 5 s sinon. Les commandes en langage naturel passent par les outils (`project_start` accepte une liste de services) et n'ouvrent pas de fenêtre.
- **Visuels dans le fil** : blocs `mermaid` et `chart` (Recharts) rendus dans la discussion aux couleurs du mode, après une pause de 450 ms pendant que le bloc s'écrit ; blocs `html` et pages HTML de `work/` servis par un schéma `black-page://` dans un cadre `sandbox` sans réseau ni même origine ; images d'un disque local par `black-media://` (PNG, JPG, WebP, GIF, SVG en `<img>`, donc sans script ; jamais un partage réseau).
- **Notifications** : toasts Windows en XML qui restent à l'écran jusqu'à ce qu'on les ferme ; leur clic ouvre `black://<action>` (BLACK est enregistré pour ce schéma), reçu par la seconde instance ou au démarrage à froid. Radar « à la une » et Publications s'affichent en popups dans BLACK, jamais à la voix ; les jetons d'écriture des projets voisins sont lus dans leur `.env` à l'usage.
- **Tenue de la fenêtre** : un rendu mort (mémoire saturée, plantage) recharge la fenêtre, trois fois en cinq minutes au plus, raison et heure notées dans `rendu.log` ; en développement, les mesures de performance que React enregistre à chaque rendu sont vidées toutes les 30 s (elles avaient atteint 9 millions en deux heures, 9 Go, jusqu'à la mort du rendu, relevé du 11 novembre 2026) ; les animations passent par une boucle commune à cadence choisie (orbe 30 images/s, 60 quand la voix l'anime, courbes 15, quatre réveils par seconde cachées) ; un relevé périodique inchangé garde sa référence et ne fait pas recalculer l'interface. Relevé du 13 novembre 2026, en développement (fenêtre 3073×1657, écran à 136 Hz) : au repos, le rendu tient autour de 600 Mo et d'un quart de cœur.
- **Conso Codex** : sous l'usage Claude, la session de 5 h et la semaine de l'abonnement ChatGPT, relues toutes les minutes à la fin du journal Codex le plus récent (`~/.codex/sessions`), sans appel réseau ni process lancé ; une fenêtre dont la réinitialisation est passée repart à 0 %, rien sans Codex.
- Données : discussions et réglages en JSON lisibles, sans base de données ; choix fait aussi pour éviter une dépendance native à recompiler pour Electron.

---

## 11. Tests de non-régression

`npm run check` vérifie les types puis lance tous les tests (Vitest 3), sans réseau, sans carte graphique, sans toucher aux données réelles ; un crochet `pre-push` le lance avant chaque push. `electron` et `claude.exe` sont remplacés par des faux. Relevé du 10 décembre 2026 sur le commit `1948e43` : **84 tests en 16 fichiers, tous verts**, en 4,3 s.

| Fichier | Ce qu'il garde |
|---|---|
| `claude-session` | le pont Claude en boîte noire, sur une vraie sortie enregistrée du CLI : arguments, persona, contexte de Ciel, événements, coût et jetons, autorisations, interruption, reprise, session de projet ; fluidité (texte transmis dès sa ligne, session chaude, budget de Ciel) |
| `ndjson` | découpage du flux `stream-json`, quelle que soit la taille des morceaux reçus |
| `voice-golden`, `speech` | ce que la voix prononce sur un corpus de réponses types (instantanés), première phrase envoyée dès qu'elle est complète, trait `---` |
| `codegraph`, `code-precision` | index de code sur un projet témoin (recherche, symbole, voisinage, empreinte, déchargement) ; précision de la recherche sur le code de BLACK |
| `memory`, `media`, `notify` | contexte de Ciel, images `black-media://`, adresses `black://` |
| `codex-usage` | conso Codex lue dans un journal réel nettoyé, fenêtre réinitialisée, rien sans Codex |
| `renderer-guard`, `perf-trim` | rechargement de la fenêtre quand le rendu meurt (sans boucle), purge des mesures de React |
| `frame-loop`, `keep-same`, `metrics-store` | charge au repos : cadence des animations, relevés inchangés, relevé du système seulement pour les blocs qui l'affichent |
| `run-open` | « Ouvrir » un projet envoie son interface au navigateur, pas son API |
