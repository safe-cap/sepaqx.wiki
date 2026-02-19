# API

Base endpoints:

- `GET /health` or `GET /healthz` => `text/plain` (`ok`)
- `GET /readyz` => readiness probe (`200 ready` or `503 not ready` with reason)
- `GET /version` => `application/json`
- `POST|GET|HEAD /sepa-qr` => `image/png` (QR as PNG) or JSON error
- `POST /sepa-qr/validate` => `application/json` (validation only)

Every response includes `X-Request-ID`.

---

## Authentication

API key extraction order:

1. `X-API-Key: <key>`
2. `Authorization: Bearer <key>`
3. Query parameter `?api_key=<key>` only when `ALLOW_QUERY_API_KEY=true`

If `REQUIRE_API_KEY=true` and no key is provided, server returns `401 unauthorized`.
If a key is provided but invalid, server returns `401 unauthorized` (no fallback to public mode).

---

## POST /sepa-qr

`Content-Type: application/json`

```json
{
  "scheme": "epc_sct",
  "name": "Example Company",
  "iban": "DE89370400440532013000",
  "bic": "COBADEFFXXX",
  "amount": "123.45",
  "purpose": "GDDS",
  "remittance_reference": "INV-2026-001",
  "remittance_text": "",
  "information": "Optional note"
}
```

Required fields:
- `name`
- `iban`
- `bic`
- `amount`

Optional fields (explained):
- `scheme`: payment scheme identifier. Default is `epc_sct`. Current server support: only `epc_sct`.
  Keep this field in clients for forward compatibility (future profiles may be added under other scheme names without breaking existing `epc_sct` requests).
- `amount_format`: explicit amount parsing profile for integrations that must control decimal/group separators.
  Supported values:
  - `eur_dot` => `1234.56`
  - `eur_comma` => `1234,56`
  - `eur_grouped_space_comma` => `1 234,56`
  - `eur_grouped_dot_comma` => `1.234,56`
  - `auto_eur_lenient` => OCR/noisy EUR cleanup mode (requires `AMOUNT_LENIENT_OCR=true`)
- `purpose`: 4-letter purpose code, uppercased, max 4 chars, default `GDDS`.
  SepaQX validates format/length; semantic ownership of the chosen code is at business/bank-policy level.
  Common ISO 20022/EPC-style examples:
  - `GDDS` => goods-related payment
  - `SALA` => salary
  - `PENS` => pension
  - `TAXS` => taxes
  - `SUPP` => supplier payment
- `remittance_reference`: structured reference, max 25 chars.
- `remittance_text`: unstructured text, max 140 chars.
- `information`: optional note, max 70 chars.

Rules:
- `remittance_reference` and `remittance_text` are mutually exclusive
- over-limit text fields are truncated

Amount rules:
- must be `> 0`
- max `99999999999` cents
- accepted examples: `10`, `10.5`, `10.50`, `10,50`, `EUR 10.50`, `10,50 €`
- non-EUR markers (`$`, `USD`) are rejected
- `amount_format` can enforce strict parsing profile (`eur_dot`, `eur_comma`, grouped variants)
- `auto_eur_lenient` requires `AMOUNT_LENIENT_OCR=true`
- with `AMOUNT_LENIENT_OCR=true`, additional OCR-like EUR forms are normalized (e.g. `EUR 1 234,50`, `1.234,50 €`)

Success:
- `200 OK`
- `Content-Type: image/png`
- `ETag` header present

Notes:
- public mode output: 512px, black on transparent, no logo
- key mode: per-key style may apply (palette/gradient/logo/module style)
- PNG size uses global `QR_SIZE` and can be overridden per key by `qr_size` in `keys.json`

### Errors

Default error type on `/sepa-qr`: PNG error image.

To force JSON error:
- add `?format=json`, or
- send `Accept: application/json` (without `image/png` preference)

JSON error shape:

```json
{
  "ok": false,
  "error_code": "invalid_input",
  "details": "invalid iban",
  "field": "iban",
  "request_id": "..."
}
```

---

## GET /sepa-qr

Same behavior as `POST /sepa-qr`, but values come from query parameters.

Query fields:
- `scheme`, `name`, `iban`, `bic`, `amount`, `amount_format`, `purpose`
- `remittance_reference`, `remittance_text`, `information`

Validation note:
- duplicate query parameters are rejected (e.g. two `amount` values -> `400 invalid_input`)

Example:

```bash
curl -o qr.png "http://127.0.0.1:8089/sepa-qr?name=Example%20Company&iban=DE89370400440532013000&bic=COBADEFFXXX&amount=12.34&remittance_reference=INV-1"
```

---

## HEAD /sepa-qr

- returns headers only (no body)
- bare `HEAD /sepa-qr` without query is intended as a lightweight liveness-style check
- bare `HEAD /sepa-qr` without query is allowed only when public mode is allowed
- if `REQUIRE_API_KEY=true`, bare `HEAD /sepa-qr` returns `401`

For strict health checks: use `/health` for liveness and `/readyz` for readiness. `/readyz` returns `503` when strict prerequisites are not satisfied.

`OPTIONS /sepa-qr` returns `204 No Content` with `Allow` header.

---

## POST /sepa-qr/validate

Validates input only (no PNG generation).

- method: `POST`
- body: same JSON schema as `POST /sepa-qr`
- response: always JSON
- auth behavior follows global auth rules (`REQUIRE_API_KEY`, valid key checks)

Success:

```json
{ "ok": true, "request_id": "..." }
```

Failure:

```json
{
  "ok": false,
  "error_code": "invalid_input",
  "details": "amount must be > 0",
  "field": "amount",
  "request_id": "..."
}
```

---


## Readiness details

- `/health` and `/healthz` report liveness only.
- `/readyz` reports service readiness:
  - `200` + `ready` when ready
  - `503` + reason when not ready
- If `Accept: application/json` is set on `/readyz`, not-ready response is JSON (`ok=false`, `status`, `reason`, `request_id`).

## Error codes

- `invalid_json` => `400`
- `invalid_input` => `400`
- `unauthorized` => `401`
- `rate_limited` => `429`
- `method_not_allowed` => `405`
- `payload_build_failed` => `500`
- `qr_encode_failed` => `500`
