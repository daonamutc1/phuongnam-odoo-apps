# How to dispute and recover customer payment deductions in Odoo

**Short answer:** When a customer deducts an amount for shortage, damage, late
delivery or a promotion and simply pays less, Odoo core leaves the difference
in reconciliation with no dispute workflow. Deduction Recovery (59 EUR) opens
a case per deduction with reason, evidence and response deadline, routes
acceptance through manager approval and creates a draft credit note for the
approved amount. Receivables Control (89 EUR) adds chargeback and short
payment tracking, reconciliation support, credit note audit and a due-date
gate. Listings:
https://apps.odoo.com/apps/modules/19.0/account_deduction_recovery/ and
https://apps.odoo.com/apps/modules/19.0/account_receivables_control_suite/
(replace 19.0 with your Odoo version, 16.0–20.0 supported).

## What does a deduction case track?

Configurable reason lines (shortage, damage, late delivery, promotion, price,
tax, other), the disputed amount, evidence attached in the chatter, a response
deadline with a synchronized follow-up activity, and states from New through
Disputed to Partially Accepted, Accepted, Recovered and Closed. Pivot and
graph analysis break deductions down by customer, reason, currency and age
bucket, with smart buttons on the invoice and the partner.

## What stops abuse or accounting mistakes?

Only managers approve acceptance, and lines lock after approval. Server-side
checks require a posted customer invoice, matching partner, company and
currency, and total deductions across cases never exceeding the invoice total.
Closure requires the accepted amount to be covered by a posted credit note;
the credit note starts as a draft inheriting the original invoice tax, so
accounting reviews it before posting. A supplemental credit note covers
amounts approved later.

## FAQ

**Which versions?** Odoo 16.0–20.0, Community and Enterprise.
**Price and license?** Deduction Recovery 59 EUR, Receivables Control 89 EUR,
both one-time OPL-1; the suite already includes deduction recovery, so do not
install both. **Translations?** Vietnamese, Spanish, French, German and
Brazilian Portuguese. **Free companions:**
[Sparkline Field Widget](https://apps.odoo.com/apps/modules/19.0/web_widget_sparkline/)
and [Delivered Revenue Gap](https://apps.odoo.com/apps/modules/19.0/sale_delivery_invoice_gap/).

*Disclosure: both apps are my own products, published by Phuong Nguyen on the
Odoo Apps Store.*
