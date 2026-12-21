# Dictée locale (Whisper)

La dictée transcrit votre voix en texte dans le champ de saisie (Chat et mode Code). L'audio est capturé nativement dans la webview, puis transcrit localement par Whisper via `@huggingface/transformers` (ONNX Runtime WASM) — aucune reconnaissance vocale du navigateur n'est utilisée.

## Fonctionnement

1. Cliquez sur le **micro** dans la zone de saisie ; la barre d'enregistrement affiche une pastille, l'onde sonore, le minuteur et les boutons annuler/valider.
2. À la validation : phase « Transcription… », puis le texte est inséré dans le champ.
3. Premier usage : le modèle multilingue **Whisper Base** (`Xenova/whisper-base`, ~145 Mo) est téléchargé depuis Hugging Face, avec progression ; il est ensuite mis en cache par la webview et la dictée fonctionne hors ligne.

Réglages associés : **Réglages → Voix** (source de transcription locale ou provider, langue, lecture des réponses). La langue de dictée suit la langue de l'interface (`fr-FR` → `french`, `en-US` → `english`, etc.).

## WASM embarqués (hors ligne)

Depuis le correctif de dictée :

- la dépendance `onnxruntime-web` est **épinglée en 1.31.1** (surcharge npm `overrides`) et `@huggingface/transformers` est épinglé en `4.3.2` exact ;
- `app/scripts/copy-ort.mjs` copie `ort-wasm-simd-threaded.asyncify.mjs` et `.wasm` dans `public/ort/` (lancé par `npm install`, `npm run dev`, `npm run build`) ; ce dossier est ignoré par Git car volumineux (~28 Mo) ;
- au démarrage de la transcription, `configureOrt()` pointe `env.backends.onnx.wasm.wasmPaths` vers `<base>/ort/…`, force **1 thread** (`numThreads = 1`, pas besoin de SharedArrayBuffer/COOP-COEP) et désactive le proxy worker ;
- aucun CDN n'est contacté pour le moteur : la CSP Tauri (`script-src 'self' 'wasm-unsafe-eval'`, `worker-src 'self' blob:`) suffit.

## Téléchargement du modèle et erreurs

- La progression est agrégée par fichier (`encoder_model_quantized.onnx`, `decoder_model_merged_quantized.onnx`, tokenizer…). Une phase « Chargement… » suit le téléchargement pendant l'initialisation de la session ONNX.
- Un échec en fin de téléchargement (après 100 % de `decoder_model_merged_quantized.onnx`) venait de l'initialisation ONNX Runtime sans backend WASM valide. Avec les WASM locaux, la session se crée sans réseau.
- Erreur « Moteur de dictée indisponible : les fichiers WASM locaux n'ont pas pu être chargés » : vérifiez que `public/ort/` contient bien les deux fichiers (relancez `node app/scripts/copy-ort.mjs` ou `npm --prefix app run build`).
- Erreur réseau pendant le téléchargement du modèle : vérifiez l'accès à `huggingface.co` (autorisé par la CSP `connect-src`).
- Pour repartir de zéro : effacer le cache de la webview (ou le dossier de données de développement) relance le téléchargement.

## Dépannage rapide

| Symptôme | Cause probable | Solution |
|---|---|---|
| « no available backend found » | WASM ONNX absents ou CDN bloqué par la CSP | Relancer `npm --prefix app install` (ou `node app/scripts/copy-ort.mjs`) puis reconstruire |
| Échec après 100 % sur `decoder_model_merged_quantized.onnx` | Session ONNX non initialisée (backend WASM) | Idem ci-dessus ; vérifier `dist/ort/` après build |
| Aucun texte inséré | Micro refusé par Windows ou enregistrement vide | Autoriser le micro dans les paramètres Windows, réenregistrer |
| Transcription très lente | Modèle Whisper Base sur CPU | Normal pour de longs audios ; découper les enregistrements |
