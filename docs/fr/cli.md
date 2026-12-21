# CLI `confluo`

La CLI partage la même base, les mêmes providers et le même trousseau que l'application. Binaire : `target/debug/confluo` ou `target/release/confluo` (crate `confluo-cli`).

## Langue (français / anglais)

La CLI est internationalisée (`cli/src/i18n.rs`). Ordre de priorité :

1. option globale `--lang fr|en`
2. variable d'environnement `CONFLUO_LANG`
3. réglage d'interface de l'application (`settings.language`, français par défaut)

L'aide (`--help`, aide des sous-commandes et des arguments), les sorties et les messages d'erreur (préfixe « Erreur : » / « Error: ») suivent cette langue.

```bash
confluo --lang en --help
CONFLUO_LANG=en confluo models
```

## Commandes principales

```bash
confluo serve [--port 11500] [--bind 127.0.0.1]
confluo models
confluo chat <modèle> [message…] [--system …] [--thinking]
confluo providers list
confluo providers add --id groq --kind openai-compatible --base-url https://api.groq.com/openai/v1 --api-key-stdin
confluo providers remove <id>
confluo providers test <id>
confluo alias list
confluo alias set fast groq/llama-3.3-70b openai/gpt-4o-mini
confluo alias rm fast
confluo token status|regenerate|delete
confluo mcp
```

Options globales : `--data-dir <dossier>` (sinon `CONFLUO_DATA_DIR`, sinon dossier applicatif), `--lang fr|en`.

## Comportement notable

- `serve` : écoute sur `127.0.0.1:11500` par défaut ; une autre adresse ou `require_token` exige un token (`confluo token regenerate`). Affiche l'URL de base pour les clients OpenAI et rappelle le mode confidentialité s'il est actif.
- Clés API : `--api-key-stdin` lit la clé sur l'entrée standard sans l'exposer dans l'historique du shell ; la clé est nettoyée (espaces, guillemets, préfixe `Bearer `) puis stockée dans le trousseau.
- `chat` : streaming sur stdout, raisonnement sur stderr avec `--thinking`, jeton d'usage en fin de réponse.
- `models` : une ligne par modèle (`source/modèle`, type local/cloud, badges vision/outils/raisonnement) puis les alias.
- Les journaux techniques (tracing) vont sur stderr et restent en français ; la sortie utilisateur est localisée.
