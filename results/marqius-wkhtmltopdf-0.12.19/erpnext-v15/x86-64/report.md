### ERPNext v15 (ERPNext 15.128.0 with Frappe 15.130.0), x86-64

Image `frappe/erpnext@sha256:35e917f585be3648ce495ce509fa69719ecf79a742dd94d05d6ff07f847dfb9b`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/47774198549.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | ERPNext's image (Debian 12) | 8 of 8 | reference | 12.02 s | reference |
| marqius-wkhtmltopdf 0.12.19 | ERPNext's image (Debian 12) | 8 of 8 | GO: nothing blocking and nothing to look at | 5.37 s (2.2× the reference) | yes |
