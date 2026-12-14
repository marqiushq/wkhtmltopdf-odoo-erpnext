### ERPNext v15 (ERPNext 15.129.0 with Frappe 15.130.1), arm64

Image `frappe/erpnext@sha256:c147c7d2a0aaa5c24eeab0a6ed09d5b44d8c4d4e4b4da700b008f77487944d5a`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/49244291335.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | ERPNext's image (Debian 12) | 8 of 8 | reference | 11.89 s | reference |
| marqius-wkhtmltopdf 0.12.19 | ERPNext's image (Debian 12) | 8 of 8 | GO: nothing blocking and nothing to look at | 5.12 s (2.3× the reference) | yes |
