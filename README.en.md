<p align="center">
  <img src="screenshots/appearance-dark.png" alt="Confluo — dark UI" width="820" />
</p>

# Confluo

**Multi-provider desktop AI client for Windows** — multi-model chat, Code mode with a tool-enabled agent, a local OpenAI-compatible server, a built-in llama.cpp engine (GGUF, Hugging Face), signed automatic updates and an MCP client.

[README français](README.md) · [Showcase site](https://konquerork.github.io/confluo-releases/) · [Docs EN](docs/en/index.md) · [Docs FR](docs/fr/index.md) · [Releases](https://github.com/KonquerorK/confluo-releases/releases)

[![Latest version](https://img.shields.io/github/v/release/KonquerorK/confluo-releases?label=version&color=f2622e)](https://github.com/KonquerorK/confluo-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078d6)](#download)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/KonquerorK/confluo-releases/total?color=2ea043)](https://github.com/KonquerorK/confluo-releases/releases)

> **Proprietary software.** This public repository only distributes installers, release notes, documentation and the showcase site. Source code is not distributed.

## Download

[![Download for Windows](https://img.shields.io/badge/Download-Windows%20x64-f2622e?style=for-the-badge&logo=windows)](https://github.com/KonquerorK/confluo-releases/releases/latest)

- Installer: `Confluo_<version>_x64-setup.exe` (NSIS, per-user install, no admin rights).
- SHA-256 digests published in `SHA256SUMS.txt` with every release; Minisign `.sig` signature of the installer.
- **Automatic updates**: **stable** and **test** channels (Settings → About), per-channel manifests on GitHub Pages (`manifests/stable.json`, `manifests/test.json`), signature and SHA-256 verification before installation. See [Updates](docs/en/updates.md).
- **SmartScreen warning**: the installer is not yet signed with a Windows code-signing certificate. On first run SmartScreen may show "Windows protected your PC": click **More info** then **Run anyway** after checking that the file comes from this official page (details in [Installation](docs/en/installation.md)).

## Features

| | |
|---|---|
| **Multi-model chat** | Cloud (OpenAI, Anthropic, free-pi, OpenRouter, Groq…), local servers (Ollama, LM Studio, llama.cpp) and built-in local engine. Attachments (text, code, CSV, XLSX, DOCX, PDF, images), Markdown/LaTeX/Mermaid rendering, conversation tree, full-text search. |
| **Code mode** | File and command agent in a working folder: `read_file`, `write_file`, `edit_file`, `glob`, `grep`, `run_command`, `todo_write`, web, MCP tools. 5 permission modes, unified diffs, checkpoints, steering queue, interactive terminal, file editor, ACP/CLI external agents. |
| **Local models** | llama.cpp sidecar engine, several models loaded simultaneously (LRU or kept in memory), memory- and GGUF-aware context, detected or chosen chat template, per-family sampling, Hugging Face / ModelScope GGUF with pause/resume, Ollama, LM Studio. |
| **Updates** | Stable/test channels, per-channel manifests at a stable address, background download with progress, Minisign + SHA-256 verification, install on restart, clear error messages and detailed logs. |
| **Local server & MCP** | OpenAI-compatible API on `127.0.0.1:11500` (CLI, OpenAI clients, free-pi-cli); MCP client (stdio/HTTP) with a catalog of ready-to-install servers and stdio MCP server `confluo mcp`. |
| **Voice** | Offline local Whisper dictation (bundled WASM) and reply reading through Windows SAPI TTS. |
| **Appearance** | 26 themes, 32 accents + custom color, palette creator, automatic theme, custom fonts, animations. |
| **Privacy & diagnostics** | API keys in the Windows keyring, privacy mode (local models only), redacted rotating logs (secrets and personal paths), per-component memory measurement. |

<p align="center">
  <img src="screenshots/appearance-light.png" alt="Appearance — light theme" width="49%" />
  <img src="screenshots/code-diff.png" alt="Code mode — diff" width="49%" />
</p>
<p align="center">
  <img src="screenshots/models.png" alt="Models" width="49%" />
  <img src="screenshots/local-models-3.2.0.png" alt="Local models — chat template and sampling" width="49%" />
</p>

## Release notes

Every release ships complete notes in French and English (What's new, Improvements, Fixes, Known issues, Upgrade):

- [v3.2.0 — EN](releases/v3.2.0.en.md) · [FR](releases/v3.2.0.fr.md)
- [v3.2.0-test.12 — EN](releases/v3.2.0-test.12.en.md) · [FR](releases/v3.2.0-test.12.fr.md)
- [v3.1.0 — EN](releases/v3.1.0.en.md) · [FR](releases/v3.1.0.fr.md)
- [v3.0.2 — EN](releases/v3.0.2.en.md) · [FR](releases/v3.0.2.fr.md)
- [v2.0.0 — EN](releases/v2.0.0.en.md) · [FR](releases/v2.0.0.fr.md)

Full history: [CHANGELOG.md](CHANGELOG.md).

## Documentation

- **English**: [docs/en](docs/en/index.md) — installation (including SmartScreen), getting started, providers, local models, code mode, MCP, dictation, themes, downloads, updates, CLI, troubleshooting, FAQ.
- **Français**: [docs/fr](docs/fr/index.md).

## Security

To report a vulnerability, see [SECURITY.md](SECURITY.md). Never include API keys, tokens or personal data in a public issue. Exported logs are redacted (secrets and personal paths); updates are verified with a Minisign signature and SHA-256 digest.

## License

Proprietary software — all rights reserved. See [LICENSE](LICENSE).
