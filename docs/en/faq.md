# FAQ

**Does Confluo send my data anywhere?**
Only to the providers you configure (or nowhere in privacy mode with local models). API keys are stored in the Windows keyring, never in the database or logs. The local server listens on `127.0.0.1` only.

**Where are my conversations?**
In `%LOCALAPPDATA%\Lavaley\Confluo\data\confluo.db` (installed build) or `%LOCALAPPDATA%\Lavaley\Confluo Dev\data` (development), or in `CONFLUO_DATA_DIR`.

**Can I back up or move my data?**
Yes: copy `confluo.db` (and optional JSON settings files in the data folder). API keys are not in that file.

**How does automatic update work?**
The application is configured to query the `latest.json` manifest of the public releases repository (`https://github.com/KonquerorK/confluo-releases/releases/latest/download/latest.json`), signed with the embedded public key. Only published and signed versions are accepted.

**Is the source code available?**
No: Confluo is proprietary software. Installers, release notes and this documentation are public in the `confluo-releases` repository.

**How do I report a bug or request a feature?**
Use the issue templates in the public repository. Never include API keys, tokens or personal data in an issue.

**Are my local models deleted when I remove a model from Confluo?**
No: removing a model from Confluo never deletes an external file. Delete the file manually if you wish.

**Can I import my free-pi / pi / Rovo Dev sessions?**
Yes, from the Code mode header: a preview shows what will be copied (destination Code mode), source files are never modified and each copy is independent.

**Why does dictation download a model?**
Transcription is local (Whisper via embedded ONNX Runtime): the model (~145 MB) is downloaded once from Hugging Face then cached for offline use.

**Where can I find the list of versions?**
On the public repository Releases page and on the [showcase site](https://konquerork.github.io/confluo-releases/).
