# SepaQX

SepaQX is a lightweight HTTP/HTTPS service for generating SEPA EPC QR codes (SCT) as PNG images.

It is designed for:
- billing systems
- invoice/PDF generators
- ERP/accounting tools
- internal service integrations

SepaQX focuses on correctness, deterministic output, and production safety.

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

## Runtime Defaults

- Listen IP: `127.0.0.1`
- Listen port: `8089`
- Main endpoint: `/sepa-qr`

Project repository: https://github.com/safe-cap/sepaqx
- [[Wiki-Editing-Workflow]]
