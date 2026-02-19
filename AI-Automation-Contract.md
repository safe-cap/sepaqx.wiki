# AI / Automation Contract

This page defines stable machine-facing behavior for SepaQX integrations.

## Stable JSON Fields

- `POST /sepa-qr/validate` (error response):
  - `ok`
  - `error_code`
  - `details`
  - `field`
  - `request_id`
- CLI `generate --format json`:
  - `ok`
  - `payload`
  - `amount_cents`
- CLI batch JSON (`--input ... --format json|png`):
  - `ok`
  - `total`
  - `succeeded`
  - `failed`
  - `items[]`

## Exit Code Rules

- CLI `generate`:
  - `0` on full success
  - non-zero on any error
  - batch mode returns non-zero if at least one item fails
- Test runner `tests/run.sh`:
  - `matrix = 1`
  - `cli-e2e = 2`
  - `load = 4`
  - `all = bitmask` (OR of failed suites)

## Backward Compatibility Policy

- Existing field names and semantics are kept stable.
- New capabilities are additive whenever possible.
- Any breaking behavior change is documented in `CHANGELOG.md`.

## Notes for Amount Parsing

- Preferred for noisy/OCR integrations: set explicit `amount_format`.
- Supported profiles:
  - `eur_dot`
  - `eur_comma`
  - `eur_grouped_space_comma`
  - `eur_grouped_dot_comma`
  - `auto_eur_lenient` (requires `AMOUNT_LENIENT_OCR=true`)
- Non-EUR currency markers are rejected.
See also: [[OCR-Amount-Input-Guidelines]]


## Compatibility Matrix

| Surface | Stability |
| --- | --- |
| `POST/GET/HEAD /sepa-qr` contract | Stable |
| `POST /sepa-qr/validate` JSON shape (`ok/error_code/details/field/request_id`) | Stable |
| CLI `generate --format json` fields (`ok/payload/amount_cents`) | Stable |
| CLI batch summary fields (`ok/total/succeeded/failed/items`) | Stable |
| Test runner exit code mapping (`matrix=1`, `cli-e2e=2`, `load=4`, `compatibility=8`, `all=bitmask`) | Stable |
| New fields/options | Additive |
