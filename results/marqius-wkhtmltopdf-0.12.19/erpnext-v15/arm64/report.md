### ERPNext v15 (ERPNext 15.127.0 with Frappe 15.128.0), arm64

Image `frappe/erpnext@sha256:58480d46db1c629c26d73acb96d44add88a571a877ebb9ec308466784356cac5`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/46806994230.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | ERPNext's image (Debian 12) | 8 of 8 | reference | 11.61 s | reference |
| marqius-wkhtmltopdf 0.12.19 | ERPNext's image (Debian 12) | 8 of 8 | GO: nothing blocking and nothing to look at | 4.92 s (2.4× the reference) | yes |
