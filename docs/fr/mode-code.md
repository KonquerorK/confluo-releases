# Mode Code (agent)

Le mode Code fait travailler un modèle agentique dans un dossier de travail : lecture/écriture de fichiers, commandes, recherche web, tâches (todos), outils MCP, avec approbation des actions sensibles.

## Modes de permission

Choisis dans le panneau de contexte :

| Mode | Lecture | Écriture | Commandes / MCP |
|---|---|---|---|
| **Manuel** | libre | accord demandé | accord demandé |
| **Accepter les modifs** | libre | libre dans le dossier | accord demandé |
| **Plan** | libre | interdite (plan uniquement) | interdite |
| **Auto** | libre | libre | libres sauf commandes dangereuses |
| **Bypass** | libre | libre | tout libre (avertissement + confirmation) |

Les commandes manifestement destructrices (`rm -rf`, `git push --force`, `format`, `shutdown`…) demandent toujours un accord hors Bypass.

## Boucle d'agent : étapes, reprise et boucles

- **Limite d'étapes** : réglable dans **Réglages → Général → Étapes max de l'agent** (8 à 200, défaut **60** ; ancienne limite fixe : 24). Une étape = un appel modèle (+ les outils demandés).
- **Continuer** : quand la limite est atteinte (ou qu'une boucle est interrompue), un bandeau propose un bouton **Continuer** qui relance l'agent sur l'historique existant sans repartir de zéro.
- **Boucles inutiles** : si le modèle redemande exactement le même lot d'appels d'outils 3 fois de suite (noms + arguments comparés indépendamment de l'ordre des clés), la boucle est stoppée avec le message « boucle détectée » et le bouton Continuer.
- **Erreurs** : un échec du modèle (authentification, réseau…) n'affiche plus le faux message de limite d'étapes ; l'erreur réelle est conservée et le motif de fin est `error`.

## Outils intégrés

`list_dir`, `read_file`, `glob`, `grep`, `edit_file`, `write_file`, `run_command`, `todo_write`, `web_search`, `web_fetch`, plus les outils des serveurs MCP préfixés `mcp__<serveur>__<outil>`. Les données web sont traitées comme non fiables.

## Points de contrôle et diffs

Avant chaque lot d'écritures, un point de contrôle est créé (fichiers concernés). Le panneau latéral permet de revenir à un état antérieur, de consulter les diffs, de commenter une ligne (le commentaire est envoyé à l'agent) et de suivre les tâches.

## Modes d'outils pour modèles non agentiques

- **Natif** : appels d'outils du provider (recommandé).
- **Conversation (sans outils)** : contexte projet injecté, réponses en texte ; les blocs de code proposés ne sont pas exécutés automatiquement.
- **Outils par prompt** (expérimental) : le modèle répond avec un bloc JSON `{"tool": "...", "input": {...}}`, exécuté par Confluo après validation.

## Sessions et agents externes

- Chaque session Code est taguée `code` + dossier de travail (`ws:…`), séparée des conversations Chat.
- Des agents externes (ACP ou enveloppe CLI, ex. Rovo Dev) peuvent être choisis dans le sélecteur d'agent ; ils créent des sessions avec le tag `agent:<id>`.
- Envoi pendant un tour en cours : le message est mis en **file d'orientation** et inséré à la prochaine étape.
- Arrêt : bouton Stop ou touche Échap ; les commandes en cours sont tuées. Le bouton affiche « Arrêt en cours… » le temps que la génération se termine, et le texte déjà produit est conservé (`Génération interrompue.`).

## Importer des sessions free-pi / pi / Rovo Dev

- Bouton **Importer** (icône historique) dans l'en-tête de la barre latérale du **mode Code**.
- Un aperçu s'affiche avant l'import : destination (**Mode Code**), source, dossier de travail, modèle, nombre de messages, appels d'outils et fichiers modifiés. Les fichiers d'origine ne sont **jamais** modifiés, déplacés ni supprimés.
- Chaque session importée est une **copie indépendante** en mode Code (tag `code`, repère discret « Importée · source ») avec son dossier de travail (`ws:`), son modèle, ses messages, ses appels/résultats d'outils et ses éditions (diffs).
- Les sessions importées avant la correction (classées en Chat) sont reclassées automatiquement en Code au démarrage, sans perte de données.
- Supprimer une session importée ne touche pas l'original ; elle n'est plus proposée à l'import et ne peut plus être recréée.

## Suppression de l'historique

- Suppression simple ou multiple : la conversation, ses messages, son index de recherche et ses événements Code sont effacés dans une seule transaction, puis l'absence de résidu est vérifiée en base.
- En cas d'échec, le dialogue affiche l'erreur exacte et un bouton **Réessayer** ; pour une suppression multiple, les conversations restantes sont relancées ensemble.
- La suppression multiple est sérialisée côté stockage (transaction `BEGIN IMMEDIATE`, file d'écriture unique, WAL, attente 30 s) : plus d'erreur « database is locked ».
