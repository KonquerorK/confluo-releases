# Providers

Un **provider** est une source de modèles : API cloud compatible OpenAI, Anthropic, Ollama, ou serveur local (LM Studio, llama.cpp, vLLM…). Chaque provider porte un identifiant stable (`id`) qui préfixe les noms de modèles : `source/modèle`.

## Ajouter un provider

**Réglages → Providers → Ajouter à partir d'un préréglage** (OpenAI, Anthropic, DeepSeek, Groq, Mistral, xAI, Together, Fireworks, Perplexity, OpenRouter, free-pi inférence, LM Studio, llama.cpp server, Personnalisé) ou **Personnalisé** pour saisir URL et type d'API.

Champs principaux :

- **Type d'API** : `openai`, `anthropic`, `ollama`, `openai_compatible`.
- **Identifiant** : minuscules, chiffres, `-` et `_` uniquement (ex. `free-pi`).
- **URL de base** : vide = URL par défaut du type ; format OpenAI `…/v1` ; format Anthropic sans `/v1`.
- **Clé API** : stockée dans le trousseau Windows, jamais en base, jamais affichée en clair ensuite. Laisser vide pour conserver la clé enregistrée ; « Retirer la clé » l'efface.
- **Modèles manuels** : ajout au clavier ou import depuis un catalogue (free-pi, OpenRouter, Ollama…).
- **Serveur local** : coche pour un serveur local (LM Studio, llama.cpp) ; utilisé aussi par le mode confidentialité.

## Clés API : stockage et nettoyage

- Compte trousseau : service `confluo`, compte `provider:<id>`.
- Toute clé collée depuis le presse-papiers est nettoyée automatiquement : espaces et retours à la ligne autour, guillemets/backticks englobants, préfixe `Bearer ` et caractères invisibles (BOM, largeur nulle). Le contenu de la clé n'est jamais modifié.
- En cas de 401/403, le message indique le **statut HTTP**, le **provider**, l'**URL appelée** et le détail renvoyé par le fournisseur — jamais la clé.
- Un test qui échoue avec « Clé API absente pour le provider « x » » signifie qu'aucune clé n'est enregistrée pour cet identifiant.

## Noms de modèles et alias

- Format canonique : `source/modèle` (`openai/gpt-4o`, `free-pi/deepseek-v4.1-flash`, `ollama/llama3.1`, `local/qwen2.5-coder`).
- Les alias (`fast`, `smart`…) regroupent une liste ordonnée de cibles avec repli automatique en cas d'erreur transitoire, d'auth ou de modèle absent. Gérables dans **Réglages → Modèles** ou par la CLI (`confluo alias set fast …`).

## Aptitude agentique (outils)

Chaque modèle affiche un badge d'aptitude : **Agentique**, **Partiel**, **Sans outils**, **Inconnu**.

- Estimation par nom de famille (`providers/src/capabilities.rs`), surchargeable par provider ou manuellement.
- **Tester l'aptitude agent** (pied du sélecteur de modèle) envoie une requête réelle avec un outil factice `get_time`. Le verdict est mis en cache (`model_probes.json`).
- Le test utilise exactement le même chemin que le chat (même clé, même en-tête, même URL) et le même modèle résolu.
- Surcharge manuelle : bouton « Outils » du pied du sélecteur (`model_overrides.json`).
- Modèle non agentique en mode Code : bannière proposant un modèle agentique, le mode conversation (sans outils) ou les outils par prompt.

## Effort de réflexion

Pour les modèles détectés comme compatibles (`reasoning`), un sélecteur **Effort de réflexion** apparaît dans la barre sous la zone de saisie (Chat et mode Code) : Auto (défaut du modèle), Faible, Moyen, Élevé, Max. Chaque adapter le traduit (`reasoning_effort` OpenAI, budget `thinking` Anthropic, `think` Ollama). Il est masqué pour les modèles sans raisonnement.

## Mode confidentialité

Dans **Réglages → Confidentialité**, seuls les modèles locaux (Ollama, moteur local, serveurs locaux marqués « local ») sont proposés et appelés. Toute cible distante est bloquée avec une erreur explicite.

## Tester un provider

Le bouton **Tester** vérifie l'accès à la liste des modèles (`/models`). Certains fournisseurs exposant `/models` publiquement, un test peut réussir même avec une clé invalide : le test d'aptitude agent (qui appelle réellement le chat) ou une conversation permet alors de révéler l'erreur d'authentification détaillée.
