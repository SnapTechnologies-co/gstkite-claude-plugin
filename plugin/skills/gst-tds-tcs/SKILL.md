---
name: "gst-tds-tcs"
description: "Work out GST TDS under section 51 and check marketplace GST TCS under section 52 with GSTkite. Use when the user asks about GST TDS, GSTR-7, deduction on government contracts, TCS deducted by a marketplace, GSTR-8 or TCS credit."
---

# GST TDS and TCS with GSTkite

This is GST TDS and TCS only. Income-tax TDS and TCS are separate; say so if the user seems to mean those.

1. Call `get_business_profile`; set one up first if there is none. If the account has more than one business, check with the user which one this is for and use `switch_business` (or pass `business`).
2. For a deductor (a government department, local authority or other notified body), collect each payment: supplier, GSTIN or state, total contract value before GST, amount paid before GST, and date. Call `work_out_tds_tcs` with `tdsPayments`.
3. For a seller on a marketplace, collect for each marketplace and month: supplies and returns before GST, how much went to other states, and the TCS the marketplace shows. Call `work_out_tds_tcs` with `marketplaceSales`.
4. Show the totals, any differences and every "Things to check" line, including the GSTR-7 date for deductors and accepting the TCS credit on the portal for sellers.
5. GSTkite files and pays nothing.
