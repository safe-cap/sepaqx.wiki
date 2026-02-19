# SepaQX

SepaQX is a lightweight HTTP/HTTPS service for generating SEPA EPC QR codes (SCT) as PNG images.

It is designed for:
- billing systems
- invoice/PDF generators
- ERP/accounting tools
- internal service integrations

SepaQX focuses on correctness, deterministic output, and production safety.

## Compatibility Promise

- Stable API/CLI contracts are preserved for existing integrations.
- New capabilities are additive when possible.
- Breaking changes are explicitly documented in `CHANGELOG.md`.
- Machine-facing guarantees (JSON fields, exit codes): [[AI-Automation-Contract]].

## Start in 2 Minutes

If SepaQX is already running, generate one QR PNG with a single call:

```bash
curl -o sepa-qr.png "http://127.0.0.1:8089/sepa-qr?name=Example%20GmbH&iban=DE12500105170648489890&bic=INGDDEFFXXX&amount=49.90&remittance_reference=INV-1"
```

Then continue with [[Quick-Start]] for installation paths and production setup.

## What To Read First

- [[Quick-Start]]
- [[Install-(Debian---Ubuntu)]] (server mode on Debian/Ubuntu)
- [[CLI-Install-(Any-OS)]] (CLI-only on any OS)
- [[Deployment-Runbook-(Internal-LAN)]] (ops-focused internal deployment)
- [[API]]
- [[Configuration]]
- [[CLI-Usage]]
- [[Security-&-Production-Notes]]
- [[AI-Automation-Contract]]
- [[OCR-Amount-Input-Guidelines]]

## Key Capabilities

- EPC-compliant SEPA QR generation
- PNG output for documents and workflows
- Public mode or API-key mode
- Per-key visual customization (logo/palette/gradients/styles)
- Validation endpoint for pre-checking input
- Health/readiness/version endpoints


## Field Cheatsheet

| Field | Type | What to put | Rules |
| --- | --- | --- | --- |
| `scheme` | string | `epc_sct` | Default `epc_sct`; currently only this value is supported. Keep field for future schemes. |
| `amount` | string/number | EUR amount, e.g. `49.90` or `49,90` | Must be `> 0`, max `99999999999` cents; non-EUR markers rejected. |
| `amount_format` | string (optional) | `eur_dot`, `eur_comma`, `eur_grouped_space_comma`, `eur_grouped_dot_comma`, `auto_eur_lenient` | Use for explicit parser control; `auto_eur_lenient` needs `AMOUNT_LENIENT_OCR=true`. |
| `purpose` | string (optional) | 4-letter code, e.g. `GDDS`, `SALA`, `PENS`, `TAXS`, `SUPP` | Uppercased, max 4 chars; default `GDDS`. |
| `remittance_reference` | string (optional) | Structured reference, e.g. invoice ref | Max 25 chars; mutually exclusive with `remittance_text`. |
| `remittance_text` | string (optional) | Free text payment note | Max 140 chars; mutually exclusive with `remittance_reference`. |
| `information` | string (optional) | Extra note | Max 70 chars. |

Full details: [[API]] and [[Configuration]].

## Runtime Defaults

- Listen IP: `127.0.0.1`
- Listen port: `8089`
- Main endpoint: `/sepa-qr`

Project repository: https://github.com/safe-cap/sepaqx
