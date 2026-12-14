---
name: "einvoice-eway-bill"
description: "Draft the e-invoice (IRN) JSON and the e-way bill JSON for an invoice made with GSTkite. Use when the user asks for an e-invoice, IRN, QR code, e-way bill, EWB or transport details for an invoice."
---

# E-invoice and e-way bill drafts with GSTkite

GSTkite makes the JSON only. It never sends anything to the Invoice Registration Portal or the e-way bill system, so there is no IRN, QR code or e-way bill number until the user uploads it.

1. Call `list_invoices` to find the invoice, or make it first with `make_invoice`.
2. For an e-invoice, call `draft_einvoice` with the invoice number. Add PIN codes or a shipping address if they aren't in the saved addresses, and transport details if the e-way bill should go with it.
3. For an e-way bill alone, call `draft_eway_bill` with the invoice number and the transport details: mode, approximate distance, vehicle number or transporter ID.
4. Show "Fix first" lines before anything else, then the validity, whether Part B is needed, and every "Things to check" line.
5. Tell the user to upload the JSON on the portal themselves and to check it against the portal's current format.
