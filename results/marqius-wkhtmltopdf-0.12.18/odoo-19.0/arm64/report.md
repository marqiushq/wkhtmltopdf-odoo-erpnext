### Odoo 19.0 (19.0.20261123), arm64

Image `odoo@sha256:c30b26d599d06c2fe9ce5c215725f034ad7636326b4f9ce2469eabb5e59ea1a3`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/46647635195.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | Odoo's image (Ubuntu 24.04) | 13 of 13 | reference | 49.65 s | reference |
| marqius-wkhtmltopdf 0.12.18 | Odoo's image (Ubuntu 24.04) | 13 of 13 | GO: nothing blocking and nothing to look at | 4.83 s (10.3× the reference) | yes |
| marqius-wkhtmltopdf 0.12.18 | Debian 13 | 13 of 13 | GO: nothing blocking and nothing to look at | 4.84 s (10.3× the reference) | yes |
