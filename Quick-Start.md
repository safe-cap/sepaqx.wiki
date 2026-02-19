# Quick Start

Choose one path:
- Server mode (Debian/Ubuntu + systemd): [[Install-(Debian---Ubuntu)]]
- CLI-only mode (any OS with Go): [[CLI-Install-(Any-OS)]]
- Internal LAN runbook (ops-focused): [[Deployment-Runbook-(Internal-LAN)]]

## Server quick path

### 1) Configure `.env`

Example (`/etc/sepaqx/.env`):

```env
LISTEN_IP=127.0.0.1
LISTEN_PORT=8089
REQUIRE_API_KEY=false
REQUIRE_KEYS=false
ALLOW_QUERY_API_KEY=false
```

Restart service:

```bash
sudo systemctl restart sepaqx
```

### 2) Check service

```bash
curl -i http://127.0.0.1:8089/health
curl -i http://127.0.0.1:8089/readyz
curl -i http://127.0.0.1:8089/version
```

Expected bodies:
- `/health` and `/healthz`: `ok`
- `/readyz`: `ready` when service is ready; otherwise `503 not ready` with reason
- `/version`: JSON object

### 3) Generate first QR (POST)

```bash
curl -X POST "http://127.0.0.1:8089/sepa-qr" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Example GmbH",
    "iban": "DE12500105170648489890",
    "bic": "INGDDEFFXXX",
    "amount": "49.90",
    "purpose": "GDDS",
    "remittance_text": "Invoice 2026-0001"
  }' \
  --output sepa-qr.png
```

### 4) Validate input without generating PNG

```bash
curl -X POST "http://127.0.0.1:8089/sepa-qr/validate" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Example GmbH",
    "iban": "DE12500105170648489890",
    "bic": "INGDDEFFXXX",
    "amount": "49.90"
  }'
```

For full endpoint details, see [[API]].
