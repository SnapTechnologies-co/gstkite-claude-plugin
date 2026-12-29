---
name: "purchase-bills"
description: "Enter a supplier's bill in GSTkite Billing so it adds stock and counts for ITC. Use when the user shares or describes a purchase bill or supplier invoice to enter, or asks which purchase bills are entered."
---

# Purchase bills with GSTkite Billing

1. Call `get_business_profile`; set one up first if there is none. If the account has more than one business, check with the user which one this is for and use `switch_business` (or pass `business`).
2. Collect the supplier's name and GSTIN, their bill number and date, and each line: item, HSN, quantity, unit, price before GST, discount and GST rate. If the user shares a photo or PDF, read these from it and show what was read before saving. Ask about anything unclear; don't guess a number.
3. Give each line's GST rate as printed on the bill. For a line that isn't a saved item, it's taken as 18% when left out.
4. Match lines to saved items with `list_items`, so stock goes up. Offer `add_item` for a new one. If the item keeps batches, give the batch number and expiry date.
5. Ask whether the credit is blocked or won't be claimed (`itcEligible: false`), and whether the bill is under reverse charge (`reverseCharge: true`), only when the bill suggests it. Whether credit is allowed is for the user's CA to confirm.
6. Call `add_purchase_bill`. The same supplier GSTIN and number can't be entered twice.
7. Compare the taxable value, tax and total with the supplier's bill, and tell the user about any difference.
8. Say that the bill now counts in ITC matching and the GSTR-3B draft, and replaces an uploaded register row with the same supplier GSTIN and number. The credit can be claimed only once it shows in GSTR-2B.
9. To see what's entered, call `list_purchase_bills` with the dates. A bill entered by mistake is deleted on the gstkite.com dashboard, not from here, and then entered again.

If a tool says the plan doesn't include this, tell the user what it says and don't look for a way around it.
