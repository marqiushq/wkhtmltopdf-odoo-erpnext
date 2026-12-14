### Odoo 20.0 (20.0.20261203), x86-64

Image `odoo@sha256:d6055b1c76fab523e9e441c8ce89d8392c634a18f28f604ad4b4d89c9dcff11b`. Run: https://github.com/marqiushq/wkhtmltopdf-odoo-erpnext/actions/runs/49244291335.

| Program | System | Printed | compare against wkhtmltopdf 0.12.6 | Through the Print route | Keeps up |
|---|---|---|---|---|---|
| wkhtmltopdf 0.12.6.1-3 | Odoo's image (Ubuntu 24.04) | 13 of 13 | reference | 51.73 s | reference |
| marqius-wkhtmltopdf 0.12.19 | Odoo's image (Ubuntu 24.04) | 13 of 13 | REVIEW: nothing blocking; 3 documents to look at | 6.02 s (8.6× the reference) | yes |
| marqius-wkhtmltopdf 0.12.19 | Debian 13 | 13 of 13 | REVIEW: nothing blocking; 3 documents to look at | 6.14 s (8.4× the reference) | yes |

**What compare found, document by document:**

- marqius-wkhtmltopdf 0.12.19 on Odoo's image (Ubuntu 24.04), delivery-slip (review): "�" stands against "phone_f": one side draws letters with no meaning given, so they cannot be compared; 1 of the 394 letters of the old document are drawn with no word of what they are (the file gives its font no map to letters): they cannot be compared
- marqius-wkhtmltopdf 0.12.19 on Odoo's image (Ubuntu 24.04), delivery-slips-3-at-once (review): "�" stands against "phone_f": one side draws letters with no meaning given, so they cannot be compared; 3 of the 1245 letters of the old document are drawn with no word of what they are (the file gives its font no map to letters): they cannot be compared
- marqius-wkhtmltopdf 0.12.19 on Odoo's image (Ubuntu 24.04), picking-operations (review): "�" stands against "phone_f": one side draws letters with no meaning given, so they cannot be compared; 1 of the 375 letters of the old document are drawn with no word of what they are (the file gives its font no map to letters): they cannot be compared
- marqius-wkhtmltopdf 0.12.19 on Debian 13, delivery-slip (review): "�" stands against "phone_f": one side draws letters with no meaning given, so they cannot be compared; 1 of the 394 letters of the old document are drawn with no word of what they are (the file gives its font no map to letters): they cannot be compared
- marqius-wkhtmltopdf 0.12.19 on Debian 13, delivery-slips-3-at-once (review): "�" stands against "phone_f": one side draws letters with no meaning given, so they cannot be compared; 3 of the 1245 letters of the old document are drawn with no word of what they are (the file gives its font no map to letters): they cannot be compared
- marqius-wkhtmltopdf 0.12.19 on Debian 13, picking-operations (review): "�" stands against "phone_f": one side draws letters with no meaning given, so they cannot be compared; 1 of the 375 letters of the old document are drawn with no word of what they are (the file gives its font no map to letters): they cannot be compared
