---
name: "make-bill"
description: "Make a GST bill in GSTkite Billing for a saved customer from saved items, save customers and items, and make a private link to share a bill. Use when the user says to bill a customer, asks for a bill at the usual or same rate, wants to add a customer, supplier or item, or wants a link to a bill."
---

# Make a bill with GSTkite Billing

A bill is a numbered GST tax invoice, so it goes into the GSTR-1 draft by itself. Each call to `make_bill` makes and numbers a new one. Never call it twice for the same sale.

1. Call `get_business_profile`; set one up first if there is none. If the account has more than one business, check with the user which one this is for and use `switch_business` (or pass `business`).
2. Find the customer with `list_customers`. If they aren't saved, ask for the name, GSTIN (or that they're unregistered, with their state), address and credit days, then call `add_customer`. For a one-time buyer, `make_bill` also takes the details in `buyer`, but then the bill isn't counted in any customer's balance.
3. Find the items with `list_items`. For one that isn't saved, ask for the HSN or SAC, unit, price, whether the price includes GST, and the GST rate, then call `add_item`. Always give the GST rate: it's taken as 18% when left out. If the user doesn't know the code or rate, call `suggest_hsn` and present the result as a suggestion to check.
4. Before making the bill, show the customer, each item with quantity and price, any discount, the date and how it's being paid, and get the user's go-ahead. Skip this only when the user's own message already gave all of it.
5. Call `make_bill`. Saved items fill in the price, HSN and GST rate; give `unitPrice` only for a different price. Set `paidBy` only if the customer paid in full on the spot. Leave `godown` and `batch` out unless the user names them; GSTkite then uses the default godown and the batches that expire first.
6. Show the bill number, taxable value, tax split, total and due date, then every "Things to check" line, such as stock going below zero.
7. If the user wants to send it, call `share_bill`. Say how long the link works, and that anyone who has it can see the bill, so it should go only to the customer. GSTkite sends nothing; the user sends the link.
8. For an export, SEZ, exempt or reverse-charge sale, use `make_invoice`. To correct a bill the customer already has, use `make_credit_debit_note`.

The POS screen, payment links, printing and staff logins are on the gstkite.com dashboard. If a tool says the plan doesn't include something or a monthly limit is used up, tell the user what it says and don't look for a way around it.
