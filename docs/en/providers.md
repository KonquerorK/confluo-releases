# Providers

A **provider** is a model source: OpenAI-compatible cloud API, Anthropic, Ollama, or a local server (LM Studio, llama.cpp, vLLM…). Each provider has a stable identifier (`id`) used as model prefix: `source/model`.

## Adding a provider

**Settings → Providers → Add from a preset** (OpenAI, Anthropic, DeepSeek, Groq, Mistral, xAI, Together, Fireworks, Perplexity, OpenRouter, free-pi inference, LM Studio, llama.cpp server, Custom) or **Custom** to enter URL and API type.

Main fields:

- **API type**: `openai`, `anthropic`, `ollama`, `openai_compatible`.
- **Identifier**: lowercase letters, digits, `-` and `_` only (e.g. `free-pi`).
- **Base URL**: empty = default URL for the type; OpenAI format `…/v1`; Anthropic format without `/v1`.
- **API key**: stored in the Windows keyring, never in the database, never shown again in clear. Leave empty to keep the stored key; "Remove key" deletes it.
- **Manual models**: add by hand or import from a catalog (free-pi, OpenRouter, Ollama…).
- **Local server**: check for a local server (LM Studio, llama.cpp); also used by privacy mode.

## API keys: storage and cleanup

- Keyring account: service `confluo`, account `provider:<id>`.
- Any pasted key is sanitized automatically: surrounding spaces/newlines, wrapping quotes/backticks, `Bearer ` prefix and invisible characters (BOM, zero-width). The key content itself is never modified.
- On 401/403, the error shows the **HTTP status**, **provider**, **called URL** and the provider's detail — never the key.
- A test failing with "Missing API key for provider « x »" means no key is stored for that identifier.

## Model names and aliases

- Canonical format: `source/model` (`openai/gpt-4o`, `free-pi/deepseek-v4.1-flash`, `ollama/llama3.1`, `local/qwen2.5-coder`).
- Aliases (`fast`, `smart`…) map to an ordered list of targets with automatic fallback on transient/auth/model-not-found errors. Manage them in **Settings → Models** or with the CLI (`confluo alias set fast …`).

## Agentic grading (tools)

Each model shows an aptitude badge: **Agentic**, **Partial**, **No tools**, **Unknown**.

- Estimated from model family names (`providers/src/capabilities.rs`), overridable per provider or manually.
- **Test agent aptitude** (model selector footer) sends a real request with a dummy `get_time` tool. The verdict is cached (`model_probes.json`).
- The test uses the exact same path as chat (same key, header, URL) and the same resolved model.
- Manual override: "Tools" button in the selector footer (`model_overrides.json`).
- Non-agentic model in Code mode: a banner offers an agentic model, conversation mode (no tools) or prompt tools.

## Reasoning effort

For models detected as reasoning-capable, a **Reasoning effort** selector appears in the bar under the composer (Chat and Code mode): Auto (model default), Low, Medium, High, Max. Each adapter maps it (`reasoning_effort` OpenAI, Anthropic thinking budget, Ollama `think`). It is hidden for non-reasoning models.

## Privacy mode

In **Settings → Privacy**, only local models (Ollama, local engine, servers marked "local") are offered and called. Any remote target is blocked with an explicit error.

## Testing a provider

The **Test** button checks access to the model list (`/models`). Some providers expose `/models` publicly, so a test may succeed with an invalid key: the agent aptitude test (which actually calls chat) or a conversation reveals the detailed authentication error.
