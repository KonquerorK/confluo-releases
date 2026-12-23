# Changelog

All notable changes to Confluo. Format inspired by [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/). Full bilingual release notes live in [`releases/`](releases/).

Toutes les évolutions notables de Confluo. Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et du [versionnage sémantique](https://semver.org/lang/fr/). Les notes bilingues complètes sont dans [`releases/`](releases/).

## [3.2.0] — 2026-12-23

### Added / Nouveautés
- free-pi / pi / Rovo Dev sessions imported into **Code mode** with preview, independent copies, working folder, model, tool calls and edits.
- **Local models**: adapted context from GGUF metadata and available memory, several models loaded at once with per-model `llama-server` processes and local proxy (max loaded, LRU/manual, keep in memory, idle unload, degraded mode), chat template detection/choice, per-family sampling and stop sequences, reply/history sanitising, real `n_ctx`, non-destructive context budget.
- **Automatic updates**: stable and test channels, per-channel manifests on GitHub Pages, background download with progress, Minisign signature + SHA-256 verification, install on restart, clear error messages, detailed logs, **Dismiss** only closes the notification.
- **External rotating logs** (`logs/confluo.log`, 5 × 2 MiB), redacted secrets and personal paths, local engine/MCP/agent/command output, adjustable verbosity, "Open logs folder" and secret-free "Export diagnostic report".
- **Memory**: per-component measurement in Diagnostics, lazy-loaded settings/palette, long chat windowing, Whisper released after 5 min idle, MCP servers started on demand.
- **Messages**: hover/focus relative time and actions with tooltips and accessible labels, always visible on touch; full date tooltip.
- **Real PTY terminal (Code mode)** with ConPTY and real resizing; **free-pi / pi CLI** agent template; **web search for local models** in Chat (untrusted context warning); **uniform selection lists** (shared Radix Popover + Command component, all native selects replaced).
- **Notifications**: shadcn toasts, unified tooltips, adaptive single-line notification centre title and icon actions.

### Improved / Améliorations
- Stop button: end-to-end cancellation, "Stopping…" state, partial text preserved.
- Conversation listed in history as soon as it is sent; multi-select, pin and bulk delete.
- Voice reading (Windows SAPI) UTF-8 and explicit no-voice message; offline Whisper WASM dictation; importable Whisper ONNX model.
- Code mode: step limit and Continue, loop detection, steering queue, reasoned denial, checkpoints, diff comments, context budget bar.
- 26 themes, custom palettes, custom fonts, automatic theme.

### Fixed / Corrections
- History deletion verified in database; imported sessions never deleted at the source.
- "database is locked" (code 5) on bulk deletion: single `BEGIN IMMEDIATE` transaction, write queue, WAL, 30 s timeout.
- Atomic session import; normalized SQL migrations; no visible console window for external processes.
- Provider model list filtered to models actually advertised; missing keys flagged; provider errors translated.

### Known issues / Problèmes connus
- Installer not yet signed with a Windows code-signing certificate: SmartScreen warning on first run (see installation docs).
- Code mode interactive terminal still uses pipes (no full PTY).
- Hardware checks (real microphone/SAPI voices, Windows certificates, large network downloads) depend on the test machine.

➡️ [Notes complètes FR](releases/v3.2.0.fr.md) · [Full notes EN](releases/v3.2.0.en.md)

## [3.1.0] — 2026-12-20

### Added / Nouveautés
- Configurable Code mode step limit, **Continue** button, loop detection.
- Detailed authentication diagnostics (status, provider, URL, detail; never the key).
- Offline dictation with bundled ONNX Runtime WASM.
- Native "Save as" downloads with progress.
- Automatic theme rework, manual choice always wins.
- Bilingual CLI (FR/EN).
- History multi-select, pin and bulk delete.
- Redesigned dropdown menus.

### Improved / Améliorations
- Reasoning effort selector in Chat and Code mode.
- Larger model search field.

### Fixed / Corrections
- Black window in installed build (`freezePrototype: false`).
- Isolated installed and development builds.

➡️ [Notes complètes FR](releases/v3.1.0.fr.md) · [Full notes EN](releases/v3.1.0.en.md)

## [3.0.2] — 2026-12-20

### Added / Nouveautés
- Redesigned settings with Appearance page (26 themes, 32 accents, palette creator, automatic theme), Shortcuts, Data and About pages.
- Composer ref-2 with dictation wave, send/Stop button, per-conversation drafts.
- Code mode: collapsible transcript, breadcrumb, context/diff/tasks/checkpoints/files/terminal panels, ACP/CLI agents.

### Fixed / Corrections
- Black window at startup (`freezePrototype: false`), isolated data folders, author and version in About.

➡️ [Notes complètes FR](releases/v3.0.2.fr.md) · [Full notes EN](releases/v3.0.2.en.md)

## [2.0.0] — 2026-12-18

### Added / Nouveautés
- Hugging Face & ModelScope hubs, Ollama pull, LM Studio scan, direct GGUF downloads with pause/resume.
- MCP client with server catalog and Confluo stdio MCP server.
- Enriched Code mode: context panel, 5 permission modes, new tools, unified diffs, checkpoints, steering queue, files editor, xterm.js terminal.
- ACP/CLI external agents, diagnostics tab, custom palettes and fonts.

➡️ [Notes complètes FR](releases/v2.0.0.fr.md) · [Full notes EN](releases/v2.0.0.en.md)
