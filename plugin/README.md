# GSTkite

GSTkite by [Snap Technologies](https://snaptechnologies.co) helps Indian businesses with their monthly and yearly GST work, using the files they already have: sales and purchase registers exported from their accounting software, and the GSTR-2B downloaded from the GST portal.

## What it does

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

The plugin adds eight skills (monthly GST close, ITC reconciliation, make an invoice, check GSTINs, credit and debit notes, e-invoice and e-way bill, annual return, and GST TDS and TCS) and connects to the GSTkite service at gstkite.com, where the work is done.

## What it never does

GSTkite never files a return, uploads anything to the GST portal, pays tax or sends anything to suppliers or buyers. Every draft is for review: the business or its CA checks it and files it on the GST portal themselves.

## What it can change or delete

GSTkite keeps your work in your GSTkite account, and some of its tools change or delete what is stored there. They do this only when you ask for it:

- Saves and updates your business profile, adds another business to your account, and switches which of your businesses it works on.
- Saves the invoices, credit notes and debit notes it makes, and stores the sales register, purchase register and GSTR-2B you upload. A new upload replaces your earlier upload of the same kind.
- Deletes uploaded sales registers, purchase registers or GSTR-2B data when you ask.
- Deletes one invoice, credit note or debit note for good, only after you type its number again to confirm.
- Removes a business from your account and deletes its profile, uploads and invoices for good, only after you type its GSTIN again to confirm.

Deleted data can't be brought back. GSTkite doesn't send emails or messages, publish anything, take payments or change who can use your account.

## Account and privacy

A GSTkite account is needed. Sign up at [gstkite.com](https://gstkite.com) and sign in when GSTkite first connects. The files and details you share with GSTkite are handled under the [GSTkite privacy policy](https://gstkite.com/privacy) and the [terms of use](https://gstkite.com/terms).

GSTkite is a preparation tool, not tax advice.

## License

MIT, see the license file in this folder. GSTkite is a trademark of Snap Technologies; the name and logo are not covered by the code license.
