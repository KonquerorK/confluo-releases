# Downloading generated content

Downloads cover chat replies (download icon under a message), code blocks in replies and Code mode ("Download" button on the block) and history exports (Markdown/JSON from a conversation menu).

## Behaviour in the Windows app

1. Click the download action.
2. The **native "Save as" dialog** opens with the proposed filename and an extension filter. If you cancel, no file is created and no error is shown.
3. After confirming the location, writing happens in 64 KiB chunks. A toast at the bottom right shows an animation, a progress bar and percentage; the related button also shows its progress (spinner + %).
4. At the end, the toast confirms **"File saved"** with the full path; on failure (disk full, missing folder, permissions), it shows the exact error.

Technical details: Tauri command `save_download(jobId, path, content)` (incremental write, `download:progress` events), native dialog via `@tauri-apps/plugin-dialog` (permission `dialog:default`), Zustand UI state `useDownloads`.

## In a browser (development without Tauri)

Download uses a Blob link with simulated progress; no native dialog is available.

## Filenames and safety

- Proposed filenames are sanitized (special characters removed, bounded length).
- The path is chosen by the user via the native dialog; the backend checks it is absolute, has no NUL byte, and that the parent folder exists.
