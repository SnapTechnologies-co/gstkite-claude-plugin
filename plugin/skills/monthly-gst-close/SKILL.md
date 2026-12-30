---
name: "monthly-gst-close"
description: "Prepare a month's (or quarter's) GST returns with GSTkite: sales and purchase registers, GSTR-2B, ITC matching, GSTR-1 and GSTR-3B drafts, and late fee if a date was missed. Use when the user asks to prepare, draft or check GSTR-1, GSTR-3B or their monthly GST."
---

# Monthly GST close with GSTkite

GSTkite prepares drafts only. It never files, uploads to the GST portal or pays tax. Say so once, plainly, and never imply a return was filed.

1. **Check the setup.** Call `get_business_profile`. If there is no profile, ask for the GSTIN, legal name, address, last year's turnover and filing frequency, then call `set_business_profile`. If the account has more than one business, check which one this close is for and use `switch_business`.
2. **Get the files.** Ask for the period, then for the sales register, the purchase register (exports from Tally, Zoho Books, Vyapar, Busy or Excel) and the GSTR-2B JSON from the GST portal. Send CSV and JSON files as `text`, and Excel files as `base64`. Call `import_sales`, `import_purchases` and `import_gstr2b`. Bills, invoices and notes made with GSTkite and purchase bills entered in GSTkite Billing are added by themselves, so ask for a register only if some sales or purchases are kept elsewhere.
3. **Show what was read.** For each import, tell the user the columns used and every "Things to check" line. Don't fix their data silently; ask.
4. **Match ITC.** Call `match_itc`. Lead with the ITC at risk and the suppliers behind it. Offer reminder drafts with `draft_supplier_reminders`, but send nothing to suppliers yourself.
5. **Draft GSTR-1.** Call `draft_gstr1` with the period. Show the table totals and the things to check. The JSON is for review in the GST offline tool; tell the user it isn't verified against GSTN's current schema.
6. **Draft GSTR-3B.** Ask whether there are reversals, ITC reclaimed, interest, late fee or cash already in the ledger, then call `draft_gstr3b`. Show 3.1, 4C and the cash to pay, and explain any difference from the portal's auto-drafted figures.
7. **Late returns.** If a due date has passed, call `late_fee_interest` for the return, with any tax paid late in cash, and add the result to what is due.
8. **Close.** Call `due_dates` and give the dates. End with what the user or their CA has to do: review, correct, file on the portal and pay.
