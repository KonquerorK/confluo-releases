# Security Policy / Politique de sécurité

## Supported versions

| Version | Supported |
|---|---|
| 3.2.x | ✅ |
| 3.1.x | ✅ (security fixes only) |
| ≤ 3.0 | ❌ |

## Reporting a vulnerability — English

Please report security issues **privately** using GitHub's private vulnerability reporting on this repository
(**Security → Report a vulnerability**). Do not open a public issue for security problems.

Include, when possible:

- the Confluo version and installer name (e.g. `Confluo_3.2.0_x64-setup.exe`);
- Windows version and steps to reproduce;
- the impact you observed and any relevant log excerpt — **never** API keys, tokens, passwords or personal data.

We aim to acknowledge reports within 5 working days and to publish a fixed release (with credit if desired) once a fix is validated.

### Scope

In scope: Confluo desktop application, official installers, local server, MCP client/server, release pipeline.

Out of scope: third-party model providers, local model files, unsupported builds or modified installers.

### Security design notes

- API keys are stored in the Windows keyring (`confluo` service, `provider:<id>` account) and are never written to the database, logs or exported files. Logs are redacted.
- The local OpenAI-compatible server binds to `127.0.0.1` only by default; non-loopback binding requires a token.
- Code mode tools are confined to the chosen working folder; destructive commands require approval outside Bypass mode.
- Artifacts are signed for automatic updates (Tauri updater) and SHA-256 digests are published with each release.
- Installers are built from a private repository via GitHub Actions; no personal paths or secrets are included (audited before each publication).

## Signaler une vulnérabilité — Français

Merci de signaler les problèmes de sécurité **en privé** via le signalement privé de vulnérabilités GitHub
(**Security → Report a vulnerability**). N'ouvrez pas de ticket public pour un problème de sécurité.

Indiquez si possible :

- la version de Confluo et le nom de l'installateur (ex. `Confluo_3.2.0_x64-setup.exe`) ;
- la version de Windows et les étapes de reproduction ;
- l'impact observé et un extrait de journal pertinent — **jamais** de clé API, jeton, mot de passe ou donnée personnelle.

Nous accusons réception sous 5 jours ouvrés et publions une version corrigée (avec crédit si souhaité) une fois le correctif validé.

### Périmètre

Inclus : application Confluo, installateurs officiels, serveur local, client/serveur MCP, pipeline de publication.

Exclus : fournisseurs de modèles tiers, fichiers de modèles locaux, versions non officielles ou installateurs modifiés.

### Choix de sécurité

- Les clés API sont stockées dans le trousseau Windows (`confluo`, compte `provider:<id>`) et ne sont jamais écrites dans la base, les journaux ou les exports. Les journaux sont expurgés.
- Le serveur local compatible OpenAI écoute uniquement sur `127.0.0.1` par défaut ; toute autre adresse exige un jeton.
- Les outils du mode Code sont confinés au dossier de travail ; les commandes destructrices exigent un accord hors mode Bypass.
- Les artefacts sont signés pour la mise à jour automatique (Tauri updater) et les empreintes SHA-256 sont publiées avec chaque release.
- Les installateurs sont construits depuis un dépôt privé via GitHub Actions ; aucun chemin personnel ni secret n'y figure (audit avant chaque publication).
