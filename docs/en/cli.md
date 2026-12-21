# CLI `confluo`

The CLI shares the same database, providers and keyring as the application. Binary: `target/debug/confluo` or `target/release/confluo` (crate `confluo-cli`).

## Language (French / English)

The CLI is internationalized (`cli/src/i18n.rs`). Priority order:

1. global option `--lang fr|en`
2. environment variable `CONFLUO_LANG`
3. application UI setting (`settings.language`, French by default)

```bash
confluo --lang en --help
CONFLUO_LANG=en confluo models
```

## Main commands

```bash
confluo serve [--port 11500] [--bind 127.0.0.1]
confluo models
confluo chat <model> [message…] [--system …] [--thinking]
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

Global options: `--data-dir <folder>` (otherwise `CONFLUO_DATA_DIR`, otherwise app data folder), `--lang fr|en`.

## Notable behaviour

- `serve`: listens on `127.0.0.1:11500` by default; another address or `require_token` requires a token (`confluo token regenerate`). Prints the base URL for OpenAI clients.
- API keys: `--api-key-stdin` reads the key from stdin without exposing it in shell history; the key is sanitized then stored in the keyring.
- `chat`: streams to stdout, reasoning to stderr with `--thinking`, usage tokens at the end.
- `models`: one line per model (`source/model`, local/cloud, vision/tools/reasoning badges) then aliases.
