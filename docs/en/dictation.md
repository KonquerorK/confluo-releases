# Local dictation (Whisper)

Dictation transcribes your voice into text in the input field (Chat and Code mode). Audio is captured natively in the webview, then transcribed locally by Whisper through `@huggingface/transformers` (ONNX Runtime WASM) — no browser speech recognition is used.

## How it works

1. Click the **microphone** in the input bar; the recording bar shows a dot, the sound wave, the timer and cancel/confirm buttons.
2. On confirm: "Transcribing…" phase, then text is inserted into the field.
3. First use: the multilingual **Whisper Base** model (`Xenova/whisper-base`, ~145 MB) is downloaded from Hugging Face with progress; it is then cached by the webview and dictation works offline.

Related settings: **Settings → Voice** (local or provider transcription source, language, reply reading). Dictation language follows the UI language (`fr-FR` → `french`, `en-US` → `english`, etc.).

## Bundled WASM (offline)

- `onnxruntime-web` is pinned to **1.31.1** (npm `overrides`) and `@huggingface/transformers` is pinned to exact `4.3.2`;
- `app/scripts/copy-ort.mjs` copies `ort-wasm-simd-threaded.asyncify.mjs` and `.wasm` into `public/ort/` (run by install/dev/build);
- at transcription start, `configureOrt()` points `wasmPaths` to `<base>/ort/…`, forces **1 thread** and disables proxying;
- no CDN is contacted for the engine: the Tauri CSP is sufficient.

## Model download and errors

- Progress is aggregated per file (`encoder_model_quantized.onnx`, `decoder_model_merged_quantized.onnx`, tokenizer…). A "Loading…" phase follows download while the ONNX session initializes.
- Network error during model download: check access to `huggingface.co` (allowed by CSP `connect-src`).
- Error "Dictation engine unavailable: local WASM files could not be loaded": verify `public/ort/` contains both files.

## Quick troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "no available backend found" | ONNX WASM missing | Reinstall/rebuild so `ort/` files are copied |
| No text inserted | Microphone denied in Windows or empty recording | Allow microphone in Windows settings, record again |
| Very slow transcription | Whisper Base on CPU | Normal for long audio; split recordings |
