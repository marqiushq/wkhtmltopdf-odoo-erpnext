### Odoo 19.0 (19.0.20261203), arm64

Image `odoo@sha256:bbd1adfd309c51fe0f37bb5393cd7af7daf4b0618abffefea7809659a33d73a0`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/49244291335.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | Odoo's image (Ubuntu 24.04) | 13 of 13 | reference | 49.87 s | reference |
| marqius-wkhtmltopdf 0.12.19 | Odoo's image (Ubuntu 24.04) | 13 of 13 | GO: nothing blocking and nothing to look at | 4.9 s (10.2× the reference) | yes |
| marqius-wkhtmltopdf 0.12.19 | Debian 13 | 13 of 13 | GO: nothing blocking and nothing to look at | 4.96 s (10.1× the reference) | yes |
