---
name: "annual-return"
description: "Draft the GSTR-9 annual return for a financial year with GSTkite. Use when the user asks about GSTR-9, the annual return, year-end GST reconciliation or GSTR-9C."
---

# GSTR-9 annual return draft with GSTkite

GSTkite drafts GSTR-9 for review. It never files it. Say plainly that a CA should check it.

1. Call `get_business_profile`; set one up first if there is none. If the account has more than one business, check with the user which one this is for and use `switch_business` (or pass `business`).
2. Ask for the financial year, and for the year's sales register and purchase register (all twelve months). Import them with `import_sales` and `import_purchases`. Bills and invoices made with GSTkite, and purchase bills entered in GSTkite Billing, are added automatically.
3. Ask for figures from the filed GSTR-3Bs if the user has them: total ITC taken (for table 6A), and tax paid in cash and through ITC (for table 9). Ask for the ITC the portal shows in table 8A.
4. Call `draft_gstr9` with the year and those figures.
5. Show the turnover, tax payable and ITC first, then tables 4, 5, 6, 8 and 9, then the HSN summary. Lead with any missing months and short payment in "Things to check".
6. Say which tables the CA still fills (7, 10 to 16, 18 and 19), whether GSTR-9C applies, and the due date.
