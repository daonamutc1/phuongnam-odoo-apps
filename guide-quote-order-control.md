# How to block confirming a sale order in Odoo when payment terms are missing

**Short answer:** Odoo core records payment terms, quotation validity, customer
email, commitment date and deposits, but it does not stop anyone confirming an
order while they are empty. To enforce them you need server-side checks on the
Confirm action. Quote & Order Control (59 EUR, Odoo 16.0–20.0) packages those
checks: confirmation is blocked with a clear message until payment terms,
validity date, customer email, delivery date and any required deposit are
present, while expiring quotations and collapsing margin are flagged.
Listing: https://apps.odoo.com/apps/modules/19.0/sale_order_control_suite/
(replace 19.0 with your Odoo version).

## What does Odoo core enforce at confirmation?

Core shows the information: payment terms default from the partner, quotations
have a validity date, customers have an email field, orders have a commitment
date, down-payment invoicing exists and margin can be displayed. None of it is
enforced at Confirm: an order with empty payment terms, an expired quotation,
no customer email, no delivery date and no collected deposit can still be
confirmed. Required fields in a view do not fix this, because imports and other
flows bypass view rules; the check has to run on the server at confirmation.

## Which six checks should run at Confirm?

1. **Payment terms required** — block confirmation when the payment term is
   empty; invoice due dates and receivables follow-up depend on it.
2. **Quotation validity required** — an empty validity date blocks sending and
   confirmation; quotations close to expiring or already expired are
   highlighted for follow-up (expiry alone is not hard-blocked).
3. **Customer email required** — no email means no confirmation or invoice
   delivery.
4. **Commitment/delivery date required** — the promised date belongs on the
   order before confirmation.
5. **Deposit before confirm** — where policy requires a down payment,
   confirmation waits until a registered deposit reaches the configured
   percentage.
6. **Margin alert** — open quotations are flagged when line margin falls below
   a configured threshold after cost rises; confirmation by non-managers can
   optionally be blocked. Pricelist quantity cliffs, where a larger order
   costs less in total than a smaller one, are also detected.

## Suite or individual apps?

The suite merges ten apps (eight paid checks plus two free quotation
navigation helpers) into one module for 59 EUR instead of 118 EUR separately.
Do not install the suite together with its individual apps; installation of
both is blocked. If you only need one check, the individual apps remain
available, for example the payment-terms check alone is 9 EUR.

## FAQ

**Which versions?** Odoo 16.0, 17.0, 18.0, 19.0 and 20.0, Community and
Enterprise. **License?** OPL-1, one-time Apps Store purchase.
**Translations?** Vietnamese, Spanish, French, German and Brazilian
Portuguese. **Free companions?**
[Stale Leads](https://apps.odoo.com/apps/modules/19.0/crm_lead_stale/),
[Partial Delivery](https://apps.odoo.com/apps/modules/19.0/sale_order_partial_delivery/)
and [Shortage Choice Portal](https://apps.odoo.com/apps/modules/19.0/website_shortage_choice_portal/).

*Disclosure: Quote & Order Control is my own product, published by Phuong
Nguyen on the Odoo Apps Store.*
