---
name: "credit-debit-notes"
description: "Make a GST credit note or debit note against an invoice made with GSTkite. Use when the user mentions goods returned, a discount after the sale, an overcharge or undercharge, a price revision, or asks for a credit note or debit note."
---

# Credit and debit notes with GSTkite

1. Call `list_invoices` to find the original invoice. Notes go only against invoices and bills made with GSTkite.
2. Ask what happened: goods returned (credit), discount after the sale (credit), value or tax charged too high (credit), or charged too low or price raised (debit). Ask which lines and quantities, or the amount before GST.
3. Call `make_credit_debit_note` with the original number, the kind, the reason and the lines, or `wholeInvoice: true` to cancel the whole sale by credit note.
4. Show the note's totals, the GSTR-1 table it goes in, and every "Things to check" line, such as the section 34 time limit and the buyer reversing credit.
5. GSTkite saves the note so it appears in the GSTR-1 draft and changes what is due on the bill. For goods returned, use the reason `sales_return`, which also puts stock back when the bill was made from saved items that keep stock. It doesn't send the note to the buyer. Above ₹5 crore turnover, offer `draft_einvoice` for the note too.
