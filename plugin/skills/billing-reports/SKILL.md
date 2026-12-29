---
name: "billing-reports"
description: "Get billing reports from GSTkite: the sales register, purchase register, item-wise sales, money owed by age, a customer's ledger or one day's summary. Use when the user asks how much they sold, today's sales or collection, their best-selling items, or a register or ledger to give their CA."
---

# Billing reports with GSTkite

1. Call `get_business_profile`; set one up first if there is none. If the account has more than one business, check with the user which one this is for and use `switch_business` (or pass `business`).
2. Pick the report and call `billing_report`:
   - `day_summary` for one day's bills and money received. Give the day in `from`; it's today when left out.
   - `sales_register` for every bill in a period, with tax, paid and due.
   - `item_sales` for quantity and value by item, with credit notes taken off.
   - `purchase_register` for purchase bills entered in GSTkite.
   - `money_owed` for customer balances by age.
   - `customer_ledger` with `customer` for one customer's account.
3. Give `from` and `to` for a period. Indian financial years run from April to March; ask which period if it isn't clear.
4. Answer the question first, in one or two figures, then show the table. The CSV holds every row when the table is cut short.
5. The sales register lists bills made with GSTkite, and the purchase register lists purchase bills entered there. Registers uploaded from other software aren't in these reports, so say so if the user has uploaded any.
6. These are records, not returns. For GSTR-1 or GSTR-3B figures, use the return drafts.

If a tool says the plan doesn't include this, tell the user what it says and don't look for a way around it.
