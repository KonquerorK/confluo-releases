# Getting started

## First launch

1. Start Confluo from the Start menu (per-user install, no admin rights).
2. The app opens in **Chat** mode, dark theme, with the sidebar on the left.
3. If no model is available, the home screen suggests adding a provider or using a local engine.

## Choosing a model

The selector below the composer lists available models (`source/model`) with their kind (cloud/local) and tool aptitude. `Ctrl+K` opens the command palette.

- **Cloud**: add a key in **Settings → Providers** (OpenAI, Anthropic, free-pi, etc.).
- **Local**: Ollama is detected automatically; otherwise **Settings → Models → Local engine** downloads llama.cpp, or import a GGUF file.

## Sending a message

Type your message and press `Enter` (`Shift+Enter` for a new line). The reply streams progressively. While generating:

- the send button becomes **Stop**; `Esc` also stops generation;
- the state shows "Stopping…" then the text produced so far is kept with a "Generation stopped." note;
- the conversation appears in the history as soon as it is sent, even if generation is stopped or fails.

## Attachments

The `+` button (or drag and drop) attaches text/code files, CSV, XLSX, DOCX, PDF and images (depending on model vision). Read files are inserted into the message with their path.

## Code mode

**Code** tab in the sidebar:

1. Pick a **working folder** (absolute path).
2. Pick an agentic model ("Agentic" badge) or an external agent (ACP/CLI).
3. Pick a permission mode (Manual by default).
4. Describe the task: the agent reads, edits files, runs commands with your approval, and shows diffs, tasks and checkpoints in the side panel.

See [Code mode](code-mode.md).

## Useful settings

- **Appearance**: themes, palettes, accent, fonts, density, animations.
- **Voice**: local Whisper dictation and reply reading (Windows SAPI).
- **Models**: local engine, Hugging Face/ModelScope hubs, Ollama, LM Studio.
- **Privacy**: only local models are used.
- **Data**: data folder, installed or development build.
