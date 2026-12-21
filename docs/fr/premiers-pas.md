# Premiers pas

## Premier lancement

1. Démarrez Confluo depuis le menu Démarrer (installation par utilisateur, sans droits administrateur).
2. L'application s'ouvre en mode **Chat**, thème sombre, avec la barre latérale à gauche.
3. Si aucun modèle n'est disponible, l'écran d'accueil propose d'ajouter un fournisseur ou d'utiliser un moteur local.

## Choisir un modèle

Le sélecteur sous la zone de saisie liste les modèles disponibles (`source/modèle`) avec leur type (cloud/local) et leur aptitude aux outils. `Ctrl+K` ouvre la palette de commandes.

- **Cloud** : ajoutez une clé dans **Réglages → Fournisseurs** (OpenAI, Anthropic, free-pi, etc.).
- **Local** : Ollama est détecté automatiquement ; sinon **Réglages → Modèles → Moteur local** télécharge llama.cpp, ou importez un GGUF.

## Envoyer un message

Tapez votre message puis `Entrée` (ou `Maj+Entrée` pour une nouvelle ligne). La réponse s'affiche progressivement. Pendant la génération :

- le bouton d'envoi devient **Stop** (**Arrêter**) ; `Échap` arrête aussi la génération ;
- l'état passe par « Arrêt en cours… » puis le texte déjà produit est conservé avec la mention « Génération interrompue. » ;
- la conversation apparaît dans l'historique dès l'envoi, même si la génération est arrêtée ou échoue.

## Pièces jointes

Le bouton `+` (ou le glisser-déposer) joint des fichiers texte/code, CSV, XLSX, DOCX, PDF et des images (selon la vision du modèle). Les fichiers lus sont insérés dans le message avec leur chemin.

## Mode Code

Onglet **Code** dans la barre latérale :

1. Choisis un **dossier de travail** (chemin absolu).
2. Choisis un modèle agentique (badge « Agentique ») ou un agent externe (ACP/CLI).
3. Choisis le mode de permission (Manuel par défaut).
4. Décris la tâche : l'agent lit, modifie des fichiers, exécute des commandes avec ton accord, et affiche diffs, tâches et points de contrôle dans le panneau latéral.

Voir [Mode Code](mode-code.md).

## Réglages utiles

- **Apparence** : thèmes, palettes, accent, polices, densité, animations.
- **Voix** : dictée locale Whisper et lecture des réponses (SAPI Windows).
- **Modèles** : moteur local, hubs Hugging Face/ModelScope, Ollama, LM Studio.
- **Confidentialité** : seuls les modèles locaux sont utilisés.
- **Données** : dossier de données, version installée ou développement.
