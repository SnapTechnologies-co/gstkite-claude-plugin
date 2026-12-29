---
name: "quotations"
description: "Make a quotation or estimate with GSTkite Billing and turn it into a GST bill when the customer accepts. Use when the user asks for a quote, quotation or estimate, asks which quotations are open or expired, or says a customer accepted one."
---

# Quotations with GSTkite Billing

A quotation has its own number series and no GST effect. It reaches a return only after it becomes a bill.

1. Call `get_business_profile`; set one up first if there is none. If the account has more than one business, check with the user which one this is for and use `switch_business` (or pass `business`).
2. Find the customer with `list_customers` and the items with `list_items`. A quotation can also take a buyer or a line typed in full. For a typed line, ask for the price and GST rate, since the rate is taken as 18% when left out.
3. Call `make_quote`. It's valid for 15 days unless the user gives another date in `validUntil`.
4. Show the number, the total including GST and the date it's valid until. If the user wants to send it, call `share_bill` with `kind: "quote"`. Say that anyone who has the link can see the quotation, and that the user sends it.
5. To see where quotations stand, call `list_quotes` with `status` set to `open`, `converted` or `expired`.
6. When the customer accepts, check that nothing changed and call `convert_quote` with the quotation's number. It makes a numbered bill, takes the stock, and marks the quotation converted. If prices or quantities changed, make a new quotation instead.
7. Show the new bill's number, total, due date and every "Things to check" line.

If a tool says the plan doesn't include this, tell the user what it says and don't look for a way around it.
