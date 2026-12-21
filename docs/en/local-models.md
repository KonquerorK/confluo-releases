# Local models

Confluo offers four families of local models.

## 1. Built-in local engine (llama.cpp)

**Settings → Models → Local engine**. Confluo downloads and launches a `llama-server` sidecar (no inference engine is written inside the app):

- selected automatically according to hardware and Windows;
- downloaded into `<data>/engine/llama`;
- exposed as the `local` provider, models named `local/<file>`;
- started on demand (first message to a local model).

## 2. GGUF and Hugging Face

- Import or download a GGUF model from Hugging Face (`owner/repo`, quantization `Q4_K_M`, `Q5_K_M`…).
- Downloads appear in **Settings → Models → Downloads**: progress, pause, resume, cancel, remove.
- Model identifier: `hf/owner/repo:Q4_K_M`.
- Files stay in your local folder; "Remove model from Confluo" never deletes an external file managed outside the app.

## 3. Ollama

Ollama is detected automatically (`http://127.0.0.1:11434`) and added as the default provider on first launch. Pull a model in Ollama (`ollama pull llama3.1`), then refresh models in Confluo. Identifier: `ollama/llama3.1`.

## 4. LM Studio and llama.cpp server

Add an `openai_compatible` provider marked **Local server**:

- LM Studio: `http://127.0.0.1:1234/v1`
- llama.cpp server: `http://127.0.0.1:8080/v1`

No key is required (or a dummy key if your server requires one).

## Capabilities and context

- Confluo estimates vision, tools, reasoning and context size from the model name. Local models (GGUF/Ollama) are usually detected by family (`qwen`, `llama`, `deepseek`, etc.).
- The Code mode **Context** panel shows context window usage.
- A local model without tool support falls back to conversation mode with no silent failure (banner + fallback).

## Performance and files

- Heavy calls (file scan, write, read) run off the UI thread.
- Files read by the agent are size-bounded (range reads with `offset`/`limit`) to protect the context.
- Check free disk space before downloading a GGUF: the data folder and engine cache can weigh several gigabytes.
