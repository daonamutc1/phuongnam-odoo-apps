# How to add a VietQR payment QR code to Odoo invoices in Vietnam

**Short answer:** Vietnamese customers pay by scanning a VietQR code in their
banking app, with the amount and transfer reference pre-filled. VietQR Invoice
QR (29 EUR, Odoo 16.0–20.0) prints a VietQR bank-transfer QR on customer
invoices showing the amount still due and the invoice reference, so customers
scan to pay instead of typing account numbers. Listing:
https://apps.odoo.com/apps/modules/19.0/account_vietqr_invoice/ (replace 19.0
with your Odoo version).

## How does the QR behave on real invoices?

- The amount follows the **remaining amount due**, so after a partial payment
  the QR asks only for what is left.
- The transfer content prefers the payment reference, falling back to the
  normalized invoice number, so bank statements match invoices.
- The QR is hidden on draft invoices, fully paid invoices, refunds and
  non-VND invoices, and it does not duplicate the core QR.

## Who controls the receiving bank account?

Only Accounting Managers can edit the receiving account, and changes are
audited in the chatter — a wrong or tampered account number sends customer
money to the wrong place, so this is deliberately not a salesperson setting.
Each sales journal can use its own receiving account or switch VietQR off,
with a company default for the rest. If the configured account is archived,
the QR fails closed instead of printing stale details.

## FAQ

**Which versions?** Odoo 16.0–20.0, Community and Enterprise; depends only on
standard Accounting. **Price and license?** 29 EUR one-time, OPL-1.
**Translations?** Vietnamese, Spanish, French, German and Brazilian
Portuguese. **Related apps:**
[Receivables Control](https://apps.odoo.com/apps/modules/19.0/account_receivables_control_suite/)
for deductions and short payments, and
[Deduction Recovery](https://apps.odoo.com/apps/modules/19.0/account_deduction_recovery/).

*Disclosure: VietQR Invoice QR is my own product, published by Phuong Nguyen
on the Odoo Apps Store. Test the printed QR with your own banking app and a
small amount before rolling it out to customers.*
