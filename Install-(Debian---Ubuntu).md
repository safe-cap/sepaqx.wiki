SepaQX is distributed via the **SAFE-CAP APT repository**.
A standard `apt install` will NOT work until the repository and GPG key are added.

## 1) Install required tools

```bash
sudo apt update
sudo apt install -y curl gpg
```

## 2) Add the SAFE-CAP repository

### Import repository GPG key

```bash
curl -fsSL https://install.safe-cap.com/linux/apt/pubkey.gpg | sudo gpg --dearmor -o /usr/share/keyrings/safe-cap.gpg
```

### Add APT source

```bash
echo "deb [signed-by=/usr/share/keyrings/safe-cap.gpg] https://install.safe-cap.com/linux/apt stable main" | sudo tee /etc/apt/sources.list.d/safe-cap.list
```

## 3) Install SepaQX

```bash
sudo apt update
sudo apt install sepaqx
```

This will install:

- binary: `/usr/bin/sepaqx`
- config directory: `/etc/sepaqx`
- systemd service: `sepaqx.service`

## 4) Service management

```bash
sudo systemctl enable sepaqx
sudo systemctl start sepaqx
sudo systemctl status sepaqx
```

## 5) Configuration

Configuration is read from:

```text
/etc/sepaqx/.env
```

Example:

```env
LISTEN_IP=127.0.0.1
# Bind address for the server
LISTEN_PORT=8089
# Listen port
REQUIRE_API_KEY=false
# Require valid API key for every request (disables public access)
```

After changes:

```bash
sudo systemctl restart sepaqx
```

## 6) Health check

```bash
curl http://127.0.0.1:8089/readyz
```

Expected response:

```json
{ "status": "ok" }
```

## Update

```bash
sudo apt update
sudo apt upgrade
```

## Uninstall

```bash
sudo systemctl stop sepaqx
sudo apt remove sepaqx
```
