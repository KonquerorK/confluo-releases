# Changelog

All notable changes to Confluo. Format inspired by [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/). Full bilingual release notes live in [`releases/`](releases/).

Toutes les évolutions notables de Confluo. Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et du [versionnage sémantique](https://semver.org/lang/fr/). Les notes bilingues complètes sont dans [`releases/`](releases/).

## [3.2.0] — 2026-12-21

### Added / Nouveautés
- free-pi / pi / Rovo Dev sessions imported into **Code mode** with preview, independent copies, working folder, model, tool calls and edits.
- Legacy imported sessions reclassified to Code at startup.
- Automatic update manifest (`latest.json`) published with each release.

### Improved / Améliorations
- Stop button: end-to-end cancellation, "Stopping…" state, partial text preserved.
- Conversation listed in history as soon as it is sent.
- Bulk deletion with partial-failure retry.
- Voice reading (Windows SAPI) UTF-8 and explicit no-voice message.

### Fixed / Corrections
- History deletion verified in database; imported sessions never deleted at the source.
- "database is locked" (code 5) on bulk deletion: single `BEGIN IMMEDIATE` transaction, write queue, WAL, 30 s timeout.
- Atomic session import.

### Known issues / Problèmes connus
- No in-app "Check for updates" button yet; manifest is published for integration.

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
