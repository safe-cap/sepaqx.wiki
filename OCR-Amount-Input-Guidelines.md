# OCR Amount Input Guidelines

Use these rules for OCR/noisy integrations to reduce mis-parse risk.

## Recommended Contract

- Always send `amount_format` explicitly.
- Prefer canonical amount strings over free-text fragments.
- Do not send currency mixes in one field.

## Allowed `amount_format` Profiles

- `eur_dot`: `1234.56`
- `eur_comma`: `1234,56`
- `eur_grouped_space_comma`: `1 234,56`
- `eur_grouped_dot_comma`: `1.234,56`
- `auto_eur_lenient`: only for OCR cleanup, and only when `AMOUNT_LENIENT_OCR=true`

## Strict Recommendations for OCR Pipelines

- Normalize upstream and send one clean numeric token.
- Strip unrelated text before sending (`Invoice`, `Total`, etc.).
- Keep exactly one amount per request field.
- Reject low-confidence OCR lines instead of guessing.
- If confidence is low, send to manual review.

## Rejected/Unsafe Patterns

- Mixed currency markers in one value (e.g. `EUR10USD`, `€ 10 $`).
- Ambiguous values without agreed format profile.
- Multiple `amount` query parameters in one request.

## Example (Preferred)

```json
{
  "amount": "1 234,50",
  "amount_format": "eur_grouped_space_comma"
}
```
