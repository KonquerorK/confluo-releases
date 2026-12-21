# FAQ

**Confluo envoie-t-il mes données quelque part ?**
Seulement aux fournisseurs que vous configurez (ou à rien en mode confidentialité avec des modèles locaux). Les clés API sont stockées dans le trousseau Windows, jamais dans la base ni dans les journaux. Le serveur local écoute uniquement sur `127.0.0.1`.

**Où sont mes conversations ?**
Dans `%LOCALAPPDATA%\Lavaley\Confluo\data\confluo.db` (version installée) ou `%LOCALAPPDATA%\Lavaley\Confluo Dev\data` (développement), ou dans `CONFLUO_DATA_DIR`.

**Puis-je sauvegarder ou déplacer mes données ?**
Oui : copiez `confluo.db` (et éventuellement les fichiers JSON de réglages du dossier de données). Les clés API ne sont pas dans ce fichier.

**Comment fonctionne la mise à jour automatique ?**
L'application est configurée pour interroger le manifeste `latest.json` du dépôt public des releases (`https://github.com/KonquerorK/confluo-releases/releases/latest/download/latest.json`), signé avec la clé publique intégrée. Seules les versions publiées et signées sont acceptées.

**Le code source est-il disponible ?**
Non : Confluo est un logiciel propriétaire. Les installateurs, notes de version et cette documentation sont publics dans le dépôt `confluo-releases`.

**Comment signaler un bug ou proposer une fonctionnalité ?**
Utilisez les modèles de tickets du dépôt public. N'incluez jamais de clé API, de jeton ni de données personnelles dans un ticket.

**Mes modèles locaux sont-ils supprimés si je retire un modèle de Confluo ?**
Non : retirer un modèle de Confluo ne supprime jamais un fichier externe. Supprimez le fichier manuellement si vous le souhaitez.

**Puis-je importer mes sessions free-pi / pi / Rovo Dev ?**
Oui, depuis l'en-tête du mode Code : un aperçu montre ce qui sera copié (destination Mode Code), les fichiers sources ne sont jamais modifiés et chaque copie est indépendante.

**Pourquoi la dictée télécharge-t-elle un modèle ?**
La transcription est locale (Whisper via ONNX Runtime embarqué) : le modèle (~145 Mo) est téléchargé une fois depuis Hugging Face puis mis en cache pour un usage hors ligne.

**Comment obtenir la liste des versions ?**
Sur la page Releases du dépôt public et sur le [site vitrine](https://konquerork.github.io/confluo-releases/).
