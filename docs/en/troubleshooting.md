# Troubleshooting

## "Invalid or missing API key" / authentication error

- The message now shows the **HTTP status**, **provider**, **called URL** and the provider's detail (e.g. `HTTP 401 … Invalid API key`), never the key.
- Check the key is stored on the right provider (keyring account `provider:<id>`) and is active at the provider. A pasted key with quotes, spaces, `Bearer ` or invisible characters is sanitized automatically.
- The agent aptitude test and chat use the same path (same key, same `Authorization` header, same URL). If the test fails, chat will fail on that model too.

## Code mode: "step limit reached" or loop

- Adjust **Settings → General → Max agent steps** (default 60, max 200).
- Click **Continue** in the banner: the agent resumes on the existing history.
- "3 identical tool-call batches — loop detected": the model was going in circles; rephrase or change model, then Continue.
- A model error no longer shows a misleading step-limit message.

## Dictation: "no available backend found" or failure at 100 %

- Cause: ONNX Runtime WASM files were loaded from a CDN, blocked by the CSP.
- Fix: local pinned WASM files are copied into `public/ort/` and bundled into `dist/ort/`. Verify their presence after installation.

## Theme "Light" cannot be selected

- Fixed: a legacy `autoTheme = "system"` setting no longer hides the manual choice; it is migrated on load.
- If needed, reset appearance in **Settings → Appearance**.

## Downloads

- No file created: the native dialog was cancelled or no location validated.
- Write error: check disk space and permissions on the chosen folder; details appear in the toast.

## Black window at startup (reminder)

- Do not re-enable `app.security.freezePrototype`: it freezes `Object.prototype` and breaks React mounting.

## Data or version issues

- Installed and development builds are isolated (`%LOCALAPPDATA%\Lavaley\Confluo\data` vs `…\Confluo Dev\data`). `CONFLUO_DATA_DIR` forces another folder.
- In case of a corrupted database, back up `confluo.db` before any operation.

## CLI

- Check the language: `confluo --lang fr --help`, `CONFLUO_LANG=fr`, or the UI setting.


## Updates

- **Invalid signature or corrupted manifest**: the current version is kept and a clear message
  is shown with **Retry** and **View logs**. The technical cause is written to
  `%LOCALAPPDATA%\Lavaley\Confluo\data\logs\confluo.log` (Settings → Diagnostics).
- **No test version available**: normal information when no pre-release is published on the
  Test channel (this is not an error). See [Updates](updates.md).
- **SmartScreen** when launching the installer: see
  [Installation](installation.md#smartscreen-warning-expected-while-the-installer-is-not-code-signed).
