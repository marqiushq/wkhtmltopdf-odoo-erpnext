### Odoo 18.0 (18.0.20261124), arm64

Image `odoo@sha256:364b17dfcf0019c9e5c7e1754a56b36c748f2907b38bc2209ce0d3d88e371c35`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/46647635195.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | Odoo's image (Ubuntu 24.04) | 13 of 13 | reference | 51.03 s | reference |
| marqius-wkhtmltopdf 0.12.18 | Odoo's image (Ubuntu 24.04) | 13 of 13 | GO: nothing blocking and nothing to look at | 5.17 s (9.9× the reference) | yes |
| marqius-wkhtmltopdf 0.12.18 | Debian 13 | 13 of 13 | GO: nothing blocking and nothing to look at | 4.99 s (10.2× the reference) | yes |
