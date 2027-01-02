# Changelog

Toutes les évolutions notables de Confluo. Format [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et [versionnage sémantique](https://semver.org/lang/fr/).

## [3.2.3-test.51] — 2027-01-02

### Ajouté
- **Accueil — modèle recommandé** : le bouton « Télécharger un modèle recommandé » ouvre une fenêtre sur l'accueil (`RecommendedModelDialog`) au lieu d'emmener dans les Réglages ; choix automatique selon la RAM (Qwen 2.5 1,5 B sous 12 Go, 3 B sous 24 Go, 7 B au-delà) en Q4_K_M, taille et quantization affichées, téléchargement Hugging Face avec barre de progression puis installation dans le moteur intégré, bouton de repli « Ouvrir Réglages → Modèles », message clair et « Réessayer » en cas d'échec.

## [3.2.3-test.50] — 2026-12-31

### Ajouté
- **Retouches graphiques T1 à T5** : menu des réglages à groupes distincts, grille unique libellé/contrôle, listes de choix uniformes (255 × 34 px), données techniques brutes repliées sous « Détails techniques » avec Copier (T1) ; Providers en cartes compactes de même hauteur et fenêtre Gérer/Ajouter à onglets Connexion/Modèles/Avancé avec modifications non enregistrées (T2) ; Intégrations en cartes sobres à état unique et fenêtre Configurer à étapes numérotées, blocs repliés et Journal (T3) ; accueil refait avec logo animé en particules, service en ligne, modèle local (import .gguf / recommandé), Ollama et LM Studio seulement si détectés, accueil avec modèle et suggestions cliquables, écrans vides soignés (T4) ; passe d'ensemble clair/sombre et planche avant/après (T5).
- **Dictée** : modèle Whisper Base récupéré au build avec vérification SHA-256 (`app/scripts/fetch-dictation-model.mjs`) et retiré du suivi Git ordinaire.

### Corrigé
- **Logo en particules** : plus d'exception au premier rendu (`shapes[-1]` si le premier horodatage `requestAnimationFrame` précède le démarrage) ; animation en pause quand « Réduire les animations » est actif.
- **Mise à jour silencieuse** : la désinstallation silencieuse utilisée par une mise à jour (`/S`) ne bloque plus sur la boîte de dialogue des données.
- **Noms de thèmes** : plus de troncature dans la grille Apparence.

## [3.2.3-test] — 2026-12-30

### Ajouté
- **Recherche web dans le Chat (lot V)** : bouton globe pour tous les modèles avec pastille active et réglage mémorisé par conversation ; modèles avec outils (`web_search`, `fetch_url`, 4 appels max, Stop interruptif) ; modèles sans outils et locaux (recherche automatique, résultats numérotés injectés avec consigne de citation) ; étapes dans la Trace, cartes Sources et citations en ligne `[n]`.
- **Réglages → Recherche web** : Brave Search API, Tavily, Serper, SearXNG auto-hébergé (API officielles, fin du scraping HTML), clé API au trousseau, test, nombre de résultats, domaines autorisés/bloqués, avis de confidentialité.
- **Notifications (lot U)** : toast de mise à jour court (10 s, notes complètes en dialogue, une fois par version et par session, au plus une fois par jour, « Ignorer cette version » persistant, point sur le bouton Réglages, pastille dans À propos), catalogue de 19 événements en langage simple avec regroupement et limite de fréquence, page Réglages → Notifications (mode par catégorie, Ne pas déranger, durées 1–60 s).
- **Réglages repensés (lot T)** : navigation groupée, recherche de réglage, en-tête fixe, plein écran sous 720 px, pages Général, Apparence, Raccourcis, Notifications, Providers, Modèles, Recherche web, MCP, Intégrations, Serveur local, Voix, Données, Diagnostics, Confidentialité, À propos.
- **Dictée hors ligne dès l'installation** : le modèle Whisper Base (ONNX quantifié, ~77 Mo) est embarqué dans l'installeur et activé automatiquement au premier lancement si aucun modèle local n'est configuré (`dictation_bundled_model`, lecture directe depuis les ressources) ; Réglages → Voix l'indique « Inclus dans l'application ».
- **Sauvegarde des données (lot S)**, **moteur CPU embarqué** (llama.cpp b13418), **multi-GPU** et **désinstallation avec choix des données**.

### Corrigé
- **Dictée locale WASM (lot W)** : la cause de « les fichiers WASM locaux n'ont pas pu être chargés » est identifiée — transformers.js 4.3.2 relisait le paquet `ort-wasm-simd-threaded.asyncify.mjs` puis l'importait depuis une URL `blob:`, refusée par la CSP (`script-src 'self' 'wasm-unsafe-eval'`). Le cache WASM de transformers.js est désactivé (`env.useWasmCache = false`) : ONNX Runtime importe directement le mjs servi par l'application dans `ort/`. Vérifié dans le binaire release : dictée complète micro → transcription → texte inséré dans la zone de saisie, sans erreur CSP.
- Durées de notifications conformes (information 6 s, succès 4 s, alerte 8 s, erreur 10 s), seules les approbations d'outils restent persistantes.
- « Ignorer cette version » est réellement respecté.
- Les adresses locales et privées sont refusées à la lecture de page web.

### Problèmes connus
- Recherche web native du fournisseur non proposée.

## [3.2.2-test.43] — 2026-12-30

### Ajouté
- **Lot V — recherche web** : crate partagée `confluo-web`, outils et injection automatique dans le Chat, page Réglages → Recherche web, réglage par conversation avec mémoire.

## [3.2.2-test.42] — 2026-12-30

### Ajouté
- **Lot U — notifications** : catalogue d'événements, préférences par catégorie (Rust + TS), Ne pas déranger, durées réglables, page Réglages → Notifications.

### Corrigé
- Toast de mise à jour court (une ligne, 10 s), notes en boîte de dialogue, une fois par version et par session, au plus une fois par jour, version ignorée persistée.

## [3.2.2-test.41] — 2026-12-29

### Ajouté
- **Refonte des Réglages (lot T)** : navigation regroupée en catégories (Application, Intelligence artificielle, Voix, Système) avec indicateur animé de la page active, champ « Rechercher un réglage » (Command, Ctrl+F), en-tête de page fixe et passage en plein écran sous 720 px. Transitions et apparition échelonnée des sections, squelettes avec effet shimmer, respect de « Réduire les animations ».
- **Général** : sections « Langue », « Saisie », « Agent du mode Code » et « Modèle par défaut ».
- **Providers** : une carte par fournisseur (initiale, badge Cloud/Local, URL tronquée avec infobulle, état de la clé, test avec latence et nombre de modèles), menu « … » (Modifier, définir par défaut, supprimer), assistant « Ajouter » avec catalogue de préréglages recherchable et formulaire personnalisé. Le test de connexion expire après 15 s (plus de spinner sans fin).
- **Modèles** : barre d'outils collante (onglets Hubs, Ollama, LM Studio, Import local avec compteurs), bouton unique « Ajouter un modèle » (fichier, dossier ou chemin collé), carte repliable « Mémoire » (modèles chargés simultanément, politique de déchargement) et jauge de RAM.
- **MCP** : cartes de serveurs (état, transport, commande tronquée, test, suppression), dépliant des outils avec recherche, activation outil par outil et poids estimé dans le contexte.
- **Voix** : trois cartes Lecture, Dictée et Moteur, avec libellés non tronqués et infobulles.
- **Diagnostics** : onglets Fournisseurs, Journaux et Système ; niveau « Information » par défaut, « Débogage » temporaire avec retour automatique ; « Sauvegarde des données » déplacée vers la page Données.
- **Raccourcis** : touches affichées avec le composant Kbd.

### Corrigé
- Le compteur des onglets de Modèles n'est plus inclus dans le nom accessible (les lecteurs d'écran annoncent « Import local » et non « Import local0 »).
- Test Apparence : attente du chargement des Réglages allongée pour éviter un échec intermittent sous charge.
- Réglages sous 720 px : la fenêtre occupe réellement tout l'écran (la propriété `translate` héritée de Tailwind v4 est réinitialisée en plus de `transform`).

## [3.2.2-test.40] — 2026-12-28

### Ajouté
- **Audit d'accessibilité** (`app/scripts/a11y-audit.mjs`) : vérifie sur 13 vues (chat clair/sombre, mode Code, 10 onglets Réglages) la langue du document, la présence d'un titre h1 et de repères main/navigation, les noms accessibles des contrôles, le texte alternatif des images, les identifiants dupliqués, les références ARIA cassées, les `tabindex` positifs et les dialogues sans libellé. Résultat : 13/13 vues sans problème, 0 problème.

### Corrigé
- Champs de copie (URL du serveur et jeton) dans Réglages → Serveur : `aria-label` ajouté (précédemment sans nom accessible).

## [3.2.2-test.39] — 2026-12-28

### Ajouté
- **Manifeste de mise à jour par plateforme** : `make-release-manifest.mjs` détecte chaque artefact signé de `dist-release/` et génère les entrées `platforms` Tauri v2 pour Windows, macOS et Linux (x86_64/aarch64, priorité aux archives d'updater). La CI valide toutes les plateformes présentes et exige `windows-x86_64`.
- L'application choisit la clé de plateforme correspondant à son système et à son architecture (`platform_key` dans `update.rs`) au lieu de `windows-x86_64` codé en dur.
- Documentation FR/EN des mises à jour actualisée.

## [3.2.2-test.38] — 2026-12-28

### Ajouté
- **Désinstallation avec choix des données** : hook NSIS (`app/src-tauri/windows/hooks.nsh`) qui demande, au moment de désinstaller, s'il faut aussi supprimer `%LOCALAPPDATA%\Confluo\data` (conversations, réglages, modèles locaux). « Non » (défaut) conserve les données pour une réinstallation.

## [3.2.2-test.37] — 2026-12-27

### Ajouté
- **Multi-GPU** : détection de tous les GPU (nvidia-smi pour les NVIDIA avec VRAM totale/libre par carte, liste Windows en repli). En mode automatique, les couches sont réparties entre les GPU au prorata de la VRAM libre (`llama-server -sm layer --tensor-split …`).
- **Choix du GPU** : nouveau sélecteur « GPU utilisé » dans Réglages → Modèle local (visible dès 2 GPU détectés) — automatique sur tous les GPU ou une carte précise (`--main-gpu`, sans découpage). Réglage persisté par modèle (`gpuIndex`).

### Modifié
- Le plan GPU/CPU (`planGpuLayers`) cumule la VRAM libre de toutes les cartes en mode automatique et tient compte du GPU imposé sinon ; le plan expose `gpuCount`, `splitMode`, `tensorSplit` et la liste `gpus`.
- Le moteur redémarre automatiquement si le choix de GPU ou le mode de découpage change.

### Vérifié
- `cargo test -p confluo-desktop --lib local::tests` : 18 verts (dont `nvidia_gpu_list_parses_all_cards`, `multi_gpu_plan_splits_and_honours_selected_index`).
- `tsc --noEmit` OK ; tests `LocalModels` + `i18n` : 8 verts.

## [3.2.2-test.36] — 2026-12-27

### Modifié
- **Dossier de données** : `%LOCALAPPDATA%\Confluo\data` (dev : `%LOCALAPPDATA%\Confluo Dev\data`) au lieu de `%LOCALAPPDATA%\Lavaley\…`. Les données de l'ancien emplacement sont déplacées automatiquement au premier démarrage (copie si le dossier est verrouillé).
- **Dictée** : `onnxruntime-web` aligné sur la version embarquée par transformers.js (`1.31.0-dev.20260914-8d85527a0`) pour corriger l'échec WASM « no available backend ».
- **Téléchargement du modèle de dictée** : bouton « Mettre en pause » / « Reprendre » dans Réglages → Voix (les fichiers déjà en cache sont conservés à la reprise).

## [3.2.2-test.35] — 2026-12-27

### Ajouté
- **Lot S — sauvegarde des données** : export et import d'une archive ZIP (conversations, réglages, fournisseurs, alias, configuration agents/MCP/modèles locaux) depuis Réglages → Diagnostics ; la base courante est copiée dans `confluo.db.bak` avant tout import. Secrets, modèles et journaux exclus.

### Modifié
- **Réglages** : largeur du dialogue ramenée de ~1 180 px à 960 px (max 90 % de l'écran).
- **Diagnostics** : l'aperçu curl utilise le libellé français de clé masquée (`<clé …>`).

### Vérifié
- `cargo check`, test Rust `backup_vacuum_and_replace_round_trip` OK ; `tsc --noEmit`, `eslint` ciblé OK ; tests `DiagnosticsTab` (7) et `i18n` (4) OK.

## [3.2.2-test.34] — 2026-12-27

### Ajouté
- **Lot 7 — moteur CPU embarqué** : `llama-server.exe` (llama.cpp b13418, Windows x64) et ses bibliothèques sont livrés dans l'installeur (`resources/engine/llama`). Le moteur CPU est utilisé directement, sans téléchargement ; les variantes CUDA/Vulkan restent téléchargées à la demande.

### Vérifié
- `cargo check` OK, test Rust `bundled_cpu_engine_is_preferred_over_download` OK ; binaire embarqué lancé avec succès (`llama-server --version` → build 13418).

## [3.2.2-test.33] — 2026-12-27

### Modifié
- **Lot P — zone de saisie** : disposition fixe sur deux rangées (texte pleine largeur, puis barre d'actions en dessous), barre de dictée et boutons d'envoi regroupés.
- **Lot Q — Réglages → Modèles locaux** : variante A avec fiche de détail par modèle (alias d'affichage, instructions système par défaut, ouverture du dossier, suppression du fichier copié dans les données Confluo), liste allégée.
- **Lot R — dialogue Réglages** : largeur portée à ~1 180 px (max 92 % de l'écran).

### Vérifié
- `tsc --noEmit`, `eslint` ciblé et `cargo check` OK ; tests `Composer` (5), `LocalModels` (4), `i18n` (4) OK.

## [3.2.2-test.32] — 2026-12-27

### Ajouté
- **Modèles locaux — offload hybride GPU/CPU** : sélection automatique de la variante llama.cpp (CUDA pour NVIDIA compute capability ≥ 5.0, Vulkan sinon, CPU en dernier recours), répartition automatique des couches entre VRAM et CPU (`-ngl`), threads CPU sur les cœurs physiques (`-t`) et repli automatique sur CPU si le moteur GPU ne démarre pas.
- **Réglages modèle** : couches GPU et threads CPU surchargeables par modèle (persistés), affichage du GPU détecté, de la répartition prévue et du backend réellement chargé.

### Vérifié
- `cargo test` ciblé (plan GPU/CPU, parsing matériel, VRAM d'adaptateur) OK ; `tsc --noEmit`, `eslint`, tests `LocalModels` (6) et `i18n` (7) OK.

## [3.2.2-test.31] — 2026-12-26

### Ajouté
- **Lot K — import PyTorch** : après le refus d'un dossier PyTorch, l'interface propose la version ONNX équivalente du catalogue (Whisper, Distil-Whisper ou Moonshine) et permet de la sélectionner en un clic.
- **Lot O — catalogues** : noms et descriptions du catalogue MCP et des modèles d'agents traduits en français et en anglais.

### Vérifié
- `tsc --noEmit` et `eslint` OK ; tests `i18n`, `whisper-catalog`, `VoiceTab`, `McpTab`, `AgentProviders` OK.

## [3.2.2-test.30] — 2026-12-26

### Modifié
- **Lot L — Import local** : une seule sauvegarde par carte (contexte, cycle de vie, modèle de conversation et échantillonnage), sections repliables « Mémoire et performances », « Comportement » et « Réglages avancés », aides « ? » sur chaque terme, indicateur de modifications non enregistrées et de rechargement nécessaire, filtre et tri de la liste, cartes en deux colonnes sur écran large.
- **Lot K — dictée** : Moonshine Tiny et Base (ONNX, moteur WASM local) ajoutés au catalogue ; familles prises en charge clairement indiquées ; note d'analyse `docs/decisions/dictation-engine.md` sur Phonon-2.5 (éditeur, licences, moteur requis) et l'alternative sidecar natif (sherpa-onnx, whisper.cpp, phonon-rs).
- **Lot O — langue** : messages de dictée et textes codés en dur (LM Studio, palette, raccourcis) passés par l'i18n ; test qui échoue si une chaîne visible reste en français hors traduction.
- **Lot N — pièces jointes** : animation de retrait des cartes, bouton de retrait toujours visible au tactile, tests visuels des cartes (image, fichier, retrait).

### Vérifié
- `tsc --noEmit` et `eslint` sans erreur ; tests ciblés `LocalModels` (5), `i18n` (4), `FileCard` (3), `whisper-catalog` (3), `VoiceTab` (3), `Composer` (3) OK.

## [3.2.2-test.29] — 2026-12-25

### Modifié
- **Lot K — dictée** : catalogue de modèles Whisper locaux (Tiny, Base, Small, Medium, Large v3, Large v3 Turbo, Distil-Whisper) avec taille, langues et vitesse ; sélection persistante ; diagnostic et raisons de compatibilité traduits (codes stables backend → i18n, détection PyTorch avec explication et renvoi vers ONNX/GGML) ; test de parité des codes de dictée.
- **Lot O — langue** : les messages de compatibilité de dictée passent par des clés i18n (fr/en), test dédié.
- **Lot N** : vérification du collage d'images existant, cartes de pièces jointes.

## [3.2.2-test.28] — 2026-12-25

### Modifié
- **Lot J — réponse finale du mode Code** : la réponse finale de l'agent est rendue hors du bloc d'étapes repliable (toujours visible, sans retrait), « Fichiers touchés » après la réponse ; même règle en Chat. Les textes intermédiaires restent dans les étapes.
- **Lot M — Apparence** : un seul contrôle de mode (Clair, Sombre, Système, Planifié) ; Planifié affiche les heures (HH:mm) et une frise de la plage sombre ; grille libellé/contrôle commune ; thème réellement appliqué toujours affiché.
- **Lot L — Import local** : préréglages d'échantillonnage (Précis, Équilibré, Créatif), réinitialisation, valeurs rapides de contexte (4k/8k/16k/32k), réglages avancés repliables.
- **Lot N — pièces jointes** : cartes dans la zone de saisie (vignette image, badge de type, taille, nom tronqué), rangée à défilement horizontal.
- **Lot K — dictée** : les WASM ONNX Runtime sont désormais configurés aussi pour un modèle local importé (corrige « les fichiers WASM locaux n'ont pas pu être chargés ») ; vérification de présence des WASM au build (`postbuild`) ; auto-diagnostic dans Voix ; modèle de transcription en liste avec saisie libre ; Textes i18n.

## [3.2.2] — 2026-12-25

Version stable qui rassemble les évolutions des préversions `3.2.0-test.1` à `3.2.0-test.27`.

### Ajouté
- **Écrans vides Chat et Code** : logo animé en particules 3D (WebGL, replis canvas puis logo statique) et messages d'accueil en machine à écrire.
- **Terminal interactif réel (ConPTY)** dans le mode Code, avec redimensionnement réel et couleurs du thème.
- **Gros fichiers** : lecture paginée, aperçu en lecture seule, éditeur jusqu'à 512 Kio, ouverture externe et pagination automatique par l'agent.
- **Contenus générés** : blocs de code (nom, copier, télécharger), tableaux Markdown triables et copiables en CSV, citations en ligne, arborescence des fichiers touchés.
- **Étapes « Whole Turn »** : résumés de tour et de groupe, lignes plates avec état, détail en place en Chat et en Code.
- **Sélecteur de projet du mode Code** (parcours, projets récents, glisser-déposer, `Ctrl+Maj+O`).
- **À propos et licences** : sections, licence propriétaire et CLUF FR/EN, licences tierces générées (0 alerte).
- **Réglages expliqués** (aides « ? », cartes d'import local en sections), recherche web Chat pour modèles locaux, agent free-pi / pi CLI.

### Modifié
- Panneau latéral à sections distinctes (Épinglées / Sessions récentes) avec compteurs et repli.
- Erreurs et avertissements transitoires auto-masqués (pause au survol/focus), conservés dans les notifications et journaux.
- Listes de choix uniformes, infobulles unifiées avec raccourcis, messages d'erreur de mise à jour clairs, sortie des commandes de l'agent fiabilisée.

### Corrigé
- Suppression effective et durable des sessions (y compris importées).
- Accents et sorties longues des commandes, fichiers volumineux sans erreur sèche, approbations du mode Code sans doublon.
- Modèles réellement annoncés par le fournisseur uniquement, licences `khroma` (MIT) et `elkjs` (EPL-2.0) résolues.

## [3.2.0-test.27] — 2026-12-24

### Ajouté
- **Explications et réglages (lot G)** : aides « ? » et textes simples sur le panneau de contexte et les modèles importés ; cartes d'import local regroupées en Caractéristiques / Mémoire et performances / Actions avec explications (famille, quantification, contexte, mémoire estimée, modèle de chat).
- **À propos et licence (lot H)** : page réorganisée en sections (Mises à jour, Projet, Équipe) avec lignes libellé/valeur, licence propriétaire « Tous droits réservés », projet de CLUF FR/EN affiché et fourni dans `docs/fr/cluf.md` / `docs/en/eula.md` + `LICENSE`, page « Licences tierces » générée automatiquement (`app/scripts/licenses-report.mjs`, `docs/licenses-third-party.md`, `app/src/lib/thirdPartyLicenses.ts`) avec détection des licences à vérifier : inventaire final 0 alerte (khroma lue MIT dans son fichier `license`, elkjs duale EPL-2.0 OR GPL-3.0-or-later résolue en EPL-2.0).
- **Signature des installeurs (lot I)** : vérification `signing:check` et script `tauri:build:signed` lisant `TAURI_SIGNING_PRIVATE_KEY` / `_PASSWORD` depuis l'environnement ou les secrets CI (jamais dans le dépôt) ; documentation dans `docs/release.md`. Installeur `3.2.0-test.27` signé avec la clé de mise à jour (`Confluo_3.2.0-test.27_x64-setup.exe.sig`) après vérification que la clé publique correspond au manifeste.

### Vérifié
- Frontend : `tsc --noEmit` OK, 269 tests / 62 fichiers OK ; `release-audit` AUDIT OK.
- App Tauri réelle (WebView2, `release-check.mjs`) : lancement sans erreur, terminal ConPTY du mode Code opérationnel (prompt réel, commande exécutée, sortie affichée).

## [3.2.0-test.26] — 2026-12-24

### Modifié
- **Panneau latéral (lot F)** : sections « Épinglées » et « Sessions récentes » distinctes avec titre en petites capitales contrasté, séparateur, compteur, repli au clic (aria-expanded) et état vide propre à chaque section ; identique en Chat et en mode Code.

### Vérifié
- Frontend : test `Sidebar.test.tsx` (sections, compteurs, repli), suite complète OK ; `tsc`, `eslint`.

## [3.2.0-test.25] — 2026-12-24

### Ajouté
- **Écrans vides Chat et Code (lot E)** : logo animé en particules 3D (WebGL, 20 000 particules) centré — bulle de conversation, terminal « >_ », réseau de fournisseurs, puce de modèle local, micro puis convergence vers le « Y » de Confluo avec dissolution en nuage de grain ; éclairage par normales, couleurs des tokens du thème mises à jour en direct.
- **Interaction** : dispersion au survol proportionnelle à la vitesse du pointeur (rayon, composante Z, tourbillon), retour par ressort amorti à raideur variable, onde de choc au clic ; pause hors focus/onglet ; repli canvas 2D (2 800 particules) puis logo statique sans GPU ; « réduire les animations » = logo statique.
- **Messages d'accueil machine à écrire** : taper/pause/effacer, ordre aléatoire sans répétition, curseur clignotant, arrêt dès la saisie, messages contextuels (mode, projet, modèle, permission), texte complet accessible ; fondu simple avec « réduire les animations ».
- Remplacement des anciennes cartes du mode Code par ces messages + aide « ? » ; indice « Choisissez un dossier de travail » près du sélecteur de projet.

### Vérifié
- Frontend : 268 tests (62 fichiers) dont `empty-hero.test.tsx` ; `tsc` OK, `eslint` 0 erreur.
- Captures réelles `docs/audit/points/21-lotE/` (chat vide, code vide) : titre, messages machine à écrire, aide, indice de dossier ; limite : capture headless sans couche GPU (le canvas n'apparaît pas dans la capture).
- Mesure headless (WebGL logiciel) : ~61 fps sur l'écran vide sans animation lourde, ~15 fps avec simulation 20k particules en SwiftShader (non représentatif d'un GPU réel).

## [3.2.0-test.24] — 2026-12-24

### Modifié
- **Erreurs et avertissements transitoires (lot D)** : disparition automatique selon la gravité (info 5 s, succès 4 s, avertissement 8 s, erreur 10 s) avec barre de progression discrète et **pause au survol et au focus** (toasts et bandeaux de conversation).
- Restent jusqu'à une décision : approbations d'outils, mises à jour prêtes, erreurs bloquantes avec actions (`notifyError` persistant).
- Tout ce qui disparaît reste consultable dans le **centre de notifications** (compteur de doublons dédupliqué) et dans les **journaux** (nouvelle commande `log_client`, journalisation des bandeaux et notifications auto-masqués).
- Bandeaux d'erreur de Chat et de Code remplacés par le composant partagé `TransientAlert` (mêmes délais, pause, barre de progression, enregistrement dans l'historique).

### Vérifié
- Frontend : 264 tests (61 fichiers) dont `notifications.test.ts` (durées, pause/reprise, historique, déduplication), `transient-alert.test.tsx` (3 tests) ; `tsc`, `eslint` 0 erreur.
- Rust : `clippy -D warnings` OK après ajout de `log_client`.

## [3.2.0-test.23] — 2026-12-24

### Ajouté
- **Gros fichiers (lot C)** : métadonnées (`code_file_meta` : taille, type texte/binaire, date, éditable) et lecture par morceaux en lecture seule (`code_read_page`, 64 Ko par page, borné à 128 Ko, sans jamais charger le fichier entier) ; aperçu paginé dans le volet Fichiers (début, morceau précédent/suivant, fin) avec nombre d'octets affichés.
- Actions **« Ouvrir avec l'application par défaut »** et **« Afficher dans le dossier »** (`code_open_file`, `code_reveal_file`).
- **Agent** : `read_file` pagine automatiquement les gros fichiers (streaming ligne par ligne, plafond 200 Ko) et indique au modèle la suite (`offset=…, limit=…`) au lieu d'une erreur sèche ; les fichiers binaires renvoient un message clair avec l'action à faire.

### Corrigé
- Limite de l'éditeur fixée à 512 Kio exactement (une pile 512 Ko est éditable, 512 Ko + 1 octet refusé avec message clair et alternatives).

### Vérifié
- Rust : 25 tests `code::tests` dont fichier texte de 30 Mo paginé, journal de 5000 lignes, binaire, 512 Ko pile, métadonnées et pages ; `clippy`/`fmt` OK.
- Frontend : 258 tests (60 fichiers) dont pagination lecture seule et fichier binaire dans `CodeFilesPanel.test.tsx` ; `tsc`, `eslint` 0 erreur ; capture `docs/audit/points/19-lotC/`.

## [3.2.0-test.22] — 2026-12-24

### Corrigé
- **Sortie des commandes de l'agent (lot B)** : détection du shell réellement utilisé (PowerShell, cmd.exe, bash, sh) et consigne système/shell transmise au modèle dans le contexte ; sorties stdout/stderr lues en octets et décodées (UTF-8 ou page OEM CP850) sans coupure silencieuse ; limite de taille avec message explicite (lignes/octets omis) ; code de sortie toujours affiché ; délai d'expiration (120 s) avec arrêt du processus et de ses enfants ; entrée standard fermée (non interactif) ; aucune fenêtre de console.
- Tests Rust : `dir`, `Get-ChildItem`, `ls` sous bash, commande en échec avec stderr, longue sortie, accents, expiration, commande interactive, consigne système/shell.

## [3.2.0-test.21] — 2026-12-24

### Modifié
- **Étapes conformes à la Trace shadcn (Whole Turn), en Chat et en Code** : résumé du tour dépliable (« Travaillé pendant 2 min 4 s, 1 commande a échoué »), résumés de groupe (« 2 commandes exécutées, 1 a échoué ») et lignes plates sans cadre, avec icône, titre en phrase, description secondaire et états en cours / terminé / erreur / en attente. Les lignes s'ouvrent pendant l'exécution (`open ?? running`) et restent fermées une fois terminées.
- **Détail dans la ligne** : sortie de commande en Code Block, sources, plan/tâches, file d'attente et confirmation ; suppression des cartes « Terminal » séparées ; le texte de l'agent reste placé entre deux listes d'étapes.
- **Mode Code** : bouton « Revenir en bas » en icône seule avec infobulle, placé à droite sans recouvrir le contenu (Chat inchangé).
- **Langue** : validation et persistance de la langue (français par défaut, anglais seulement s'il est choisi), test de parité fr/en sur les écrans Trace.

### Vérifié
- 256 tests frontend (60 fichiers) dont `trace-turn.test.tsx`, `i18n/trace.test.ts`, `ai-task.test.tsx` ; `tsc` OK, `eslint` 0 erreur ; captures avant/après `docs/audit/points/17-lotA/`.

## [3.2.0-test.20] — 2026-12-24

### Ajouté
- **Contenu généré (lot 4)** : composant partagé `ui/code-block.tsx` (nom de fichier ou langage, copier, télécharger avec la bonne extension, défilement horizontal), tableaux Markdown `ui/markdown-table.tsx` (défilement dans le conteneur, tri des colonnes, copie CSV), citation en ligne `ui/inline-citation.tsx` (pastille numérotée `[n]` ouvrant la carte source dans Chat et Code) et arborescence `ui/file-tree.tsx` des fichiers touchés par l'agent en mode Code (statuts ajouté, modifié, supprimé, lu).
- Documentation FR/EN « Contenu généré ».

### Vérifié
- 250 tests frontend (58 fichiers) dont `Markdown.test.tsx` (tri, CSV, citations), `touchedFiles.test.ts` et `file-tree.test.tsx` ; `tsc` et `eslint` sans erreur ; captures avant/après `docs/audit/points/16-lot4/`.

## [3.2.0-test.19] — 2026-12-23

### Corrigé
- **Approbations du mode Code** : suppression du toast d'approbation, carte inline `Confirmation` uniquement.
- **Rendus Chat** : appariement outil/résultat dans un même message (Terminal, Résultats de tests, Sources, Plan, Outil).
- **Code** : détection des commandes de test (`npm test`, `cargo test`, `pytest`, etc.) corrigée.

## [3.2.0-test.18] — 2026-12-23

### Ajouté
- **Rendus par type de tâche (Chat et Code)** : primitive partagée `ui/trace.tsx` ; composants `AiReasoning` (raisonnement + chaîne de pensée), `AiSources`, `AiTool`, `AiTerminal`, `AiTestResults`, `AiPlan`/`AiTask`, `AiQueue`, `AiConfirmation` avec états en cours / terminé / erreur / en attente.
- Intégration dans `CodeTranscript`, `CodeView` (file d'attente + approbation inline) et `MessageItem` sans changer la structure de la conversation Chat.

## [3.2.0-test.17] — 2026-12-23

### Ajouté
- **Sélecteur de projet du mode Code** : bouton « Sélectionner un projet » (nom + infobulle chemin complet), menu Popover/Command avec « Parcourir cet ordinateur… », projets récents locaux (recherche, branche Git, épinglage, retrait), glisser-déposer, raccourci `Ctrl+Maj+O`.
- **Validation backend `code_validate_workspace`** : existence, lisibilité, normalisation `paths.rs` sans `\?\`, détection racine de disque / dossier utilisateur, confirmation en session active.

## [3.2.0-test.16] — 2026-12-23

### Modifié
- **Listes de choix uniformes** : composant partagé `ui/list-select.tsx` (Popover Radix + Command cmdk), tailles `sm`/`md`/`lg`, champ tronqué + infobulle, menu à la largeur du champ (max 28 rem, hauteur max 16 rem), libellés longs sur 2 lignes, recherche dès 8 options, nettoyage des libellés redondants.
- Migration des 18 `<select>` (Voix, Modèles locaux, Providers, Apparence, Agents, MCP, Diagnostics, Mises à jour) ; suppression du composant natif `Select`.

## [3.2.0-test.15] — 2026-12-23

### Ajouté
- **Terminal PTY réel** : `terminal.rs` réécrit avec `portable-pty` (ConPTY Windows), redimensionnement réel, test shell echo sur vrai PTY.
- **Agent free-pi / pi CLI** : modèle d'agent `free-pi (pi CLI)` dans le catalogue du mode Code.
- **Recherche web Chat pour modèles locaux** : bouton globe dans l'en-tête Chat, commande `web_search_query`, contexte injecté au prompt système (`extra_system`).
- **Finitions** : `ui/progress.tsx`, barres du panneau de contexte migrées, CSS largeurs intermédiaires et tactile.

### Vérifié
- 158 tests Rust desktop (PTY réel inclus), `clippy`/`fmt` OK, tests frontend OK ; limite réelle constatée : `pi` CLI échoue en 404 `freepicli/deepseek-v4.1-flash` (catalogue free-pi annonce `deepseek-v4.1-flash`).

## [3.2.0-test.13] — 2026-12-23

### Modifié
- **Messages d'erreur de mise à jour** : les erreurs techniques brutes (signature Minisign, JSON, réseau) ne sont plus affichées ; messages clairs pour signature invalide, empreinte SHA-256 invalide, manifeste corrompu, réseau et installation ; cause détaillée dans les journaux et bouton **Voir les journaux** dans les toasts et le panneau À propos.
- **Bouton « Ignorer »** de la notification de mise à jour : ferme uniquement la notification, la version reste proposée aux vérifications suivantes (plus de blocage par `ignoredVersion`).
- **Documentation FR/EN** : canal stable/test, format des manifestes, comportement en cas d'échec, SmartScreen pour l'installateur non signé ; procédures de sécurité (jeton fine-grained, clé de signature).

### Vérifié
- Tests `update::` (9, dont `friendly_check_error_hides_technical_details`), tests frontend `updates.test.ts` et `DiagnosticsTab`, `clippy`, `fmt`, `tsc` OK.

## [3.2.0-test.12] — 2026-12-23

### Ajouté
- **Journalisation des mises à jour** : vérification, version disponible, téléchargement, signature et empreinte SHA-256 vérifiées, installation et échecs écrits dans le journal fichier externe (`logs/confluo.log`), sans secret.
- **Validation réelle du canal Test** : préversion `v3.2.0-test.12` publiée dans le dépôt public (`Confluo_3.2.0-test.12_x64-setup.exe`, signature `.sig`, `latest.json`, `SHA256SUMS.txt`) et manifeste `site/manifests/test.json` déployé sur GitHub Pages.
- **Surcharges de diagnostic** : `CONFLUO_UPDATE_MANIFEST_BASE` et `CONFLUO_UPDATE_RELEASES_API` permettent de pointer la vérification vers un serveur local pour tester manifeste corrompu et signature invalide.

### Vérifié
- Parcours réel depuis la version installée `3.2.0-test.11` : détection de `3.2.0-test.12`, notes, téléchargement avec progression, vérification signature + SHA-256, installation au redémarrage ; échecs signature invalide et manifeste corrompu avec conservation de la version ; preuves dans `docs/audit/points/07-lotA-validation-mises-a-jour.md`.

## [3.2.0-test.11] — 2026-12-23

### Ajouté
- **Rapport d'audit « Ce qu'il reste à faire »** sur test.10 : `docs/audit/points/05-audit-test10.md` (tableau statut/preuve/priorité/effort, classement et plan de livraison).
- **Messages** : heure relative au survol/focus avec infobulle de date complète (`formatFullDate`), actions Réessayer / Modifier / Copier avec infobulles unifiées et libellés accessibles, visibles au tactile (`@media (hover: none)`).
- **Mises à jour** : manifestes par canal `stable`/`test` à adresse stable GitHub Pages (`manifests/{stable,test}.json`), validation stricte du manifeste, releases sans manifeste ignorées (recherche de la plus récente éligible), canal Test par préversion (`--prerelease`), absence de version affichée comme information, erreurs réservées aux vrais incidents avec cause, Réessayer et Voir les journaux ; workflow de publication mis à jour (manifeste de canal + notes + CHANGELOG dans le dépôt public).
- **Journaux fichier externes** : `<données>/logs/confluo.log` rotatif (5 fichiers × 2 Mio), horodatage/niveau/composant, masquage des secrets et chemins personnels, intégration des sorties `llama-server`, MCP, agents et commandes, niveau de détail réglable (`AppSettings.logLevel`), boutons Ouvrir le dossier des journaux et Exporter un rapport de diagnostic.
- **Mémoire** : commande `memory_report` et affichage Diagnostics → Mémoire par composant (application, WebView2, moteur local par modèle, MCP, RAM), chargement paresseux des réglages/palette, fenêtrage des longues conversations (120 messages), libération du modèle Whisper après 5 min d'inactivité, serveurs MCP lancés à la demande.

### Modifié
- **Centre de notifications** : titre sur une ligne tronqué avec infobulle, actions en boutons icônes avec infobulles, largeur minimale `min(20rem, 100vw)`, requêtes de conteneur pour resserrer l'en-tête.
- `local_update_model_config`/`local_load_model` et mock associés conservent les options (modèle de chat, échantillonnage, mémoire).

### Vérifié
- 157 tests Rust desktop (3 ignorés), 26 core, 28 store, 19 providers, 23 contrat serveur, 9 CLI ; 52 fichiers / 222 tests frontend ; `tsc`, `eslint` 0 erreur, `clippy --all-targets -D warnings`, `fmt --check` OK ; `release-audit` AUDIT OK, `release-check` RELEASE OK ; mémoire mesurée avant/après (~3 177 Mo → ~2 890 Mo avec modèle local, ~−41 % pour l'application seule, MCP au démarrage 3 → 0) ; détail `docs/audit/points/06-corrections-test11.md`.

## [3.2.0-test.10] — 2026-12-23

### Ajouté
- **Modèles locaux — compatibilité et qualité des réponses (point 4)** : détection de la famille de modèle de chat depuis le GGUF (ChatML/Qwen, Llama 3, Llama 2, Mistral, Gemma, Phi, brut), modèle Jinja de repli et option `--jinja`, choix manuel par modèle (rechargement automatique du moteur si le modèle de chat change).
- **Échantillonnage par famille** (température, top_p, top_k, pénalité de répétition), surcharges par modèle transmises au moteur local uniquement (`LOCAL_LLAMA`), séquences d'arrêt de la famille + jeton EOS lu sur `/props`.
- **Nettoyage des réponses et de l'historique locaux** : filtre de flux retirant les jetons spéciaux et marqueurs de rôle (même coupés entre deux fragments), arrêt propre sur marqueur, historique assaini avant envoi.
- **Chargement en mode dégradé** : vérification mémoire (modèle + modèles déjà chargés) avant lancement, erreur `memory_insufficient` avec confirmation dans l'interface puis chargement forcé, badge « mode dégradé » et contexte réellement chargé (`n_ctx` lu du moteur).
- **Retours de fin de génération** : raison d'arrêt (`stop`, `length`, `manual`, `error`, `context_full`, `stop_sequence`), avertissement « limite de jetons atteinte » conservé avec le texte partiel, bandeau « contexte réduit automatiquement » (nombre de messages retirés/tronqués).

### Modifié
- **Budget de contexte local** : le prompt système et les derniers échanges sont conservés en priorité (les vieux messages partent d'abord, le système n'est abrégé qu'en dernier recours) ; la troncature tient compte du suffixe et ne boucle plus ; contexte minimal 2048 jetons (au lieu de 512).
- **Réglages → Modèles locaux** : sélecteur de modèle de chat, champs d'échantillonnage, badge du modèle de chat détecté, contexte effectif réellement chargé et état dégradé.

### Vérifié
- 150 tests Rust desktop (dont 5 `local_prompt`, 2 `local` options/modèle de chat, 2 `chat` assainissement/raisons d'arrêt, budget Qwen 7B/3B/4k), 26 core, 28 store, 52 fichiers / 220 tests frontend, `tsc` OK, `eslint` 0 erreur, `cargo clippy --all-targets -D warnings` et `cargo fmt --check` OK ; détail `docs/audit/points/04-modeles-locaux-fiabilite.md`.

## [3.2.0-test.9] — 2026-12-22

### Ajouté
- **Mises à jour automatiques (point 3)** — mécanisme Tauri v2 Updater, releases publiques du dépôt `KonquerorK/confluo-releases`, canaux `stable` et `test` (`AppSettings.updates`), vérification au lancement puis toutes les 6 h et contrôle manuel dans Réglages → À propos.
- **Toast de mise à jour** (Mettre à jour / Plus tard / Ignorer cette version), téléchargement en arrière-plan avec progression (`update:progress`), vérification de la signature Minisign et de l'empreinte SHA-256 (`SHA256SUMS.txt`), installation au redémarrage ; en cas d'échec la version actuelle est conservée avec un message clair.
- **Backend `update.rs`** : résolution des releases stable/test, sélection du manifeste `latest.json` et des sommes, notes localisées FR/EN, vérification SHA-256 et Minisign (tests avec version plus récente simulée et signature invalide).

### Vérifié
- 141 tests Rust desktop (5 tests `update::`), 4 tests store `types::`, tests frontend `updates.test.ts` (3 tests) ; captures `docs/audit/points/03-mises-a-jour.png` et `03-mise-a-jour-toast.png` ; détail `docs/audit/points/03-mises-a-jour.md`.

## [3.2.0-test.8] — 2026-12-22

### Ajouté
- **Plusieurs modèles locaux chargés simultanément (point 2)** : chaque modèle a son propre processus `llama-server` (port, contexte, journaux, sans fenêtre de console) ; un proxy local route `/v1/*` selon le modèle demandé et agrège `/v1/models`.
- **Réglages locaux globaux** : `maxLoaded` (1 par défaut, 1 à 8) et `unloadPolicy` (`lru` par défaut ou `manual`) dans `AppSettings`, validés et affichés dans Réglages → Modèles → Import local.
- **Cycle de vie par modèle** : `keepLoaded` (garder en mémoire, rechargé au démarrage), `idleTimeoutSecs` (déchargement après inactivité réglable), déchargement manuel, reaper toutes les 10 s.
- **Interface** : section « Modèles chargés » (N / max, mémoire utilisée, état, bouton Décharger), badge d'état par modèle, avertissement mémoire avant chargement supplémentaire sans le bloquer.

### Vérifié
- 136 tests Rust desktop (dont multi-modèles LRU/keep/manuel/redémarrage, reaper d'inactivité, routage proxy), 4 tests store, 217 tests frontend (51 fichiers), `tsc` OK ; capture `docs/audit/points/02-multi-modeles.png` et détail `docs/audit/points/02-multi-modeles.md`.

## [3.2.0-test.7] — 2026-12-22

### Ajouté
- **Contexte des modèles locaux adapté (point 1)** : métadonnées GGUF étendues (couches, têtes KV, dimensions), estimation du cache KV et de la mémoire (RAM disponible + VRAM via nvidia-smi), contexte suggéré selon la mémoire, réglable par modèle (`contextSize`) et appliqué à llama-server (`-c`).
- **Budget de jetons avant envoi** : répartition prompt système / outils / historique / message mesurée par `budget.rs` et affichée au-dessus de la saisie (`context_preview`, `ContextBudgetBar`).
- **Réduction automatique** : prompt système abrégé, outils filtrés par budget (intégrés puis MCP), historique tronqué en gardant les derniers échanges ; relance unique allégée en cas de dépassement (outils MCP retirés, 2 derniers messages).
- **Actions de dépassement** : Augmenter le contexte et recharger, Désactiver des outils (mode Code), Résumer la conversation, Réessayer ; l'erreur brute de llama.cpp est classée (`ContextTooLong` / `context_overflow`) et remplacée par un message clair.
- **Indicateur mémoire** avant chargement et bouton Décharger dans Réglages → Modèles → Import local.

### Vérifié
- 133 tests Rust desktop (dont budget Qwen 7B/3B, petit modèle 4k, avec/sans outils MCP ; métadonnées GGUF réelles), 26 tests core, 216 tests frontend (51 fichiers), `tsc` OK ; capture `docs/audit/points/01-contexte-local.png` et détail `docs/audit/points/01-contexte-local.md`.

## [3.2.0-test.6] — 2026-12-22

### Modifié
- **Étape 2 de la migration du design — infobulles unifiées (shadcn Tooltip, variante Radix)** : remplacement de toutes les infobulles `data-tip` et des aides des boutons/icônes par le composant `Tip` (portail, détection des collisions, survol et focus clavier, délai 350 ms).
- **Raccourcis clavier dans les infobulles** via `Kbd` : barre latérale, panneau de contexte, dictée, arrêt, nouvelle conversation, recherche, réglages.
- **Nettoyage** : styles CSS `data-tip` retirés de `globals.css` ; les titres natifs restants ne concernent que les textes tronqués ou non interactifs.

### Vérifié
- 215 tests frontend (51 fichiers), 10 parcours utilisateur, audit de 29 vues (0 erreur console, 0 débordement, 0 échec de contraste) ; captures avant/après et détail dans `docs/audit/migration/02-tooltips.md`.

## [3.2.0-test.5] — 2026-12-22

### Modifié
- **Étape 1 de la migration du design — notifications en toasts shadcn (variante Radix)** : pile en bas à droite (4 maximum), fermeture Échap / F8 / balayage, centre de notifications et cloche inchangés ; la pile remonte automatiquement au-dessus de la zone de saisie (Chat et mode Code) pour ne jamais la masquer.
- **Approbations du mode Code en toast persistant** : Autoriser / Toujours pour ce dossier / Refuser + motif de refus optionnel ; erreur d'approbation notifiée en toast ; la carte au-dessus de la saisie est retirée.
- **Erreurs de voix en toast** : aucune voix installée → toast persistant avec action « Ouvrir les réglages Windows » ; autres échecs TTS en toast.
- **Bibliothèque** : shadcn/ui variante Radix conservée (Toast Radix déprécié par shadcn au profit de Sonner, gardé pour l'unicité de la pile).

### Vérifié
- 215 tests frontend (51 fichiers), 10 parcours utilisateur, audit de 29 vues (0 erreur console, 0 débordement, 0 échec de contraste sur 2 655 textes) ; captures avant/après et détail dans `docs/audit/migration/01-notifications.md`.

## [3.2.0-test.4] — 2026-12-22

### Modifié
- **Retour au design 3.2.0-test.2** (branche `design/retour-test2`) : apparence, mise en page, barre latérale fixe, zone de saisie, réglages, historique, mode Code, infobulles natives (`data-tip`) et notifications en haut à droite rétablis. Les composants shadcn/AI Elements de la `test.3` (`toast`, `tooltip`, `kbd`, `trace`, `message`, `message-scroller`, `resizable`, `combobox`, `FontPicker`) sont retirés ; la migration reprendra composant par composant après validation.

### Conservé
- **Fonctions de la `test.3` avec la présentation `test.2`** : approbations du mode Code au-dessus de la saisie (Autoriser / Toujours pour ce dossier / Refuser + motif), avertissement « modèle non agentique » et ses trois options, date relative et actions Réessayer / Modifier / Copier sur les messages utilisateur en Chat et en mode Code, avertissement non bloquant si une session importée est active ailleurs, mention « Clé API requise » pour les modèles sans clé, bouton « Ouvrir les réglages Windows » sans voix installée.
- **Toute la logique de la `test.3`** : backend Rust, `app/src/lib`, i18n, tests (suppression des sessions importées, changement de modèle, import de sessions, flux/Stop/historique, dictée, raccourcis, notifications, MCP, polices, thèmes).

### Vérifié
- 51 fichiers de tests frontend (215 tests) et tests Rust OK ; audit de 29 vues (0 erreur console, 0 débordement, 0 échec de contraste sur 2 808 textes) ; 10 parcours utilisateur ; captures et liste de contrôle dans `docs/audit/retour-test2/`.

## [3.2.0-test.3] — 2026-12-22

### Ajouté
- **Toasts shadcn (Radix Toast)** : toutes les notifications s'affichent en bas à droite de la fenêtre (info, succès, alerte, erreur), empilées proprement, accessibles au clavier (F8, Échap, balayage) ; le centre de notifications reste l'historique complet. Les demandes d'approbation du mode Code (Autoriser / Toujours pour ce dossier / Refuser + motif optionnel), l'avertissement « modèle non agentique » (3 actions) et l'erreur de voix sont des toasts persistants avec actions.
- **Infobulles unifiées (Radix Tooltip)** : un seul style partout (portail, gestion des collisions, jamais coupé par le bord — cloche du centre de notifications incluse), raccourcis clavier affichés avec `Kbd`.
- **Mode Code — actions sur les messages utilisateur** : date relative, Réessayer, Modifier, Copier (même design qu'en Chat) ; Réessayer et Modifier relancent le tour.
- **Trace des étapes (shadcn Trace, modèle « Whole Turn »)** : la carte « N étapes · Terminé » est remplacée par une ligne de résumé discrète (« A lu 4 pages, recherche sur le web effectuée et 2 étapes de plus ») avec chevron, shimmer en cours, état erreur, sources, commandes et fichiers modifiés ; même résumé dans les réponses Chat comportant des outils.
- **Design système shadcn (variante Radix)** : `Toast`, `Tooltip`, `Kbd`, `Trace`, `Message`, `MessageScroller`, `Resizable` (barre latérale redimensionnable, largeur mémorisée), `Combobox` (Popover + Command, hauteur uniforme) ; Popover « Police et taille » avec import de police personnalisée.
- **Voix** : aucune voix installée → toast persistant avec action « Ouvrir les réglages Windows » (`ms-settings:speech`) à la place du bandeau d'erreur ; lecture automatique fiabilisée.

### Corrigé
- **Suppression d'une session importée (« too many levels of trigger recursion »)** : la cause réelle était la cascade récursive `ON DELETE CASCADE` sur une chaîne `parent_id` de plus de 1000 messages (session CLI de 1300 messages). La chaîne est cassée avant suppression ; les triggers hérités sont supprimés au démarrage sur toute la base (toutes tables), la migration 4 est appliquée aux bases existantes (vérifié par test). Un avertissement non bloquant signale quand le fichier d'origine a été modifié récemment (session encore utilisée ailleurs) ; l'original n'est jamais touché et la session supprimée ne revient pas après redémarrage.
- **Changement de modèle (« Only deepseek-v4.1-flash is supported »)** : seuls les modèles réellement annoncés par `/v1/models` du fournisseur sont proposés (le catalogue free-pi importé ne pollue plus le sélecteur) ; les modèles d'un fournisseur sans clé sont visibles mais signalés « Clé API requise » et ne sont jamais sélectionnés ; chaque requête utilise le fournisseur, l'URL, la clé et l'identifiant du modèle sélectionné ; les refus du fournisseur sont traduits en messages clairs (modèle non accepté, outils non supportés, modèle inconnu, clé invalide, quota).

### Connu
- Aucune voix de synthèse n'est installée sur la machine de test : la voix de secours intégrée n'est pas embarquée (pas de moteur TTS local sans dépendance supplémentaire) ; le toast ouvre les réglages Windows pour en installer une.
- Le redimensionnement de la barre latérale est désactivé sous jsdom (tests) mais actif dans l'application.

## [3.2.0] — 2026-12-21

### Ajouté
- **Sessions free-pi / pi / Rovo Dev importées en mode Code** : bouton d'import dans l'en-tête du mode Code, aperçu avant import (destination Mode Code, source, dossier de travail, modèle, messages, appels d'outils, fichiers modifiés, mention que les originaux ne sont pas touchés), copie indépendante avec tags `code`, `imported`, `import:<source>:<id>`, `ws:<cwd>`, modèle et éditions (diffs) repris ; repère discret « Importée · source » dans l'historique Code.
- **Migration au démarrage** : les sessions importées classées en Chat par les versions précédentes sont reclassées en Code, sans perte de données.
- **Mise à jour automatique** : plugin Tauri updater configuré vers le dépôt public des releases (`latest.json` signé).
- **Import de sessions partout** : boutons Fichiers… / Dossier… (sélecteurs natifs), glisser-déposer `.jsonl`/`.json`, aperçu avant import, accessible depuis la barre latérale Chat et Code et Réglages → Données ; sources originales jamais modifiées.
- **Dictée locale robuste** : états téléchargement → vérification → initialisation → prêt → erreur, délais d'expiration (90 s d'inactivité, 15 min au total), boutons Réessayer et Vider le cache du modèle.
- **Modèle de dictée importé** : vérification de compatibilité Whisper ONNX (architecture, tokenizer, encodeur/décodeur, quantification, taille, langues), rapport clair compatible / non compatible, copie indépendante et chargement hors ligne depuis le disque.
- **Notifications unifiées** : infos, succès, alertes et erreurs avec icônes/couleurs distinctes, pile limitée à 4, durée selon la gravité (erreurs persistantes), barre de progression, regroupement des doublons, actions Réessayer / Copier les détails / Ouvrir les logs, centre de notifications consultable (cloche, Échap, tout lire/effacer).
- **Raccourcis personnalisables** : nouvelle conversation, recherche, palette, Chat/Code, barre latérale, contexte, arrêt, dictée, modèle suivant/précédent, réglages ; capture de combinaison, refus des conflits et raccourcis système, réinitialisation par action ou globale.
- **Journaux applicatifs** : onglet Diagnostics → Journaux de l'application (processus MCP, agents, commandes, moteur local, voix ; sorties et erreurs expurgées) et indicateur discret d'activité en arrière-plan.

### Amélioré
- **Bouton Stop** : annulation de bout en bout (réseau et tâche backend, cloud et local), état « Arrêt en cours… », puis « Génération interrompue. » ; le texte déjà produit est conservé ; arrêt possible pendant l'envoi ; plus d'état bloqué ni de chunk tardif après la fin.
- **Historique** : la conversation est enregistrée et listée dès l'envoi du premier message (même si la génération est arrêtée, échouée ou en cours).
- **Suppression multiple** : un seul appel groupé, échec partiel détaillé avec bouton « Réessayer les N restantes ».
- **Lecture vocale (SAPI, Windows)** : texte lu en UTF-8, message explicite quand aucune voix n'est installée, arrêt de la lecture lors d'un nouvel envoi, d'une régénération ou d'un changement de voix.
- Indicateur « Modèle changé » retiré du fil de chat (journalisé uniquement).
- **Clé API free-pi en mode Code** : le test de connexion sonde un appel de chat réel (un `/models` public ne prouve pas que la clé est acceptée) et affiche statut, fournisseur, URL et détail sans jamais montrer la clé ; bouton « Tester la connexion » par fournisseur et message complet sous le fournisseur.
- **Fenêtres de console noires** : tous les processus externes (MCP, agents ACP/CLI, commandes Code, moteur local, voix, terminal) sont lancés sans console visible sous Windows (`CREATE_NO_WINDOW`) tout en conservant leurs flux ; sorties et erreurs capturées dans le journal applicatif.

### Corrigé
- **Suppression de l'historique** : suppression explicite des messages, de l'index FTS et des événements Code dans une transaction, vérification en base de l'absence de résidu, jetons `deleted_imports` (une session supprimée n'est ni reproposée ni recréée), erreur précise avec bouton **Réessayer**. L'original d'une session importée n'est jamais modifié.
- **« database is locked » (code 5)** : suppression multiple en une seule transaction `BEGIN IMMEDIATE`, file d'écriture unique, WAL + `busy_timeout` 30 s, pool réduit à 4 connexions, écritures de streaming sérialisées (plus de ligne FTS orpheline en cas de suppression concurrente).
- Import de sessions atomique en une transaction : un échec ne laisse aucune donnée partielle et ne modifie jamais les fichiers sources.
- **Migrations SQL** : fins de ligne normalisées en LF (`.gitattributes`) et vérifiées par l'audit de release — le checksum SQLx reste identique entre Windows et la CI, les empreintes héritées CRLF sont normalisées au démarrage et les bases existantes 3.1.0 sont migrées sans erreur.

### Problèmes connus
- L'interface de mise à jour automatique (bouton « Rechercher une mise à jour ») n'est pas encore exposée ; le manifeste `latest.json` est publié pour les intégrations futures.
- Le comportement de la lecture vocale dépend des voix SAPI installées sur Windows.

### Mise à niveau
- Mise à jour depuis 3.1.0 sans action : la base SQLite est migrée automatiquement (migration `0003_deleted_imports.sql`) et les sessions importées héritées sont reclassées en Code au premier démarrage.

## [3.1.0] — 2026-12-20

### Ajouté
- **Mode Code — limite d'étapes configurable** : réglage **Réglages → Général → Étapes max de l'agent** (défaut 60, 8–200, validation 4–500 côté Rust, `maxSteps`), bouton **Continuer** après arrêt `limit`/`loop`, détection des boucles inutiles (3 lots d'appels d'outils identiques consécutifs) et fin `error` distincte d'une limite.
- **Diagnostics d'authentification** : erreurs `AuthMissing { provider }` et `AuthRejected { status, provider, url, detail }` (sans clé), nettoyage des clés collées (`normalize_secret`), test de parité entre test d'aptitude et chat.
- **Dictée hors ligne** : WASM ONNX Runtime embarqués localement (`app/public/ort/`), versions épinglées, message d'erreur explicite en cas de backend indisponible.
- **Téléchargements** : boîte de dialogue native « Enregistrer sous », écriture par blocs de 64 Kio avec progression, toast global, annulation et confirmation du chemin.
- **Thème automatique** : choix manuel clair/sombre prioritaire, migration des réglages hérités, contrôle segmenté Sombre/Clair/Automatique et planification horaire séparée.
- **CLI bilingue** : internationalisation français/anglais (`--lang fr|en`, variable `CONFLUO_LANG`), aide et messages traduits.
- **Historique** : sélection multiple, épinglage et suppression en lot.
- **Menus déroulants** refondus (animation, ancrage, focus accent, groupes et radios).

### Amélioré
- Sélecteur d'effort de réflexion disponible en Chat et en mode Code pour les modèles de raisonnement.
- Zone de recherche des modèles agrandie (popover plus large, champ 44 px).
- Champ « E-mail de profil » retiré de l'interface (conservé dans le schéma pour compatibilité).

### Corrigé
- Fenêtre noire au démarrage corrigée (`freezePrototype` maintenu à `false`).
- Version unique `3.1.0`, auteur `The Konqueror`, builds dev et installés isolés (`dev.confluo.desktop` / `com.confluo.desktop`).

### Documentation
- Guide utilisateur complet (`docs/guide/`) : installation, providers, modèles locaux, mode Code, MCP, dictée, thèmes, téléchargements, CLI, dépannage.

### Version et installateur
- Installateur Windows : `Confluo_3.1.0_x64-setup.exe` (15,40 Mio), vérifié `RELEASE OK` via `app/scripts/release-check.mjs` (DOM monté, 0 erreur console, capture `docs/audit/after/release-3.1.0.png`).

## [3.0.2] — 2026-12-20

Regroupe les livraisons 3.0.0, 3.0.1 et 3.0.2.

### Étape 5 — Réglages (ref-1) et page Apparence
- **Thèmes** : grille en cartes à aperçu (rectangle aux couleurs du thème + 3 points accent/neutre/clair, nom centré, bordure d'accent et halo sur la sélection), groupée *Confluo* (12 palettes), *Classiques* (14 nouvelles palettes : Catppuccin Mocha/Macchiato/Frappé/Latte, Nord, Nord Light, Dracula, Tokyo Night, Gruvbox Dark/Light, Solarized Dark, One Dark, Rosé Pine, Ayu Dark — 26 au total, CSS sombre + clair, contrastes AA vérifiés par `appearance.test.ts`) et *Mes palettes*, avec carte finale **+ Créer ma palette** qui ouvre l'éditeur 1–3 couleurs.
- **Accent** : 32 pastilles (anneau sur la sélection) + sélecteur de couleur personnalisé + champ hexadécimal validé en direct.
- **Thème automatique** : désactivé / selon le système / selon l'heure (heures de début et de fin, plage gérant minuit, réévaluation chaque minute) — nouveaux champs `autoTheme`, `autoDarkStart`, `autoDarkEnd` (Rust + contrat + mock, validation 0–23).
- **Réglages** : navigation verticale à icônes avec entrée active en pastille teintée par l'accent ; nouvelles pages **Raccourcis**, **Données** (dossier de données, copie, build dev/version installée) et **À propos** (version, auteur, licence) alimentées par la commande `app_info`.
- Vérifié : `typecheck`, `lint`, 152 tests frontend, captures `app/scripts/v3-step5-shots.mjs` (27 cartes de thèmes, 32 pastilles, sélecteur couleur, accent appliqué en direct, thème clair, page À propos, 0 erreur console).


### Étape 4 — Zone de saisie (ref-2) et dictée
- **Anatomie ref-2** (`Composer.tsx`) : conteneur arrondi 22 px, fond surface, bordure discrète + halo d'accent au focus ; bouton **`+`** simple à gauche (menu fichiers/dossier), icône **onde sonore** réservée (désactivée, infobulle « bientôt »), **micro** (dictée), **bouton d'envoi carré arrondi accent** (flèche blanche) qui devient **Stop** pendant une génération ; pièces jointes animées (`cf-enter`), surcouche de dépôt à bordure pointillée pulsée.
- **Ligne sous la zone** : mention « Les modèles peuvent faire des erreurs… » à gauche, **modèle + niveau de réflexion** à droite (hors conteneur) ; indice « Entrée pour envoyer » supprimé de l'affichage (infobulle du bouton d'envoi).
- **Dictée** : la zone devient une **barre d'enregistrement** (pastille pulsée, **onde sonore réelle** via AnalyserNode, minuteur, ✕ annuler, ✓ valider) ; état « Transcription… » avec balayage ; texte inséré au curseur ; erreurs micro/transcription affichées dans le composer.
- **Brouillons** par conversation (`confluo.draft.chat:<id>` / `code:<id>`, debounce 400 ms, restaurés à l'ouverture, effacés à l'envoi).
- Colonne du chat alignée sur le mode Code (`max-w-[44rem] px-6`).
- Tests : 3 nouveaux tests Composer (brouillon, ligne mention+modèle sans indice permanent, barre d'enregistrement avec annulation) ; captures `app/scripts/v3-step4-shots.mjs` ; 152 tests frontend verts.
- **Icônes** : retour à **lucide-react** (Phosphor retiré sur retour utilisateur) — tout `components/icons.tsx` supprimé, imports directs rétablis (36 fichiers).


### Corrigé — 3.0.1 (fenêtre noire de la version installée)
- **Cause** : `app.security.freezePrototype: true` (Tauri) fige `Object.prototype` ; le code de `@xterm/xterm` chargé au démarrage fait `KeyCode.toString = …`, ce qui lève `TypeError: Cannot assign to read only property 'toString'` et empêche React de monter (fenêtre noire). Reproduit via WebView2 en débogage distant (`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS=--remote-debugging-port=9223`).
- **Correctif** : `freezePrototype` passé à `false` (la CSP et les capabilities restent en place) ; release vérifiée : DOM rendu, aucune erreur console bloquante, capture `docs/audit/after/release-3.0.1.png`.
- **Isolation renforcée** : le dossier de données dépend désormais du type de build — version installée `%LOCALAPPDATA%\Lavaley\Confluo\data`, builds de dev/test `%LOCALAPPDATA%\Lavaley\Confluo Dev\data` (`confluo_store::dev_data_dir`, `CONFLUO_DATA_DIR` prioritaire).
- **Auteur** : `The Konqueror` partout (Cargo `authors`, `publisher`, `copyright`, `author` npm, pied des Réglages).
- **Installateur** : `target/release/bundle/nsis/Confluo_3.0.1_x64-setup.exe`.

### Version, auteur et version publiée
- **Version 3.0.1** dans `Cargo.toml`, `app/package.json`, `tauri.conf.json` et `tauri.release.conf.json` ; **auteur The Konqueror** (`authors` Cargo, `publisher`/`copyright` Tauri, ligne « Confluo 3.0.1 · par The Konqueror » en pied des Réglages via `__APP_VERSION__`).
- **Version installable isolée** : `npm --prefix app run tauri:build` passe `src-tauri/tauri.release.conf.json` (identifiant `com.confluo.desktop`, NSIS par utilisateur, menu Démarrer « Confluo ») ; les builds de dev/test conservent `dev.confluo.desktop` — dossiers de données (`%APPDATA%`), installation (`%LOCALAPPDATA%\Programs\Confluo`) et entrées de désinstallation distincts, aucune interférence une fois l'app installée.

### Étape 3 — Fondations UI : icônes et stack
- **Phosphor Icons** (`@phosphor-icons/react` 2.1.10) remplace `lucide-react` (désinstallé) : point d'entrée unique `app/src/components/icons.tsx` (92 noms historiques mappés sur l'icône Phosphor équivalente, `PanelRight` en miroir), `IconContext` global (taille 24, graisse `regular`), 36 fichiers migrés.
- Décision de stack documentée dans `docs/decisions/ui-stack.md` : Phosphor adopté, primitives Radix conservées (pas de migration Base UI/Cilo), spike assistant-ui à l'étape 4.
- Vérifié : `typecheck`, `lint`, `vite build`, 149 tests frontend, alignement ALIGNEMENT OK et capture écran (icônes homogènes 14–16 px).

### Étape 1 — Mode Code : communication et modèles non agentiques
- **Aptitude agentique** (`providers/src/capabilities.rs`) : `agent_grade(model, capabilities)` renvoie `agentic | partial | none | unknown` avec sa source (`metadata`, `table`, `manual`, `probe`) ; table de repli des petits modèles locaux fragiles (llama3.2 1b/3b, qwen2.5 ≤3b, gemma2 2b/9b, phi3 mini, tinyllama) → `partial` ; `is_no_tools_error` reconnaît les 400 « does not support tools / function calling » des providers.
- **Sélecteur de modèle** : badge Agentique / Partiel / Sans outils / Inconnu sur chaque modèle (partout, Chat et Code), tri « agentiques d'abord » en mode Code, pied du sélecteur avec source du verdict, bouton **Tester l'aptitude agent** (test actif : requête minuscule avec l'outil factice `get_time`, verdict `agentic` / `partial` / `none` mis en cache disque `<data_dir>/model_probes.json`, commande `probe_model_tools`) et surcharge manuelle **Ce modèle gère les outils** (`set_model_tool_override`, persistée dans `model_overrides.json`).
- **Mode Code — repli sans outils** : bannière discrète au-dessus de la zone de saisie pour les modèles `none` ou `partial` (« Ce modèle ne sait pas utiliser d'outils » / « Ce modèle gère mal les outils ») avec actions **Choisir un modèle agentique** (3 meilleurs modèles disponibles), **Continuer en mode conversation** et **Outils par prompt (expérimental)** ; choix mémorisé par modèle (`localStorage`).
- **Boucle d'agent** (`code.rs`) : `ToolMode` `Native | Conversation | Prompt` transmis par `code_send(toolMode)` ; en mode conversation le provider ne reçoit aucun outil, l'historique d'outils est retiré et le prompt système injecte le contexte projet ; une erreur provider 400 « ne supporte pas les outils » déclenche automatiquement le repli sans message d'erreur rouge (événement `notice` `no_tools_fallback`, réponse reçue) ; le mode « outils par prompt » analyse les blocs JSON ```json {tool, input}``` du modèle avec validation stricte et avis `invalid_tool_json` si le format est invalide.
- **Test actif automatique** : lancé une fois en arrière-plan en mode Code pour les modèles dont l'aptitude n'est qu'estimée (`gradeSource: table`).
- **Tests** : provider simulé (outils acceptés, 400 sans outils → repli silencieux, appel d'outil JSON valide exécuté, JSON invalide → `notice` sans plantage), verdicts du test actif (`probe_tests`), bannière et mode conversation (CodeView), aptitude agentique (`capabilities`).

### Étape 2 — Mise en page : colonne centrée et panneau en carte
- **Colonne unique** : messages et composer partagent une seule colonne `mx-auto w-full max-w-[44rem] px-6` centrée dans l'espace libre entre la barre latérale et le panneau (`CodeView` : `data-code-main`, `data-code-column`, `data-code-composer`) ; le composer ne peut plus toucher le panneau.
- **Panneau = carte flottante** : marge 16 px côté chat et 8 px côté fenêtre, coins arrondis 16, bordure fine, fond `surface`, ombre douce ; poignée de redimensionnement dans la gouttière ; largeur par défaut 380 px, bornes 300–480 px (mémorisée).
- **Recentrage animé** : la colonne du panneau (`cf-panel-col`) anime sa largeur sur 260 ms (`--ease-out`) à l'ouverture/fermeture, désactivé si animations coupées ou `prefers-reduced-motion`.
- **Responsive** : sous 1100 px de fenêtre, le panneau devient une feuille superposée (fond assombri, Échap referme, `data-code-sheet`) ; hook `useMediaQuery`.
- **Test d'alignement automatisé** : `app/scripts/align-check.mjs` (Edge headless/CDP) vérifie à 1100/1366/1600/1920/2560 px, panneau ouvert et fermé, `|centre_colonne − centre_espace_libre| ≤ 8 px` et `bord_droit_composer ≤ bord_gauche_panneau − 16 px`, et la feuille superposée à 1024 px — résultat : ALIGNEMENT OK.

## [2.0.0] — 2026-12-18

### Corrigé (bloquants)
- **URLs par format** : normalisation dans `providers/src/config.rs` (OpenAI/OpenAI-compatible un seul `/v1`, free-pi ajouté si absent ; Anthropic sans `/v1` ; Ollama sans `/api`) ; `http::join` ne répète plus le dernier segment ; erreurs « Modèle introuvable : Unknown path » corrigées.
- **Streaming cloud** : en-tête `Accept: application/json, text/event-stream`, nouvel essai sans `stream_options` si 400, réponse JSON complète rejouée en chunks (OpenAI-compatible et Anthropic) → rendu progressif et bouton Stop sur tous les clouds.
- **Téléchargement du code généré** : nom et extension corrects (`script.py`, `script.sh`…), commande Tauri `save_download` (dossier Téléchargements, webview), clés i18n manquantes.
- **Lecture des fichiers** : xlsx/xls/xlsm/ods (SheetJS à la demande), csv, txt (encodages UTF-8/UTF-16/Windows-1252), docx (ZIP + XML), pdf (FlateDecode, détection chiffré/scanné), dossiers ; les fichiers ignorés sont nommés avec la raison.
- **Voix** : lecture des réponses par TTS Windows SAPI (`tts_list_voices`/`tts_speak`/`tts_stop`), dictée locale Whisper ONNX WASM par défaut (`transcribeSource: "local"`, téléchargement avec progression) ou endpoint `/audio/transcriptions`, « Tester la voix » avec message d'erreur réel.
- **Chemins Windows** : préfixe verbatim `\\?\` retiré avant affichage/stockage (`paths.rs`).
- **i18n** : clés `hubs.search`, `message.download` manquantes ; test de parité fr/en et de clés utilisées.
- **Contrastes AA** : jeton `--accent-text` calculé (≥ 5:1), `--c-faint`/`--c-ok`/`--c-warn`/`--c-danger` ajustés sur les 12 palettes et thèmes, couleurs de code en clair, palettes personnalisées dérivées ; test de contraste systématique.
- **Infobulles** hors survol ne créent plus de débordement horizontal.

### Ajouté
- **Modèles** : hubs Hugging Face + ModelScope (GGUF découpés regroupés), téléchargement direct avec `Range` (pause/reprise/annulation, import automatique), Ollama installés + pull avec pause/reprise, scan LM Studio + import, explorateur natif fichier/dossier (`tauri-plugin-dialog`), onglet Modèles à 4 sources.
- **MCP** : sections Installés / Catalogue (8 serveurs prêts, installation en un clic) / Ajout manuel, assistant pas à pas, exemple prêt, état + bouton Tester + outils repliables + erreurs par serveur.
- **Intégrations** : registre modulaire (une carte par fournisseur), recherche, catégories, test (config CLI, Rovo, endpoint OpenAI), fournisseur personnalisé sans toucher au code.
- **Mode Code** : panneau de contexte (dossier, branche Git, instructions projet AGENTS.md/CLAUDE.md…, fichiers inclus, modèle, outils MCP actifs, occupation de la fenêtre en jetons), injection du contexte projet dans le prompt, modes de permission `Manuel / Accepter les modifs / Plan / Auto / Bypass` (détection de commandes dangereuses).
- **Mode Code — agent enrichi** : nouveaux outils `glob`, `grep` (regex, filtre glob, `ignore_case`), `edit_file` (remplacement exact avec contrôle d'unicité, `replace_all`), `todo_write`, `web_search` et `web_fetch` (données non fiables signalées au modèle), en plus de `list_dir` / `read_file` / `write_file` / `run_command` et des outils MCP ; diff unifié par édition (`textdiff.rs`, `+N −M`), journal `code_events` (migration `0002_code_events.sql`), points de contrôle (`checkpoints.rs` : instantané avant chaque tour d'édition, restauration « Revenir à ce point » sans toucher à Git), file d'orientation (correction envoyée pendant l'exécution, insérée au tour suivant sans interrompre l'action), refus d'outil avec motif transmis au modèle, événements typés `code:event`. Interface : panneau latéral à onglets **Contexte / Diff / Tâches / Points**, badge `+N −M` dans l'en-tête, vue diff colorée (fichiers, totaux, troncature), tâches avec progression, restauration confirmée, lignes d'outils nommées (recherche locale, modification, recherche web avec sources), corrections en attente affichées.
- **Diagnostics** : onglet Réglages → Diagnostics (journal des 50 dernières requêtes Chat/Code/passerelle, redacté, test d'un provider, copie en curl avec clé masquée, effacement).
- **UI/UX** : `NumberStepper` (−/+ saisie préréglages, plus aucun curseur), import de polices personnalisées (woff2/woff/ttf/otf ≤ 1,5 Mo, FontFace), infobulles `data-tip`, animations/densité/thèmes.
- **Fournisseurs d'agents (ACP / CLI)** : `acp.rs` (client Agent Client Protocol stdio : `initialize` v1 avec repli v2, `session/new`, `session/prompt`, notifications `session/update`, requêtes `session/request_permission` relayées vers l'interface, `session/cancel` puis arrêt du processus après délai de grâce, stderr consultable en cas d'échec) et `agents.rs` (définitions validées persistées dans `<data_dir>/agents.json`, import/export JSON sans secret, enveloppe CLI texte/NDJSON avec jetons `{prompt}`/`{cwd}`/`{model}`, délai maximal, code de sortie et stderr dans l'erreur, secrets `secret:<nom>` lus dans le trousseau, test réel : commande + `auth.check` + poignée de main ACP, une session ACP par conversation réutilisée et fermée avec l'application). Les mises à jour ACP alimentent le transcript Confluo (texte, réflexion, outils avec résultats, diffs `+N −M` dans le journal, plan → tâches) et les permissions respectent le mode de permission (Plan refuse éditions/commandes, Auto demande pour les commandes dangereuses, Bypass explicite). Commandes `agents_list`/`agents_save`/`agents_delete`/`agents_test`/`agents_import`/`agents_export`/`agent_set_secret`, `code_send` accepte `agentId` (tag `agent:<id>`). Interface : section **Agents (ACP / CLI)** dans Réglages → Intégrations (cartes, test avec détails et erreur brute, secrets, assistant d'ajout avec modèles Rovo Dev / ACP / CLI, import JSON) et sélecteur de moteur (agent ou modèle) dans le mode Code.
- **Mode Code — sessions parallèles, volets Fichiers / Terminal et panneau redimensionnable** : indicateur de session en cours dans la barre latérale (point pulsé, état `codeRunning` du store alimenté par l'envoi et effacé par `code:event` `finished`) ; nouvelle session possible pendant qu'une autre tourne ; `code_list_dir` / `code_read_file` (commandes Tauri, chemins confinés au dossier de travail, tri dossiers puis fichiers, binaires refusés avec message clair, aperçu numéroté 800 lignes / 200 Ko) et module `dir_entries` testé ; `CodeFilesPanel` (parcours des dossiers, fil d'Ariane, parent/actualiser, aperçu en lecture seule) et `CodeTerminalPanel` (historique des `run_command` avec commande, sortie, statut réussite/échec) ajoutés en onglets **Fichiers** et **Terminal** du panneau (onglets en icônes avec `aria-label` et infobulles, badge de diff conservé) ; panneau redimensionnable (poignée `role="separator"` à la souris ou au clavier ←/→, largeur 240–640 px mémorisée dans `confluo.code.panelWidth`) ; corrigé : la liste des sessions n'est plus invalidée avant `code_send`, ce qui pouvait laisser une nouvelle session Code absente de la barre latérale (course entre `create_conversation` et le tag `code`).
- **Mode Code — commentaires de diff en ligne** : les lignes du diff unifié affichent leur numéro (nouveau côté `+`, ancien côté `−`) et une action discrète au survol/focus « Commenter la ligne N : texte » ; un éditeur inline (clic, Échap pour annuler, Ctrl/⌘+Entrée pour envoyer) transmet le commentaire à l'agent sous forme de message localisé (`Commentaire sur <fichier> ligne <N> (...)`), mis en file d'orientation si un tour tourne déjà ; le commentaire envoyé reste visible sous la ligne (`sr-only` « Commentaire envoyé ») et un rappel explique l'action en tête du diff.
- **Volet Fichiers — éditeur de fichier** : commandes `code_read_raw` et `code_write_file` (`code::read_text_file` / `save_text_file` : chemins confinés au dossier de travail, 512 Ko max, binaires refusés, fichiers existants uniquement) ; dans `CodeFilesPanel`, bouton **Modifier** (textarea monospace, Échap annule, Ctrl/⌘+S enregistre), **Enregistrer** avec état « Enregistrement… », confirmation « Fichier enregistré » et aperçu rechargé, erreurs affichées ; mock avec magasin de fichiers simulé (README.md, src/main.rs, src/lib.ts) réinitialisé entre tests.
- **Terminal interactif xterm.js (mode Code)** : module Rust `terminal.rs` (`TerminalManager` : shell `cmd.exe /Q /D` ou `$SHELL` dans le dossier de travail, pipes stdin/stdout/stderr sans PTY, `CREATE_NO_WINDOW`, kill à la fermeture, `StdoutEof` → code de sortie, fermeture de toutes les sessions à l'arrêt de l'app, test `shell_echoes_written_command`) ; commandes `terminal_open`/`terminal_write`/`terminal_resize`/`terminal_close` et événements `terminal:data`/`terminal:exit` ; composant `CodeLiveTerminal.tsx` (`@xterm/xterm` 6.0.0 + `@xterm/addon-fit` 0.11.0, thème lu depuis les jetons CSS `--c-fg`, `--c-bg`, `--accent`, `--c-ok`, `--c-danger`, `--c-warn`, `--c-muted`, `FitAddon` + `ResizeObserver`, saisie → `terminal_write`, redimensionnement → `terminal_resize`, fermeture au démontage) intégré en tête de l'onglet Terminal au-dessus de l'historique `run_command` ; mock avec shell simulé (écho, `pwd`, `ls`, `help`, `echo`, `clear`, `commande inconnue`) ; i18n fr/en (`code.terminal.liveLabel`, `liveHint`, `exited`).
- **Pack v3 appliqué** : skills v3 dans `.claude/skills/` (nouveaux `hub-model-capabilities`, `hub-code-panel`, `hub-motion-reactivity`, `hub-settings-ui`, `hub-external-skills` ; mis à jour `hub-bugfix-playbook`, `hub-chat-ui`, `hub-code-mode`, `hub-composer`, `hub-design-system`, `hub-theming`), commandes `/confluo-install-skills` et `/confluo-design-pass`, agent `design-reviewer`, captures de référence v3 dans `docs/reference/` (`ref-0` à `ref-3` + README), `UPDATE_PROMPT_V3.md` et `CLAUDE.append-v3.md` copiés à la racine, règles « Ajouts v3 » ajoutées à `CLAUDE.md`.
- **Vérifications** : scripts `app/scripts/ui-audit.mjs` (29 vues, contrastes réels, débordements, captures) et `app/scripts/ui-flows.mjs` (9 parcours de bout en bout) ; audit `docs/audit/functional-matrix.md` ; références Claude Desktop dans `docs/reference/claude-desktop/`.

## [1.0.0] — 2026-12-14

Première version interne : socle (core, providers, store, serveur local compatible OpenAI, CLI `confluo`).

- Palettes personnalisées 1–3 couleurs + 12 palettes, mode Code façon Claude Desktop (transcript repliable, activité), MCP client + serveur `confluo mcp`, import de sessions free-pi/pi/Rovo Dev, dictée/TTS, mode Code (agent, approbations), import de modèles locaux GGUF + moteur llama.cpp, serveur local compatible OpenAI, providers cloud/Anthropic/Ollama, CLI `confluo serve|models|chat|providers|alias|token|mcp`.
