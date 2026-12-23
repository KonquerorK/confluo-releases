# Installation

## Windows application (installer)

1. Download the installer `Confluo_<version>_x64-setup.exe` from the [Releases page](https://github.com/KonquerorK/confluo-releases/releases).
2. Run it: installation is per-user (`currentUser`), no administrator rights required.
3. A "Confluo" shortcut is added to the Start menu.
4. On first launch the Confluo window opens; version and author (`The Konqueror`) are shown in **Settings → About**, with the data folder in use.

### SmartScreen warning (expected while the installer is not code-signed)

The installer is not yet signed with a Windows code-signing certificate (Authenticode).
Windows SmartScreen may therefore show a blue "Windows protected your PC" warning on first run.

1. Make sure the file comes from the official
   [`KonquerorK/confluo-releases`](https://github.com/KonquerorK/confluo-releases/releases) page
   (and compare its SHA-256 digest with `SHA256SUMS.txt` if you wish:
   `Get-FileHash .\Confluo_<version>_x64-setup.exe -Algorithm SHA256`).
2. In the SmartScreen dialog, click **More info**, then **Run anyway**.
3. Installation then proceeds normally, without administrator rights.

The Minisign signature checked by Confluo for automatic updates and the SHA-256 digests
guarantee file integrity, but do not replace a Windows code signature: this warning will
disappear once the installer is signed with a trusted certificate.

### Installed vs development build

Both are isolated so they never share or lock each other's data:

| Build | Tauri identifier | Data folder |
|---|---|---|
| Installed (release) | `com.confluo.desktop` | `%LOCALAPPDATA%\Lavaley\Confluo\data` |
| Development (`tauri dev`, tests) | `dev.confluo.desktop` | `%LOCALAPPDATA%\Lavaley\Confluo Dev\data` |

The `CONFLUO_DATA_DIR` environment variable overrides the data folder.

## System requirements

- Windows 10/11 x64 (WebView2 is present by default).
- Internet access for cloud providers and for downloading local models / the local engine.
- No administrator rights required.

## Data and backup

The data folder contains:

- `confluo.db` (SQLite): conversations, providers (without keys), settings, request log;
- `engine/`: local `llama-server` binary and downloads;
- `local_models.json`, `mcp_servers.json`, `model_probes.json`, `model_overrides.json`.

To back up, copy `confluo.db`. API keys stay in the system keyring and are never included.

## Uninstall

Use **Windows Settings → Apps → Confluo → Uninstall**. The data folder is not removed automatically; delete it manually if needed. Removing a model in Confluo never deletes an external file.
