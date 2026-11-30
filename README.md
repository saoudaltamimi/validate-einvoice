# saoudaltamimi/validate-einvoice

GitHub Action that validates e-invoices in your repository – **XRechnung 3.0 (UBL/CII), ZUGFeRD / Factur-X XML,
Peppol BIS 3.0, KSeF FA(3) and PINT-AE** – with the official validators (KoSIT XRechnung configuration,
CEN EN 16931 and Peppol Schematron, Polish Ministry of Finance XSD) through the free Valifakt API.
Each failing rule becomes an annotation on the file, and a summary table is added to the job.

Online validation is **free** and needs no account or API key. It is rate-limited per minute (per IP address), so a
large batch can get HTTP 429. Use `mode: offline` if invoice files must not leave the runner, or `online-fallback` to
fall back to the offline checks when the API is unavailable.

```yaml
name: e-invoices
on: [pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: saoudaltamimi/validate-einvoice@v1
        with:
          files: |
            fixtures/**/*.xml
            out/invoices/*.xml
```

## Inputs

| Input | Default | |
|---|---|---|
| `files` | – | Files or globs, space/newline separated |
| `mode` | `online` | `online`, `offline` (no upload: KSeF XSD + EN 16931 core checks) or `online-fallback` |
| `fail-on-warnings` | `false` | Fail on warnings too |
| `api-key` | – | Optional Pro/Office key (`${{ secrets.VALIFAKT_API_KEY }}`); not needed for validation |
| `api-url` | `https://valifakt.com` | |
| `cli-version` | `0.1.3` | [`valifakt-cli`](https://github.com/saoudaltamimi/valifakt-cli) release, installed from GitHub |

Output `result`: `valid` or `invalid`.

## Typical uses

- Test that your invoicing code still produces valid XRechnung / Peppol after a change.
- Gate generated KSeF FA(3) files before they are sent.
- Check sample files in an ERP or e-commerce plugin repository.

## Privacy

In `online` mode the files are uploaded to valifakt.com (servers in Germany), validated and deleted.
See https://valifakt.com/en/privacy.html. `offline` mode uploads nothing; it is a pre-flight check, not the
full official rule set (see the [CLI README](https://github.com/saoudaltamimi/valifakt-cli#what-the-offline-check-does-not-do)).

MIT licensed. Made by [Valifakt](https://valifakt.com/en/) – convert PDF, Excel or Word invoices into
XRechnung, ZUGFeRD, KSeF FA(3) and Peppol.
