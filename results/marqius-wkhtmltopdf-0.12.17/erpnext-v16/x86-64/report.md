### ERPNext v16 (ERPNext 16.61.0 with Frappe 16.61.0), x86-64

Image `frappe/erpnext@sha256:87ae65736dc177f4074f524bd6efbf7422562455120a374b5ce623cf2bb07b91`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/46375908205.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | ERPNext's image (Debian 13) | 8 of 8 | reference | 10.65 s | reference |
| marqius-wkhtmltopdf 0.12.17 | ERPNext's image (Debian 13) | 8 of 8 | REVIEW: nothing blocking; 1 document to look at | 4.09 s (2.6× the reference) | yes |

**What compare found, document by document:**

- marqius-wkhtmltopdf 0.12.17 on ERPNext's image (Debian 13), delivery-note (review): "Amount Eligible" stands elsewhere: the same words, broken across lines differently
