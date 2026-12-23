# Manifestes de mise à jour par canal

Ces fichiers sont mis à jour automatiquement par le workflow de release du dépôt privé :

- `stable.json` : dernière version stable publiée (canal Stable).
- `test.json` : dernière préversion de test publiée (canal Test).

Adresses stables servies par GitHub Pages :

- https://konquerork.github.io/confluo-releases/manifests/stable.json
- https://konquerork.github.io/confluo-releases/manifests/test.json

Chaque manifeste suit le format du plugin Tauri v2 Updater :

```json
{
  "version": "3.2.0",
  "notes": "notes FR\n\n---\n\nnotes EN",
  "pub_date": "2026-12-23T10:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "signature": "<signature Minisign>",
      "url": "https://github.com/KonquerorK/confluo-releases/releases/download/v3.2.0/Confluo_3.2.0_x64-setup.exe"
    }
  }
}
```

Une release sans manifeste `latest.json` n'est jamais proposée par l'application.
