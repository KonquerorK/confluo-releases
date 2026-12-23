# Updates

Confluo updates itself from the public releases of the
[`KonquerorK/confluo-releases`](https://github.com/KonquerorK/confluo-releases) repository.

## Stable and test channels

The channel is selected in **Settings → About → Update channel**:

- **Stable**: validated versions `3.2.0`, `3.2.1`…;
- **Test**: pre-release builds `3.2.0-test.12`, `3.2.0-test.13`… published as *pre-release*.

Each channel has a manifest at a stable address, updated by CI and served by GitHub Pages:

- `https://konquerork.github.io/confluo-releases/manifests/stable.json`
- `https://konquerork.github.io/confluo-releases/manifests/test.json`

## Manifest format

The manifest follows the **Tauri v2 Updater** plugin format:

```json
{
  "version": "3.2.0",
  "notes": "FR release notes\n\n---\n\nEN release notes",
  "pub_date": "2026-12-23T10:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "signature": "<Minisign signature of the installer>",
      "url": "https://github.com/KonquerorK/confluo-releases/releases/download/v3.2.0/Confluo_3.2.0_x64-setup.exe"
    }
  }
}
```

- `version`: released SemVer version;
- `notes`: FR then EN notes separated by `\n\n---\n\n`;
- `platforms.windows-x86_64.signature`: Minisign signature of the installer;
- `platforms.windows-x86_64.url`: HTTPS URL of the installer.

Each release also ships `SHA256SUMS.txt` (installer, signature and manifest).

## Update flow

1. Check at launch, then every 6 hours, or manually with **Check for updates**.
2. If a newer version is available: a discreet toast shows the version number, a summary of
   the release notes in the UI language and the actions **Update**, **Later**, **Dismiss**.
3. **Update** downloads the installer in the background with a progress bar.
4. Confluo verifies the installer **Minisign signature** (built-in public key) and then the
   **SHA-256** digest against `SHA256SUMS.txt`.
5. When valid: "Update ready" toast with a **Restart to install** button. The NSIS installer
   takes over, installs the new version and Confluo restarts.

The **Dismiss** button only closes the notification: the version is still offered on the next
checks (it does not block the update).

## Releases without a manifest and no available version

- A release without `latest.json` (older versions such as `v3.1.0`) is **skipped**: Confluo
  picks the latest release in the channel that has a valid manifest.
- If the channel manifest does not exist yet, the app looks in the GitHub API for the latest
  release of the channel with a `latest.json` asset.
- No published version (or already installed) is **not an error**: "Confluo is up to date." or
  "No test version available right now." is shown as information.

## When something fails

The current version is always kept. Messages are clear and never show raw technical details:

- **Invalid signature**: "The update signature is invalid: it was not installed. The current
  version is kept."
- **Invalid digest**: "The update SHA-256 digest is invalid: it was not installed. The current
  version is kept."
- **Corrupted or invalid manifest**: "The update manifest is corrupted or invalid: the check
  failed. The current version is kept."
- **Network / server unreachable**: "Could not reach the update server: check your Internet
  connection and try again."
- **Installation**: "The update installation failed: the current version is kept. See the logs
  for details."

The toast and the **About** panel provide **Retry** and **View logs**. The detailed technical
cause is written to `%LOCALAPPDATA%\Lavaley\Confluo\data\logs\confluo.log` (opened via
**Settings → Diagnostics → Open logs folder**), without any secret.

## Check a release manually (optional)

In PowerShell:

```powershell
Get-FileHash .\Confluo_<version>_x64-setup.exe -Algorithm SHA256
```

Compare the digest with `SHA256SUMS.txt` from the release.
