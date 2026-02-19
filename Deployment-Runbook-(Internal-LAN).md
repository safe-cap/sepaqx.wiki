# Deployment Runbook (Internal LAN)

This runbook is for fast deployment in a trusted internal network.
Commands below assume you are running as `root`.

## 1) Install package

```bash
apt update
apt upgrade -y
apt install -y curl gnupg

curl -fsSL https://install.safe-cap.com/linux/apt/pubkey.gpg | gpg --dearmor -o /usr/share/keyrings/safe-cap.gpg
echo "deb [signed-by=/usr/share/keyrings/safe-cap.gpg] https://install.safe-cap.com/linux/apt stable main" > /etc/apt/sources.list.d/safe-cap.list

apt update
apt install -y sepaqx
systemctl enable --now sepaqx
systemctl status sepaqx
```

## 2) Local health check

```bash
curl http://localhost:8089/healthz
```

Expected output: `ok`

## 3) Prepare key and logo

```bash
mkdir -p /opt/sepaqx
chown -R sepaqx:sepaqx /opt/sepaqx
curl -o /opt/sepaqx/logo.png "https://safe-cap.com/assets/img/safe-cap-short-dark.png"
```

Create `/etc/sepaqx/keys.json`:

```json
{
  "keys": [
    {
      "key": "my-secret-api-key-1",
      "name": "client-a",
      "logo_path": "/opt/sepaqx/logo.png",
      "logo_bg_shape": "circle",
      "palette": { "fg": "#000000", "bg": "#ffffff" },
      "fg_gradient": { "from": "#7a5cff", "to": "#3aa8ff", "angle": 45 },
      "bg_gradient": { "from": "#ffffff", "to": "#eef6ff", "angle": 45 },
      "corner_radius": 24,
      "module_style": "blob",
      "module_radius": 0.5,
      "quiet_zone": 2
    }
  ]
}
```

## 4) Configure service

Create `/etc/sepaqx/.env`:

```env
LISTEN_IP=0.0.0.0
LISTEN_PORT=8089
ALLOW_QUERY_API_KEY=true
TLS_ENABLED=false
```

Restart:

```bash
systemctl restart sepaqx
```

## 5) Remote health check

```bash
curl http://192.168.169.104:8089/healthz
```

## 6) Generate QR (public mode)

```bash
curl -o qr_def.png "http://192.168.169.104:8089/sepa-qr?name=Example%20Company&iban=DE89370400440532013000&bic=COBADEFFXXX&amount=12.34&remittance_reference=INV-1"
```

## 7) Generate QR (key mode with logo/style)

```bash
curl -o qr_logo.png -H "X-API-Key: my-secret-api-key-1" "http://192.168.169.104:8089/sepa-qr?name=Example%20Company&iban=DE89370400440532013000&bic=COBADEFFXXX&amount=12.34&remittance_reference=INV-1"
```

## Security notes

- `ALLOW_QUERY_API_KEY=true` is acceptable only for trusted internal environments.
- For stricter production mode, prefer:
  - `REQUIRE_KEYS=true`
  - `REQUIRE_API_KEY=true`
  - key via `X-API-Key` header
