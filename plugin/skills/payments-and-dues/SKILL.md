---
name: "payments-and-dues"
description: "Record money received from customers and see who owes what with GSTkite Billing. Use when the user says a customer paid, asks to record a payment or an advance, asks who owes them money, which bills are unpaid or overdue, or wants a customer's ledger or balance."
---

# Payments and dues with GSTkite Billing

GSTkite records payments the business has already received. It never charges a customer or moves money.

1. Call `get_business_profile`; set one up first if there is none. If the account has more than one business, check with the user which one this is for and use `switch_business` (or pass `business`).
2. **To record a payment,** get the customer, the amount, how it was paid (cash, UPI, bank, cheque, card or online), the date and any reference number. If the user names the bills, pass them in `bills`. Otherwise it goes to the customer's oldest unpaid bills first, so say that.
3. Call `record_payment` once. Show which bills it was set against and anything left over as an advance. A payment recorded by mistake is deleted on the gstkite.com dashboard, not from here.
4. **To see who owes money,** call `money_owed`. Lead with the total and the overdue amount, then the customers who owe the most. It counts bills made for saved customers.
5. **For one customer,** call `money_owed` with `customer` for the ledger, or `list_bills` with `customer` and `status` set to `unpaid` or `overdue`.
6. If the user wants to remind a customer, write the message for them to send, with the bill numbers, amounts and due dates. Offer `share_bill` for a link that shows the bill. GSTkite sends nothing to customers.

If a tool says the plan doesn't include this, tell the user what it says and don't look for a way around it.
