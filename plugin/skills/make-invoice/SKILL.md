---
name: "make-invoice"
description: "Make a GST tax invoice, bill of supply or export invoice with GSTkite. Use when the user asks to raise, create or make an invoice or bill for a customer."
---

# Make a GST invoice with GSTkite

1. Call `get_business_profile`; set one up first if there is none.
2. Collect: the buyer's name, GSTIN (or that they're unregistered, with their state), the items (description, HSN or SAC, quantity, unit, price before GST, GST rate), the date, and whether it's an export, SEZ supply or under reverse charge. If the buyer's GSTIN is given, `make_invoice` checks it.
3. Call `make_invoice`. Leave `number` out so the next number in the series is used, unless the user gives one. Set `pdf: true` when the user wants a file to send.
4. Show the totals, the tax split (CGST and SGST, or IGST) and every "Things to check" line, such as an e-invoice (IRN) being needed above ₹5 crore turnover.
5. GSTkite doesn't send the invoice or generate an IRN or e-way bill. The user sends it themselves.
