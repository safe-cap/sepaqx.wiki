# API

Base endpoints:

- `GET /health` or `GET /healthz` → `text/plain` (`ok`)
- `GET /readyz` → `text/plain` (`ready`)
- `GET /version` → `application/json`
- `POST|GET|HEAD /sepa-qr` → `image/png` (QR as PNG) or JSON error
- `POST /sepa-qr/validate` → `application/json` (input validation only)

Every response includes `X-Request-ID`.

---

## Authentication (optional)

API key extraction order:

1. `X-API-Key: <key>`
2. `Authorization: Bearer <key>`
3. Query parameter `?api_key=<key>` **only if enabled** (server config)

If `REQUIRE_API_KEY=true` and no key is provided, the server returns `401 unauthorized`.

If a key is provided but invalid, the server returns `401 unauthorized` (no fallback to public mode).

---

## `POST /sepa-qr` (generate QR from JSON)

### Request

`Content-Type: application/json`

```json
{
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

### Fields

Required:

- `name` (max 70 chars after trimming)
- `iban` (spaces are removed, uppercased, must be valid IBAN)
- `bic` (required, must match BIC format)
- `amount` (required)

Optional:

- `purpose` (default: `GDDS`, uppercased, max 4 chars)
- `remittance_reference` (max 25 chars)
- `remittance_text` (max 140 chars)
- `information` (max 70 chars)

Rules:

- `remittance_reference` and `remittance_text` are **mutually exclusive**
- Values longer than the limits are **truncated** (except invalid `amount`, `iban`, `bic`)

### Amount format

- Regex: `^\d{1,12}([.,]\d{1,2})?$`
- Examples: `10`, `10.5`, `10.50`, `10,50`
- Must be `> 0`
- Max: `999999999.99` EUR (server limit: cents `<= 99999999999`)

### Response (success)

- `200 OK`
- `Content-Type: image/png`
- `ETag: "<sha256>"` (content hash)

The QR is returned as PNG bytes.

Notes:

- **Public mode** (no API key): fixed output (512px, black on transparent, no logo)
- **API key mode**: per-key styling may apply (palette/gradients/logo/rounded modules), but the input schema stays the same.

### Errors

By default, errors are returned as a **PNG error image** with headers:

- `Content-Type: image/png`
- `X-Error-Code: <error_code>`
- `X-Request-ID: <id>`
- `Cache-Control: no-store`

To force **JSON errors**:
- add `?format=json`, or
- send `Accept: application/json` (and not `image/png`)

JSON error format:

```json
{
  "ok": false,
  "error_code": "invalid_input",
  "details": "invalid iban",
  "field": "iban",
  "request_id": "…"
}
```

---

## `GET /sepa-qr` (generate QR from query params)

Same output as `POST /sepa-qr`, but parameters come from the query string:

- `name`
- `iban`
- `bic`
- `amount`
- `purpose`
- `remittance_reference`
- `remittance_text`
- `information`

Example:

```bash
curl -o qr.png "http://127.0.0.1:8080/sepa-qr?name=Example%20Company&iban=DE89370400440532013000&bic=COBADEFFXXX&amount=12.34&remittance_reference=INV-1"
```

`HEAD /sepa-qr` is supported:
- returns only headers (no body)
- special case: a **bare** `HEAD /sepa-qr` with no query is allowed only when public access is allowed.

`OPTIONS /sepa-qr` returns `204 No Content` and an `Allow` header.

---

## `POST /sepa-qr/validate` (validate only)

Validates input without generating a QR.

### Request

`Content-Type: application/json` (same schema as `POST /sepa-qr`)

### Response

Success:

```json
{ "ok": true, "request_id": "…" }
```

Failure:

```json
{
  "ok": false,
  "error_code": "invalid_input",
  "details": "amount must be > 0",
  "field": "amount",
  "request_id": "…"
}
```

---

## Error codes and HTTP status mapping

- `invalid_json` → `400`
- `invalid_input` → `400`
- `unauthorized` → `401`
- `rate_limited` → `429`
- `method_not_allowed` → `405`
- `payload_build_failed` → `500`
- `qr_encode_failed` → `500`
