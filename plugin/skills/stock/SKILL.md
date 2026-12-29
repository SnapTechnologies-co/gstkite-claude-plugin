---
name: "stock"
description: "Check and adjust stock with GSTkite Billing, by godown and batch with expiry dates. Use when the user asks what's in stock, what's running low, which batches are expired or expiring soon, or wants to add opening stock, correct a count, write off damage or move goods between godowns."
---

# Stock with GSTkite Billing

Bills take stock out and purchase bills bring it in, so adjust by hand only for opening stock, a stock count, damage or a move between godowns.

1. Call `get_business_profile`; set one up first if there is none. If the account has more than one business, check with the user which one this is for and use `switch_business` (or pass `business`).
2. **To see stock,** call `stock_report` without `item` or `godown`, and pick out what the user asked about. Lead with expired batches, then those expiring within 30 days, then low items.
3. If an item is missing from the report, it doesn't keep stock yet. Turn it on with `add_item`, giving the item's `id` from `list_items`, its name and `trackStock: true`, plus `trackBatches: true` for goods that expire.
4. **To correct a count,** work out the difference between what the user counted and what GSTkite shows. Show it and get their go-ahead, because `adjust_stock` adds or takes off that quantity; it doesn't set the total.
5. Call `adjust_stock` with a positive `qty` to add or a negative one to take off, and a short `reason`. Items kept by batch need the batch number.
6. **To move goods,** give `godown` for where they are now and `toGodown` for where they're going.
7. Call `stock_report` again and show the new quantity.

If a tool says the plan doesn't include this, tell the user what it says and don't look for a way around it.
