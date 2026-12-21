<p align="center">
  <img src="screenshots/appearance-dark.png" alt="Confluo — interface sombre" width="820" />
</p>

# Confluo

**Client desktop d'IA multi-fournisseurs pour Windows** — chat multi-modèles, mode Code avec agent outillé, serveur local compatible OpenAI, moteur local llama.cpp (GGUF, Hugging Face) et client MCP.

[English README](README.en.md) · [Site vitrine](https://konquerork.github.io/confluo-releases/) · [Documentation FR](docs/fr/index.md) · [Documentation EN](docs/en/index.md) · [Releases](https://github.com/KonquerorK/confluo-releases/releases)

[![Dernière version](https://img.shields.io/github/v/release/KonquerorK/confluo-releases?label=version&color=f2622e)](https://github.com/KonquerorK/confluo-releases/releases/latest)
[![Plateforme](https://img.shields.io/badge/plateforme-Windows%2010%2F11%20x64-0078d6)](#téléchargement)
[![Licence](https://img.shields.io/badge/licence-propri%C3%A9taire-lightgrey)](LICENSE)
[![Téléchargements](https://img.shields.io/github/downloads/KonquerorK/confluo-releases/total?color=2ea043)](https://github.com/KonquerorK/confluo-releases/releases)

> **Logiciel propriétaire.** Ce dépôt public diffuse uniquement les installateurs, les notes de version et la documentation. Le code source n'est pas distribué.

## Téléchargement

[![Télécharger pour Windows](https://img.shields.io/badge/T%C3%A9l%C3%A9charger-Windows%20x64-f2622e?style=for-the-badge&logo=windows)](https://github.com/KonquerorK/confluo-releases/releases/latest)

- Installateur : `Confluo_<version>_x64-setup.exe` (NSIS, installation par utilisateur, sans droits administrateur).
- Empreintes SHA-256 publiées dans `SHA256SUMS.txt` avec chaque release.
- Mise à jour automatique : l'application interroge le manifeste signé [`latest.json`](https://github.com/KonquerorK/confluo-releases/releases/latest/download/latest.json).

## Fonctionnalités

| | |
|---|---|
| **Chat multi-modèles** | Cloud (OpenAI, Anthropic, free-pi, OpenRouter, Groq…), serveurs locaux (Ollama, LM Studio, llama.cpp) et moteur local intégré. Pièces jointes (texte, code, CSV, XLSX, DOCX, PDF, images), rendu Markdown/LaTeX/Mermaid, arbre de conversations, recherche plein texte. |
| **Mode Code** | Agent fichiers et commandes dans un dossier de travail : `read_file`, `write_file`, `edit_file`, `glob`, `grep`, `run_command`, `todo_write`, web, outils MCP. 5 modes de permission, diffs unifiés, points de contrôle, file d'orientation, terminal interactif, éditeur de fichiers, agents externes ACP/CLI. |
| **Modèles locaux** | Moteur llama.cpp sidecar, GGUF Hugging Face / ModelScope avec pause/reprise, Ollama, LM Studio. Rien n'est supprimé hors de Confluo sans votre action. |
| **Serveur local** | API compatible OpenAI sur `127.0.0.1:11500` (CLI, clients OpenAI, free-pi-cli). |
| **MCP** | Client MCP (stdio/HTTP) avec catalogue de serveurs prêts à installer, et serveur MCP stdio `confluo mcp`. |
| **Voix** | Dictée locale Whisper hors ligne (WASM embarqués) et lecture des réponses par TTS Windows SAPI. |
| **Apparence** | 26 thèmes, 32 accents + couleur personnalisée, créateur de palettes, thème automatique, polices personnalisées, animations. |
| **Confidentialité** | Clés API dans le trousseau Windows, mode confidentialité (modèles locaux uniquement), journal des requêtes redacté. |

<p align="center">
  <img src="screenshots/appearance-light.png" alt="Apparence — thème clair" width="49%" />
  <img src="screenshots/code-diff.png" alt="Mode Code — diff" width="49%" />
</p>
<p align="center">
  <img src="screenshots/models.png" alt="Modèles" width="49%" />
  <img src="screenshots/import-apercu-3.1.0.png" alt="Import de sessions en mode Code" width="49%" />
</p>

## Notes de version

Chaque release est publiée avec des notes complètes en français et en anglais (Nouveautés, Améliorations, Corrections, Problèmes connus, Mise à niveau) :

- [v3.2.0 — FR](releases/v3.2.0.fr.md) · [EN](releases/v3.2.0.en.md)
- [v3.1.0 — FR](releases/v3.1.0.fr.md) · [EN](releases/v3.1.0.en.md)
- [v3.0.2 — FR](releases/v3.0.2.fr.md) · [EN](releases/v3.0.2.en.md)
- [v2.0.0 — FR](releases/v2.0.0.fr.md) · [EN](releases/v2.0.0.en.md)

Historique complet : [CHANGELOG.md](CHANGELOG.md).

## Documentation

- **Français** : [docs/fr](docs/fr/index.md) — installation, premiers pas, fournisseurs, modèles locaux, mode Code, MCP, dictée, thèmes, téléchargements, CLI, dépannage, FAQ.
- **English** : [docs/en](docs/en/index.md) — installation, getting started, providers, local models, code mode, MCP, dictation, themes, downloads, CLI, troubleshooting, FAQ.

## Sécurité

Pour signaler une vulnérabilité, consultez [SECURITY.md](SECURITY.md). N'incluez jamais de clé API, de jeton ou de données personnelles dans un ticket public.

## Licence

Logiciel propriétaire — tous droits réservés. Voir [LICENSE](LICENSE).
