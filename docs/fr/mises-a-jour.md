# Mises à jour

Confluo se met à jour lui-même depuis les releases publiques du dépôt
[`KonquerorK/confluo-releases`](https://github.com/KonquerorK/confluo-releases).

## Canaux stable et test

Le canal se choisit dans **Réglages → À propos → Canal de mise à jour** :

- **Stable** : versions validées `3.2.0`, `3.2.1`… ;
- **Test** : préversions `3.2.0-test.12`, `3.2.0-test.13`… publiées en *pre-release*.

Chaque canal possède un manifeste à adresse stable, mis à jour par la CI et servi par GitHub Pages :

- `https://konquerork.github.io/confluo-releases/manifests/stable.json`
- `https://konquerork.github.io/confluo-releases/manifests/test.json`

## Format du manifeste

Le manifeste suit le format du plugin **Tauri v2 Updater** :

```json
{
  "version": "3.2.0",
  "notes": "notes de version FR\n\n---\n\nnotes de version EN",
  "pub_date": "2026-12-23T10:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "signature": "<signature Minisign de l'installeur>",
      "url": "https://github.com/KonquerorK/confluo-releases/releases/download/v3.2.0/Confluo_3.2.0_x64-setup.exe"
    }
  }
}
```

- `version` : version SemVer publiée ;
- `notes` : notes FR puis EN séparées par `\n\n---\n\n` ;
- `platforms.windows-x86_64.signature` : signature Minisign de l'installeur ;
- `platforms.windows-x86_64.url` : URL HTTPS de l'installeur.

Chaque release contient aussi `SHA256SUMS.txt` (installateur, signature et manifeste).

## Déroulement d'une mise à jour

1. Vérification au lancement, puis toutes les 6 heures, ou manuellement via
   **Rechercher des mises à jour**.
2. Si une version plus récente est disponible : toast discret avec le numéro de version, le
   résumé des notes dans la langue de l'interface et les actions **Mettre à jour**,
   **Plus tard**, **Ignorer**.
3. **Mettre à jour** télécharge l'installeur en arrière-plan avec barre de progression.
4. Confluo vérifie la **signature Minisign** de l'installeur (clé publique intégrée) puis
   l'empreinte **SHA-256** contre `SHA256SUMS.txt`.
5. Si tout est valide : toast « Mise à jour prête » et bouton **Redémarrer pour installer**.
   L'installeur NSIS prend le relais, installe la nouvelle version et Confluo redémarre.

Le bouton **Ignorer** ferme uniquement la notification : la version reste proposée lors des
vérifications suivantes (il ne bloque pas la mise à jour).

## Releases sans manifeste et absence de version

- Une release sans `latest.json` (anciennes versions comme `v3.1.0`) est **ignorée** :
  Confluo retient la release la plus récente du canal qui possède un manifeste valide.
- Si le manifeste de canal n'existe pas encore, l'application recherche dans l'API GitHub la
  dernière release du canal contenant `latest.json`.
- Aucune version publiée (ou version déjà installée) n'est **pas une erreur** :
  « Confluo est à jour. » ou « Aucune version de test disponible pour le moment. » s'affiche
  comme information.

## En cas d'échec

La version actuelle est toujours conservée. Le message affiché est clair et ne contient pas
de détail technique brut :

- **Signature invalide** : « La signature de la mise à jour est invalide : elle n'a pas été
  installée. La version actuelle est conservée. »
- **Empreinte invalide** : « L'empreinte SHA-256 de la mise à jour est invalide : elle n'a pas
  été installée. La version actuelle est conservée. »
- **Manifeste corrompu ou invalide** : « Le manifeste de mise à jour est corrompu ou invalide :
  la vérification a échoué. La version actuelle est conservée. »
- **Réseau / serveur injoignable** : « Impossible de contacter le serveur des mises à jour :
  vérifiez votre connexion Internet puis réessayez. »
- **Installation** : « L'installation de la mise à jour a échoué : la version actuelle est
  conservée. Consultez les journaux pour plus de détails. »

Le toast et le panneau **À propos** proposent **Réessayer** et **Voir les journaux**. La
cause technique détaillée est écrite dans `%LOCALAPPDATA%\Lavaley\Confluo\data\logs\confluo.log`
(rouvert via **Réglages → Diagnostics → Ouvrir le dossier des journaux**), sans aucun secret.

## Vérifier une release manuellement (facultatif)

Dans PowerShell :

```powershell
Get-FileHash .\Confluo_<version>_x64-setup.exe -Algorithm SHA256
```

Comparez l'empreinte à `SHA256SUMS.txt` de la release.
