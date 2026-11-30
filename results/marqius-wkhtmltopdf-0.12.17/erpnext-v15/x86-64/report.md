### ERPNext v15 (ERPNext 15.127.0 with Frappe 15.128.0), x86-64

Image `frappe/erpnext@sha256:7107aa6c4fe89d7e4af12c12b24e78975847ce5f50cbbb0e57ae6050853ee9a2`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/46375908205.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | ERPNext's image (Debian 12) | 8 of 8 | reference | 10.22 s | reference |
| marqius-wkhtmltopdf 0.12.17 | ERPNext's image (Debian 12) | 8 of 8 | GO: nothing blocking and nothing to look at | 3.74 s (2.7× the reference) | yes |
