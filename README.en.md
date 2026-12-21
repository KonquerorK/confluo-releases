<p align="center">
  <img src="screenshots/appearance-dark.png" alt="Confluo — dark UI" width="820" />
</p>

# Confluo

**Multi-provider desktop AI client for Windows** — multi-model chat, Code mode with a tool-enabled agent, a local OpenAI-compatible server, a built-in llama.cpp engine (GGUF, Hugging Face) and an MCP client.

[README français](README.md) · [Showcase site](https://konquerork.github.io/confluo-releases/) · [Docs EN](docs/en/index.md) · [Docs FR](docs/fr/index.md) · [Releases](https://github.com/KonquerorK/confluo-releases/releases)

[![Latest version](https://img.shields.io/github/v/release/KonquerorK/confluo-releases?label=version&color=f2622e)](https://github.com/KonquerorK/confluo-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078d6)](#download)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/KonquerorK/confluo-releases/total?color=2ea043)](https://github.com/KonquerorK/confluo-releases/releases)

> **Proprietary software.** This public repository only distributes installers, release notes and documentation. Source code is not distributed.

## Download

[![Download for Windows](https://img.shields.io/badge/Download-Windows%20x64-f2622e?style=for-the-badge&logo=windows)](https://github.com/KonquerorK/confluo-releases/releases/latest)

- Installer: `Confluo_<version>_x64-setup.exe` (NSIS, per-user install, no admin rights).
- SHA-256 digests are published in `SHA256SUMS.txt` with every release.
- Automatic updates: the app queries the signed [`latest.json`](https://github.com/KonquerorK/confluo-releases/releases/latest/download/latest.json) manifest.

## Features

| | |
|---|---|
| **Multi-model chat** | Cloud (OpenAI, Anthropic, free-pi, OpenRouter, Groq…), local servers (Ollama, LM Studio, llama.cpp) and built-in local engine. Attachments (text, code, CSV, XLSX, DOCX, PDF, images), Markdown/LaTeX/Mermaid rendering, conversation tree, full-text search. |
| **Code mode** | File and command agent in a working folder: `read_file`, `write_file`, `edit_file`, `glob`, `grep`, `run_command`, `todo_write`, web, MCP tools. 5 permission modes, unified diffs, checkpoints, steering queue, interactive terminal, file editor, ACP/CLI external agents. |
| **Local models** | llama.cpp sidecar engine, Hugging Face / ModelScope GGUF with pause/resume, Ollama, LM Studio. Nothing is deleted outside Confluo without your action. |
| **Local server** | OpenAI-compatible API on `127.0.0.1:11500` (CLI, OpenAI clients, free-pi-cli). |
| **MCP** | MCP client (stdio/HTTP) with a catalog of ready-to-install servers, and a stdio MCP server `confluo mcp`. |
| **Voice** | Offline local Whisper dictation (bundled WASM) and reply reading through Windows SAPI TTS. |
| **Appearance** | 26 themes, 32 accents + custom color, palette creator, automatic theme, custom fonts, animations. |
| **Privacy** | API keys in the Windows keyring, privacy mode (local models only), redacted request log. |

<p align="center">
  <img src="screenshots/appearance-light.png" alt="Appearance — light theme" width="49%" />
  <img src="screenshots/code-diff.png" alt="Code mode — diff" width="49%" />
</p>

## Release notes

Every release ships complete notes in French and English (What's new, Improvements, Fixes, Known issues, Upgrade):

- [v3.2.0 — EN](releases/v3.2.0.en.md) · [FR](releases/v3.2.0.fr.md)
- [v3.1.0 — EN](releases/v3.1.0.en.md) · [FR](releases/v3.1.0.fr.md)
- [v3.0.2 — EN](releases/v3.0.2.en.md) · [FR](releases/v3.0.2.fr.md)
- [v2.0.0 — EN](releases/v2.0.0.en.md) · [FR](releases/v2.0.0.fr.md)

Full history: [CHANGELOG.md](CHANGELOG.md).

## Documentation

- **English**: [docs/en](docs/en/index.md) — installation, getting started, providers, local models, code mode, MCP, dictation, themes, downloads, CLI, troubleshooting, FAQ.
- **Français**: [docs/fr](docs/fr/index.md).

## Security

To report a vulnerability, see [SECURITY.md](SECURITY.md). Never include API keys, tokens or personal data in a public issue.

## License

Proprietary software — all rights reserved. See [LICENSE](LICENSE).
