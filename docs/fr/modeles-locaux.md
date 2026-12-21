# Modèles locaux

Confluo propose quatre familles de modèles locaux.

## 1. Moteur local intégré (llama.cpp)

**Réglages → Modèles → Moteur local**. Confluo télécharge et lance un sidecar `llama-server` (aucun moteur d'inférence n'est écrit dans l'application) :

- choisis automatiquement selon le matériel et Windows ;
- téléchargé dans `<données>/engine/llama` ;
- exposé comme provider `local`, modèles nommés `local/<fichier>` ;
- démarré à la demande (premier message sur un modèle local).

## 2. GGUF et Hugging Face

- Importez ou téléchargez un modèle GGUF depuis Hugging Face (`owner/repo`, quantification `Q4_K_M`, `Q5_K_M`…).
- Les téléchargements sont visibles dans **Réglages → Modèles → Téléchargements** : progression, pause, reprise, annulation, suppression.
- Identifiant de modèle : `hf/owner/repo:Q4_K_M`.
- Les fichiers restent dans votre dossier local ; « Retirer un modèle de Confluo » ne supprime pas un fichier externe géré hors de l'application.

## 3. Ollama

Ollama est détecté automatiquement (`http://127.0.0.1:11434`) et ajouté comme provider par défaut au premier lancement. Installez un modèle dans Ollama (`ollama pull llama3.1`), puis actualisez les modèles dans Confluo. Identifiant : `ollama/llama3.1`.

## 4. LM Studio et llama.cpp server

Ajoutez un provider `openai_compatible` marqué **Serveur local** :

- LM Studio : `http://127.0.0.1:1234/v1`
- llama.cpp server : `http://127.0.0.1:8080/v1`

Aucune clé n'est requise (ou une clé factice si votre serveur en exige une).

## Capacités et contexte

- Confluo estime vision, outils, raisonnement et taille de contexte à partir du nom du modèle. Les modèles locaux (GGUF/Ollama) sont en général détectés par famille (`qwen`, `llama`, `deepseek`, etc.).
- Le panneau **Contexte** du mode Code affiche l'occupation de la fenêtre de contexte.
- Un modèle local sans support des outils bascule en mode conversation sans échec silencieux (bannière + repli).

## Performances et fichiers

- Les appels lourds (scan de fichiers, écriture, lecture) sont exécutés hors du thread graphique.
- La taille des fichiers lus par l'agent est bornée (lecture par plages avec `offset`/`limit`) pour protéger le contexte.
- Vérifiez l'espace disque libre avant de télécharger un GGUF : le dossier de données et le cache du moteur peuvent peser plusieurs gigaoctets.
