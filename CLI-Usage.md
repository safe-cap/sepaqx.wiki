# CLI Usage

For CLI installation options (any OS), see [[CLI-Install-(Any-OS)]].

SepaQX supports local CLI generation via:

```bash
sepaqx generate [flags]
```

## Single record

```bash
sepaqx generate \
  --name "Receiver Name" \
  --iban "DE12500105170648489890" \
  --bic "INGDDEFFXXX" \
  --amount "49.90" \
  --out sepa-qr.png
```

## Main flags

- `--name` (required)
- `--scheme` (optional, default `epc_sct`; currently only `epc_sct` is supported)
- `--iban` (required)
- `--bic` (required)
- `--amount` (required)
- `--amount-format` (optional explicit amount profile: `eur_dot|eur_comma|eur_grouped_space_comma|eur_grouped_dot_comma|auto_eur_lenient`)
- `--purpose` (optional, default `GDDS`)
- `--remittance-reference` (optional)
- `--remittance-text` (optional)
- `--information` (optional)
- `--out` output path, or `-` for stdout in single mode
- `--format` `png|payload|json` (default `png`)
- `--input` path to batch JSON (`[]` or `{"items":[]}`)

## Output formats

- `png`: PNG bytes
- `payload`: EPC payload text
- `json`: machine-readable output including `ok`, `payload`, `amount_cents`

## Batch mode

```bash
sepaqx generate --input payments.json --format png --out ./out
```

Notes:
- for batch `png`, output files are named `sepa-qr-1.png`, `sepa-qr-2.png`, ...
- batch `png` does not support `--out -`

## Exit behavior

- exit `0`: all items successful
- non-zero exit: parse/IO error or at least one failed item in batch
- batch `json`/`png` still prints per-item results even when exit is non-zero
- batch `json`/`png` includes top-level summary fields: `ok`, `total`, `succeeded`, `failed`

## Automation and agent workflows

- deterministic output for identical normalized input
- machine-readable JSON output for both single and batch flows
- explicit process exit behavior for reliable pipeline orchestration
