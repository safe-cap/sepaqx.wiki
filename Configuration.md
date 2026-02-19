# Configuration

Configuration is read from environment variables (`.env` optional).
For systemd deployments: `/etc/sepaqx/.env`.

## Core

- `LISTEN_IP` (default `127.0.0.1`)
- `LISTEN_PORT` (default `8089`)
- `QR_SIZE` (default `512`): global QR image size in pixels (`512..2048`)
- `KEYS_FILE` (default `./keys.json`)
- `REQUIRE_KEYS` (default `false`): require valid keys for ready state (invalid/missing keys -> `/readyz` returns `503`)
- `REQUIRE_API_KEY` (default `false`): disable public access and require valid API key
- `ALLOW_QUERY_API_KEY` (default `false`): allow `api_key` in query for GET/HEAD
- `AMOUNT_LENIENT_OCR` (default `false`): enable lenient OCR-style normalization for noisy EUR amount strings

## TLS

- `TLS_ENABLED` (default `false`)
- `TLS_CERT_FILE` (default `./tls/cert.pem`)
- `TLS_KEY_FILE` (default `./tls/key.pem`)
- `TLS_HOSTS` (default `localhost,127.0.0.1`)
- `TLS_AUTO_SELF_SIGNED` (default `true`)
- `TLS_CERT_DAYS` (default `365`)

## Limits and timeouts

- `READ_TIMEOUT_SEC` (default `10`)
- `WRITE_TIMEOUT_SEC` (default `15`)
- `IDLE_TIMEOUT_SEC` (default `60`)
- `READ_HEADER_TIMEOUT_SEC` (default `5`)
- `MAX_HEADER_BYTES` (default `1048576`)
- `MAX_BODY_BYTES` (default `8192`)
- `RATE_LIMIT_RPS` (default `10`)
- `RATE_LIMIT_BURST` (default `20`)

## Validation rules (high level)

- `name`: max 70 chars
- `purpose`: max 4 chars (uppercased, default `GDDS`)
- `remittance_reference`: max 25 chars
- `remittance_text`: max 140 chars
- `information`: max 70 chars
- `remittance_reference` and `remittance_text` are mutually exclusive

Amount:
- must be > 0
- max `99999999999` cents
- accepted examples: `30.12`, `30,12`, `EUR 30.12`, `30,12 €`
- non-EUR markers (`$`, `USD`) are rejected
- `amount_format` (optional) controls expected amount style:
  - `eur_dot` => `1234.56`
  - `eur_comma` => `1234,56`
  - `eur_grouped_space_comma` => `1 234,56`
  - `eur_grouped_dot_comma` => `1.234,56`
  - `auto_eur_lenient` => OCR/noisy EUR normalization mode
- `auto_eur_lenient` requires `AMOUNT_LENIENT_OCR=true`

Purpose:
- 4-letter ISO 20022/EPC-style code, uppercased, default `GDDS`
- common examples: `GDDS` (goods), `SALA` (salary), `PENS` (pension), `TAXS` (taxes), `SUPP` (supplier)
- SepaQX enforces format/length, while business meaning is selected by your domain/bank rules

Scheme:
- current support is `epc_sct` only
- keep `scheme` in requests for forward compatibility with future non-SEPA profiles

Rendering:
- per-key `qr_size` in `keys.json` (optional) overrides global `QR_SIZE` for that key (`512..2048`)


## Readiness behavior

- `/health` and `/healthz`: process liveness (`200 ok`)
- `/readyz`: service readiness
  - `200 ready` when runtime prerequisites are satisfied
  - `503 not ready` with reason when strict prerequisites are not met
- With `Accept: application/json`, `/readyz` returns JSON in not-ready mode (includes reason + request id).

## Proxy, logging, cache, diagnostics

- `TRUSTED_PROXY_CIDRS`
- `ACCESS_LOG`
- `CACHE_PNG_MAX_BYTES`, `CACHE_LOGO_MAX_BYTES`, `CACHE_TTL_SEC`, `CACHE_CONTROL`
- `ERROR_PNG_PATH`
- `PPROF_ENABLED`, `PPROF_LISTEN`

For complete production details, see [[Security-&-Production-Notes]].
