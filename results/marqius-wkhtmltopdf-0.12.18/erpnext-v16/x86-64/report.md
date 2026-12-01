### ERPNext v16 (ERPNext 16.61.0 with Frappe 16.61.0), x86-64

Image `frappe/erpnext@sha256:770bfbdc69fb6bde92732c914eaaa70658fa2241ece28092fc27bc10584d1b11`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/46647635195.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | ERPNext's image (Debian 13) | 8 of 8 | reference | 12.79 s | reference |
| marqius-wkhtmltopdf 0.12.18 | ERPNext's image (Debian 13) | 8 of 8 | REVIEW: nothing blocking; 1 document to look at | 6.03 s (2.1× the reference) | yes |

**What compare found, document by document:**

- marqius-wkhtmltopdf 0.12.18 on ERPNext's image (Debian 13), delivery-note (review): "Amount Eligible" stands elsewhere: the same words, broken across lines differently
