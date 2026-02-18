# Security & Production Notes

SepaQX is intended for production payment workflows, but deployment defaults should still be reviewed.

## Recommended baseline

- Keep service on internal interface unless required externally
- Use HTTPS (`TLS_ENABLED=true`) when traffic is not fully trusted
- Enable `REQUIRE_API_KEY=true` for non-public deployments
- Prefer `X-API-Key` header over query-based key passing

## API key handling

- `ALLOW_QUERY_API_KEY=false` is recommended by default
- Enabling query API key leaks secrets into URL surfaces (logs/history/referrers)
- If you must use query key in internal systems, restrict network and log access

## Reverse proxy setup

- Set `TRUSTED_PROXY_CIDRS` only for real trusted proxy ranges
- Client IP is taken from `X-Forwarded-For`/`X-Real-IP` only when peer is trusted

## Operational protections

- Rate limiting: `RATE_LIMIT_RPS` + `RATE_LIMIT_BURST`
- Request/body/header limits: `MAX_BODY_BYTES`, `MAX_HEADER_BYTES`
- Optional access logs: `ACCESS_LOG=true`

## pprof and diagnostics

- `PPROF_ENABLED` should remain disabled unless needed
- Bind pprof only to localhost/private network (`PPROF_LISTEN`)

## Data handling

- Service does not execute payments
- No telemetry/analytics in the service runtime
- Output is deterministic for identical normalized input + rendering config
