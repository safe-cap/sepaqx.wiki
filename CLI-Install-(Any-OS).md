# CLI Install (Any OS)

This page is for CLI-only usage (`sepaqx generate`).

Use this when you do **not** need systemd service mode.

## Requirements

- Go 1.24+
- Git

## Option 1: Run without install

```bash
git clone https://github.com/safe-cap/sepaqx.git
cd sepaqx
go run . generate \
  --name "Example GmbH" \
  --iban "DE12500105170648489890" \
  --bic "INGDDEFFXXX" \
  --amount "49.90" \
  --out sepa-qr.png
```

## Option 2: Build local binary

Linux/macOS:

```bash
git clone https://github.com/safe-cap/sepaqx.git
cd sepaqx
go build -o sepaqx .
./sepaqx generate --name "Example" --iban "DE12500105170648489890" --bic "INGDDEFFXXX" --amount "49.90" --out sepa-qr.png
```

Windows (PowerShell):

```powershell
git clone https://github.com/safe-cap/sepaqx.git
cd sepaqx
go build -o sepaqx.exe .
.\sepaqx.exe generate --name "Example" --iban "DE12500105170648489890" --bic "INGDDEFFXXX" --amount "49.90" --out sepa-qr.png
```

## Option 3: Install binary to PATH

Linux/macOS:

```bash
go build -o sepaqx .
sudo install -m 0755 sepaqx /usr/local/bin/sepaqx
sepaqx generate --name "Example" --iban "DE12500105170648489890" --bic "INGDDEFFXXX" --amount "49.90" --out sepa-qr.png
```

Windows:
- build `sepaqx.exe`
- place it in a folder included in `PATH`

## Notes

- CLI mode does **not** require systemd
- CLI mode does **not** require `.env`
- `.env` is only relevant for server mode

For CLI flags and batch behavior, see [[CLI-Usage]].
For Debian/Ubuntu service install, see [[Install-(Debian---Ubuntu)]].
