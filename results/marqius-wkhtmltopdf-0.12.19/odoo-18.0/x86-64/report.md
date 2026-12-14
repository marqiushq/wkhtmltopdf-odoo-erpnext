### Odoo 18.0 (18.0.20261203), x86-64

Image `odoo@sha256:580af0e1c1d7bd791bb085400faaf1d56be091ea91a8d0706fb73b5fa876c174`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/49244291335.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | Odoo's image (Ubuntu 24.04) | 13 of 13 | reference | 50.28 s | reference |
| marqius-wkhtmltopdf 0.12.19 | Odoo's image (Ubuntu 24.04) | 13 of 13 | GO: nothing blocking and nothing to look at | 4.38 s (11.5× the reference) | yes |
| marqius-wkhtmltopdf 0.12.19 | Debian 13 | 13 of 13 | GO: nothing blocking and nothing to look at | 4.18 s (12.0× the reference) | yes |
