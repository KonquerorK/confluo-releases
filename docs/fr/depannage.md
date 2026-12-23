# Dépannage

## « Clé API invalide ou absente » / erreur d'authentification

- Le message indique désormais le **statut HTTP**, le **provider**, l'**URL appelée** et le détail renvoyé par le fournisseur (ex. `HTTP 401 … Invalid API key`), sans jamais la clé.
- Vérifiez que la clé est enregistrée sur le bon provider (compte trousseau `provider:<id>`) et qu'elle est active chez le fournisseur. Pour free-pi, l'endpoint d'inférence (`https://inference.freepi.ai/v1`) peut refuser une clé révoquée ou destinée à un autre service : recréez une clé côté fournisseur.
- Une clé collée avec guillemets, espaces, `Bearer ` ou caractères invisibles est nettoyée automatiquement à l'enregistrement.
- Le test d'aptitude agent et le chat utilisent le même chemin (même clé, même en-tête `Authorization: Bearer` ou `x-api-key`, même URL). Si le test échoue, le chat échouera aussi sur ce modèle.
- Le bouton **Tester** d'un provider ne vérifie que `/models` (public chez certains fournisseurs) : utilisez le test d'aptitude agent ou une conversation pour valider réellement la clé.

## Mode Code : « limite de … étapes atteinte » ou boucle

- Ajustez **Réglages → Général → Étapes max de l'agent** (défaut 60, max 200).
- Cliquez sur **Continuer** dans le bandeau : l'agent reprend sur l'historique existant.
- « 3 appels d'outils identiques répétés — boucle détectée » : le modèle tournait en rond ; reformulez la demande ou changez de modèle, puis Continuer.
- Une erreur du modèle n'affiche plus de message de limite trompeur : l'erreur réelle est affichée dans le message concerné.

## Dictée : « no available backend found » ou échec à 100 %

- Cause : les WASM ONNX Runtime étaient chargés depuis un CDN, bloqué par la CSP.
- Solution : `npm --prefix app install` (ou `node app/scripts/copy-ort.mjs`) recopie les fichiers épinglés `onnxruntime-web@1.31.1` dans `app/public/ort/` ; `npm run build` les copie dans `dist/ort/`. La dictée charge ensuite ces fichiers locaux, en 1 thread.
- Vérifiez après build la présence de `app/dist/ort/ort-wasm-simd-threaded.asyncify.{mjs,wasm}`.
- Voir [dictee.md](dictee.md).

## Thème « Clair » impossible à sélectionner

- Corrigé : un réglage `autoTheme = "system"` ne masque plus le choix manuel ; il est migré au chargement. Le thème automatique est le bouton **Automatique** du contrôle de thème ; la planification horaire est un interrupteur séparé.
- Si besoin, réinitialisez l'apparence dans **Réglages → Apparence**.

## Téléchargements

- Aucun fichier créé : la boîte de dialogue native a été annulée ou aucun emplacement n'a été validé.
- Erreur d'écriture : vérifiez l'espace disque et les droits sur le dossier choisi ; le détail s'affiche dans le toast et le bouton repasse en erreur.

## Fenêtre noire au démarrage (rappel)

- Ne pas réactiver `app.security.freezePrototype` dans `tauri.conf.json` : xterm.js casse `Object.prototype.toString` et React ne monte pas. Laisser `freezePrototype: false`.

## Problèmes de données ou de version

- Version installée et version de développement sont isolées (`%LOCALAPPDATA%\Lavaley\Confluo\data` vs `…\Confluo Dev\data`). `CONFLUO_DATA_DIR` force un autre dossier.
- Réglages illisibles : Confluo retombe sur les valeurs par défaut et journalise un avertissement.
- En cas de base corrompue, sauvegardez `confluo.db` avant toute manipulation.

## CLI

- Vérifiez la langue : `confluo --lang en --help`, `CONFLUO_LANG=en`, ou le réglage d'interface.
- Les erreurs de la CLI sont préfixées « Erreur : » (fr) ou « Error: » (en) et incluent le contexte (chemin de base, provider, etc.).


## Mises à jour

- **Signature ou manifeste invalide / corrompu** : la version actuelle est conservée et un
  message clair s'affiche avec **Réessayer** et **Voir les journaux**. La cause technique est
  dans `%LOCALAPPDATA%\Lavaley\Confluo\data\logs\confluo.log` (Réglages → Diagnostics).
- **Aucune version de test disponible** : information normale quand aucune préversion n'est
  publiée sur le canal Test (ce n'est pas une erreur). Voir [Mises à jour](mises-a-jour.md).
- **SmartScreen** au lancement de l'installateur : voir
  [Installation](installation.md#avertissement-smartscreen-normal-tant-que-linstallateur-nest-pas-signé).
