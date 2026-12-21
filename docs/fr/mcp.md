# MCP (Model Context Protocol)

Confluo agit dans les deux sens :

1. **Client MCP** : il se connecte à des serveurs MCP pour donner de nouveaux outils à l'agent du mode Code.
2. **Serveur MCP stdio** : il expose ses propres outils à d'autres clients (Claude Desktop, IDE, agents).

## Client MCP : ajouter un serveur

**Réglages → MCP**. Les serveurs sont enregistrés dans `<données>/mcp_servers.json`.

- Champs : identifiant, commande et arguments (serveur stdio local) ou URL (selon transport pris en charge), variables d'environnement éventuelles.
- Les secrets ne doivent pas être mis en clair dans les journaux ; les sorties d'outils restent des données non fiables.
- Les outils exposés à l'agent sont préfixés `mcp__<serveur>__<outil>` et soumis au mode de permission courant (accord demandé en Manuel, Accepter les modifs et Auto ; interdits en Plan).
- Un bouton de test vérifie la connexion et la liste des outils.
- Les erreurs de serveur sont isolées : un serveur indisponible n'empêche pas l'agent de fonctionner.

Pour une configuration MCP de ligne de commande FreePi/pi, voir la documentation de ces clients (`/mcp login <serveur>` dans FreePi, fichier `~/.free-pi/agent/mcp.json`). Confluo utilise son propre fichier `mcp_servers.json`.

## Serveur MCP Confluo (stdio)

La CLI expose `confluo mcp` : protocole MCP JSON-RPC 2.0, un message par ligne sur l'entrée/sortie standard ; les logs vont sur stderr (stdout réservé au protocole).

Outils exposés :

- `list_models` : modèles disponibles avec leurs capacités ;
- `chat` : envoie un prompt à un modèle (`prompt`, `model` facultatif, `system` facultatif) ;
- `list_conversations` : historique enregistré avec recherche plein texte facultative ;
- `get_conversation` : conversation au format Markdown (branche active).

Exemple de configuration côté client MCP :

```json
{
  "mcpServers": {
    "confluo": {
      "command": "confluo",
      "args": ["mcp"]
    }
  }
}
```

Le serveur hérite du dossier de données de Confluo (ou de `CONFLUO_DATA_DIR`). Les clés API restent dans le trousseau et ne transitent jamais dans les messages MCP.
