---
name: "itc-reconciliation"
description: "Reconcile input tax credit in the purchase register with GSTR-2B using GSTkite, and draft reminders to suppliers. Use when the user asks about ITC mismatch, missing invoices in GSTR-2B, supplier follow-ups or how much credit they can claim."
---

# ITC reconciliation with GSTkite

1. Call `get_business_profile`; set one up first if there is none. If the account has more than one business, check with the user which one this is for and use `switch_business` (or pass `business`).
2. Ask for the purchase register and the GSTR-2B for the period, and import them with `import_purchases` and `import_gstr2b`. Purchase bills entered in GSTkite Billing are included by themselves, so if every purchase is entered there, only the GSTR-2B is needed. Report anything listed under "Things to check".
3. Call `match_itc`. Summarise in this order:
   - ITC at risk, in rupees, and the documents behind it.
   - Missing in GSTR-2B: the supplier may not have filed. Credit can't be claimed until it shows.
   - Amount differences: only the GSTR-2B amount can be claimed.
   - In GSTR-2B but not in the books: record it, or reject it in IMS if it isn't theirs.
   - Marked "ITC not available" in GSTR-2B.
4. Offer supplier reminders. Call `draft_supplier_reminders` (tone `first`, `follow_up` or `final`; contact details if the user gives them). Show the drafts whole. Never send them; the user sends them from their own mail or WhatsApp.
5. Don't call a credit claimable or blocked as final advice. Suggest the user confirm edge cases (blocked credits, time limits, Rule 37 reversals) with their CA.
