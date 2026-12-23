# Installation

## Application Windows (installateur)

1. Téléchargez l'installateur `Confluo_<version>_x64-setup.exe` (construction NSIS, dossier `target/release/bundle/nsis/`).
2. Exécutez-le : l'installation se fait dans le profil utilisateur (`currentUser`), sans droit administrateur.
3. Un raccourci « Confluo » est ajouté au menu Démarrer.
4. Au premier lancement, la fenêtre Confluo s'ouvre ; la version et l'auteur (`The Konqueror`) figurent dans **Réglages → À propos**, avec le dossier de données utilisé.

### Avertissement SmartScreen (normal tant que l'installateur n'est pas signé)

L'installateur n'est pas encore signé avec un certificat de signature de code Windows
(Authenticode). Windows SmartScreen peut donc afficher un avertissement bleu
« Windows a protégé votre ordinateur » au premier lancement.

1. Vérifiez que le fichier provient bien de la page officielle
   [`KonquerorK/confluo-releases`](https://github.com/KonquerorK/confluo-releases/releases)
   (et comparez son empreinte SHA-256 à `SHA256SUMS.txt` si vous le souhaitez :
   `Get-FileHash .\Confluo_<version>_x64-setup.exe -Algorithm SHA256`).
2. Dans la fenêtre SmartScreen, cliquez sur **Informations complémentaires**, puis sur
   **Exécuter quand même**.
3. L'installation se poursuit normalement, sans droits administrateur.

La signature Minisign vérifiée par Confluo pour les mises à jour automatiques et les empreintes
SHA-256 garantissent l'intégrité des fichiers, mais ne remplacent pas une signature de code
Windows : cet avertissement disparaîtra lorsque l'installateur sera signé avec un certificat
reconnu.

### Version installée et version de développement

Les deux versions sont isolées pour ne jamais partager ni verrouiller leurs données :

| Version | Identifiant Tauri | Dossier de données |
|---|---|---|
| Installée (release) | `com.confluo.desktop` | `%LOCALAPPDATA%\Lavaley\Confluo\data` |
| Développement (`tauri dev`, tests) | `dev.confluo.desktop` | `%LOCALAPPDATA%\Lavaley\Confluo Dev\data` |

La variable `CONFLUO_DATA_DIR` permet de forcer un autre dossier (prioritaire).

## Prérequis pour développer

- Windows 10/11 (WebView2 présent par défaut).
- Rust stable (toolchain MSVC) et Node.js 20+ avec npm.
- Pas besoin de pnpm ni de corepack : le gestionnaire de paquets JS du projet est **npm**.

## Commandes utiles

```bash
# Lancer l'application en développement (Tauri + Vite)
npm --prefix app run tauri dev

# Vérifications avant commit
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all --check
npm --prefix app run lint
npm --prefix app run typecheck
npm --prefix app test
```

```bash
# Construire l'installateur de version (release)
npm --prefix app run tauri:build
# → target/release/bundle/nsis/Confluo_<version>_x64-setup.exe
```

La version est définie une seule fois dans les manifestes (`Cargo.toml` du workspace, `app/package.json`, `app/src-tauri/tauri.conf.json`, `tauri.release.conf.json`) ; l'interface lit `__APP_VERSION__` injecté par `app/vite.config.ts`.

## Données et sauvegarde

Le dossier de données contient :

- `confluo.db` (SQLite) : conversations, providers (sans les clés), réglages, journal des requêtes ;
- `engine/` : moteur local `llama-server` et téléchargements ;
- `local_models.json`, `mcp_servers.json`, `model_probes.json`, `model_overrides.json`.

Sauvegarder la base = copier `confluo.db`. Les clés API restent dans le trousseau du système et ne sont pas incluses.

## Désinstallation

Utilisez **Paramètres Windows → Applications → Confluo → Désinstaller**. Le dossier de données n'est pas supprimé automatiquement ; supprimez-le manuellement si nécessaire. La suppression d'un modèle dans Confluo ne supprime jamais un fichier externe.
