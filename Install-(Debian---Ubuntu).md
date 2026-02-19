# Install (Debian / Ubuntu)

This page covers **server mode** installation via APT and systemd.

If you only need CLI (`sepaqx generate`) on any OS, use [[CLI-Install-(Any-OS)]].

## 1) Install prerequisites

```bash
sudo apt update
sudo apt install -y curl gpg
```

## 2) Add repository key and source

```bash
curl -fsSL https://install.safe-cap.com/linux/apt/pubkey.gpg | sudo gpg --dearmor -o /usr/share/keyrings/safe-cap.gpg
```

```bash
echo "deb [signed-by=/usr/share/keyrings/safe-cap.gpg] https://install.safe-cap.com/linux/apt stable main" | sudo tee /etc/apt/sources.list.d/safe-cap.list
```

## 3) Install package

```bash
sudo apt update
sudo apt install -y sepaqx
```

Installed paths:
- binary: `/usr/bin/sepaqx`
- config dir: `/etc/sepaqx`
- env file: `/etc/sepaqx/.env`

## 4) Configure service

Create/update `/etc/sepaqx/.env`:

```env
LISTEN_IP=127.0.0.1
LISTEN_PORT=8089
REQUIRE_API_KEY=false
REQUIRE_KEYS=false
ALLOW_QUERY_API_KEY=false
```

If you use API keys, place `keys.json` at:
- `/etc/sepaqx/keys.json`

## 5) Start and verify

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sepaqx
sudo systemctl status sepaqx --no-pager
```

Health checks:

```bash
curl http://127.0.0.1:8089/health
curl http://127.0.0.1:8089/readyz
```

Expected text responses:
- `/health` => `ok`
- `/readyz` => `ready` when service is ready; otherwise `503 not ready` with reason

## 6) Update / uninstall

Update:

```bash
sudo apt update
sudo apt upgrade -y sepaqx
```

Uninstall:

```bash
sudo systemctl stop sepaqx
sudo apt remove -y sepaqx
```
