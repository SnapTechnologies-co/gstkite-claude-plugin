# GSTkite

GSTkite by [Snap Technologies](https://snaptechnologies.co) helps Indian businesses with their day-to-day billing and their monthly and yearly GST work. Bills made in GSTkite Billing go into the return drafts by themselves. Businesses that bill elsewhere can use the files they already have: sales and purchase registers exported from their accounting software, and the GSTR-2B downloaded from the GST portal.

## What it does

Billing:

- Saves customers, suppliers and items, so a bill needs only a name and quantities.
- Makes GST bills with the price, HSN code, GST rate and due date filled in, and quotations that turn into bills when the customer accepts.
- Records money received, sets it against the right bills, and shows who owes what and what is overdue.
- Enters supplier bills, which add stock and count in ITC matching and the GSTR-3B draft.
- Shows stock by godown and batch, with low stock and expiry dates, and lets the business correct a count or move goods.
- Gives sales, purchase, item-wise and day reports, and each customer's ledger.
- Makes a private link to a bill or quotation for the business to send to its customer.

GST:

- Makes GST tax invoices, bills of supply and export invoices, with CGST and SGST or IGST worked out from the place of supply.
- Makes credit notes and debit notes against those invoices, with the original invoice's details and the time limit for credit notes checked.
- Drafts the e-invoice (IRN) JSON and the e-way bill JSON for an invoice, and checks them the way the portals would.
- Suggests HSN and SAC codes and GST rates for products and services, as suggestions to check.
- Matches input tax credit in the books against GSTR-2B, totals the credit at risk, and drafts email and WhatsApp reminders for each supplier who hasn't filed.
- Drafts GSTR-1 and GSTR-3B for a month or a quarter, and the GSTR-9 annual return for a year, ready for review.
- Works out GST TDS for deductors and checks the GST TCS that marketplaces collect from sellers.
- Works out the late fee and interest when a due date was missed.
- Checks customer and supplier GSTINs for typos, and can look up the registered name, status and registration date.
- Lists the GST due dates for the business.

The plugin adds fourteen skills (make a bill, quotations, payments and dues, purchase bills, stock, billing reports, monthly GST close, ITC reconciliation, make an invoice, check GSTINs, credit and debit notes, e-invoice and e-way bill, annual return, and GST TDS and TCS) and connects to the GSTkite service at gstkite.com, where the work is done. The GSTkite plan decides which of these can be used, and how many bills and new customers a month it covers. The POS screen, payment links and staff logins are on the gstkite.com dashboard.

## What it never does

GSTkite never files a return, uploads anything to the GST portal, pays tax or sends anything to suppliers or buyers. Every draft is for review: the business or its CA checks it and files it on the GST portal themselves.

## What it can change or delete

GSTkite keeps your work in your GSTkite account, and some of its tools change or delete what is stored there. They do this only when you ask for it:

- Saves and updates your business profile, adds another business to your account, and switches which of your businesses it works on.
- Saves and updates customers, suppliers and items.
- Saves the bills and quotations it makes, the payments it is told about and the purchase bills it is given. Making a bill takes the goods out of stock, and entering a purchase bill adds them.
- Adds, takes off or moves stock when you correct a count.
- Makes a private link to one bill or quotation. Anyone who has the link can see that document until the link expires, after 30 days unless you choose another period of up to 180 days. GSTkite gives the link to you and sends it to nobody.
- Saves the invoices, credit notes and debit notes it makes, and stores the sales register, purchase register and GSTR-2B you upload. A new upload replaces your earlier upload of the same kind.
- Deletes uploaded sales registers, purchase registers or GSTR-2B data when you ask.
- Deletes one bill, invoice, credit note or debit note for good, only after you type its number again to confirm. Stock that a bill took goes back.
- Removes a business from your account and deletes its profile, uploads, invoices and all its billing data for good, only after you type its GSTIN again to confirm.

Deleted data can't be brought back. Payments and purchase bills entered by mistake are deleted on the gstkite.com dashboard, not through the plugin. Through the plugin, GSTkite doesn't send emails or messages, charge anyone, move money or change who can use your account. Recording a payment only notes money the business has already received.

## Account and privacy

A GSTkite account is needed. Sign up at [gstkite.com](https://gstkite.com) and sign in when GSTkite first connects. The files and details you share with GSTkite are handled under the [GSTkite privacy policy](https://gstkite.com/privacy) and the [terms of use](https://gstkite.com/terms).

GSTkite is a preparation tool, not tax advice.

## License

MIT, see the license file in this folder. GSTkite is a trademark of Snap Technologies; the name and logo are not covered by the code license.
