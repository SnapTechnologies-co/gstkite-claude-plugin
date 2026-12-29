---
name: "make-invoice"
description: "Make a one-off GST tax invoice, bill of supply, export or SEZ invoice with GSTkite from details typed in full, with HSN or SAC code suggestions. Use when the user asks to raise or make an invoice for a buyer who isn't saved in Billing, for an export, SEZ, exempt or reverse-charge sale, or asks which HSN code or GST rate applies to a product or service."
---

# Make a GST invoice with GSTkite

If the plan includes GSTkite Billing and the customer is saved there, use `make_bill` instead: it fills in saved prices and rates, takes the stock and counts in what the customer owes.

1. Call `get_business_profile`; set one up first if there is none. If the account has more than one business, check with the user which one this is for and use `switch_business` (or pass `business`).
2. Collect: the buyer's name, GSTIN (or that they're unregistered, with their state), the items (description, HSN or SAC, quantity, unit, price before GST, GST rate), the date, and whether it's an export, SEZ supply or under reverse charge. If the buyer's GSTIN is given, `make_invoice` checks it.
3. If the user doesn't know an HSN or SAC code or the rate, call `suggest_hsn` with the item descriptions. Present the results as suggestions to check, never as a final classification, and say how many digits their invoices need.
4. Call `make_invoice`. Leave `number` out so the next number in the series is used, unless the user gives one. Set `pdf: true` when the user wants a file to send.
5. Show the totals, the tax split (CGST and SGST, or IGST) and every "Things to check" line, such as an e-invoice (IRN) being needed above ₹5 crore turnover.
6. GSTkite doesn't send the invoice. If an e-invoice or e-way bill is needed, offer `draft_einvoice` or `draft_eway_bill`; they make the JSON for the user to upload themselves.
