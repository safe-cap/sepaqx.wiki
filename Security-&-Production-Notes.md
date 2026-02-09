SepaQX is designed for **production use in financial workflows**.

## Security principles

- No external network calls
- No telemetry or analytics
- No dynamic code execution
- Strict input validation
- Optional API key enforcement

## Operational notes

- Suitable for internal networks
- Can be placed behind reverse proxies
- Designed for embedding into invoice pipelines
- Deterministic output ensures auditability

## Recommendation

For public exposure:

- disable public mode
- use API keys
- apply rate limiting via reverse proxy
