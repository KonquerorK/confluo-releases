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
- Artifacts are signed for automatic updates (Tauri updater, Minisign) and SHA-256 digests are published with each release (`SHA256SUMS.txt`). The app verifies both the signature and the digest before installing an update, and keeps the current version on any failure.
- Only the updater **public key** ships in the application. The private signing key is stored outside all repositories (verified absent from both repositories and their full Git history) and in the private CI secrets; its passphrase is kept in CI secrets and a separate password manager. A backup and rotation procedure is maintained internally.
- Update channels (stable/test) and their manifests (`manifests/stable.json`, `manifests/test.json` on GitHub Pages) are published by CI using a least-privilege GitHub fine-grained token limited to the release repository; no broad personal token is used or stored in the repository.
- Installers are built from a private repository via GitHub Actions; no personal paths, secrets or tokens are included (audited before each publication).
- Release artifacts are not yet signed with a Windows code-signing certificate (Authenticode): Windows SmartScreen may warn on first run. This does not affect the Minisign update signature or SHA-256 verification; users should download only from this official repository and can compare the SHA-256 digest.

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
- Les artefacts sont signés pour la mise à jour automatique (Tauri updater, Minisign) et les empreintes SHA-256 sont publiées avec chaque release (`SHA256SUMS.txt`). L'application vérifie la signature et l'empreinte avant toute installation et conserve la version actuelle en cas d'échec.
- Seule la **clé publique** de vérification est intégrée à l'application. La clé privée de signature est conservée hors de tout dépôt (vérifiée absente des deux dépôts et de tout leur historique Git) et dans les secrets CI du dépôt privé ; sa phrase secrète est conservée dans les secrets CI et dans un gestionnaire de mots de passe séparé. Une procédure de sauvegarde et de rotation est tenue à jour en interne.
- Les canaux de mise à jour (stable/test) et leurs manifestes (`manifests/stable.json`, `manifests/test.json` sur GitHub Pages) sont publiés par la CI avec un jeton GitHub fine-grained à portée minimale limité au dépôt des releases ; aucun jeton personnel large n'est utilisé ni stocké dans le dépôt.
- Les installateurs sont construits depuis un dépôt privé via GitHub Actions ; aucun chemin personnel, secret ou jeton n'y figure (audit avant chaque publication).
- Les artefacts ne sont pas encore signés avec un certificat de signature de code Windows (Authenticode) : Windows SmartScreen peut afficher un avertissement au premier lancement. Cela n'affecte ni la signature Minisign des mises à jour ni la vérification SHA-256 ; téléchargez uniquement depuis ce dépôt officiel et comparez l'empreinte SHA-256 si vous le souhaitez.
