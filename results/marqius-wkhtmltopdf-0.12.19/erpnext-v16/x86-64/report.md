### ERPNext v16 (ERPNext 16.61.0 with Frappe 16.62.0), x86-64

Image `frappe/erpnext@sha256:5d7c63b8706465087245f4497f56095672983d0f5d0d0b33737c07d3005d4969`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/46806994230.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | ERPNext's image (Debian 13) | 8 of 8 | reference | 10.42 s | reference |
| marqius-wkhtmltopdf 0.12.19 | ERPNext's image (Debian 13) | 8 of 8 | REVIEW: nothing blocking; 1 document to look at | 3.95 s (2.6× the reference) | yes |

**What compare found, document by document:**

- marqius-wkhtmltopdf 0.12.19 on ERPNext's image (Debian 13), delivery-note (review): "Amount Eligible" stands elsewhere: the same words, broken across lines differently
