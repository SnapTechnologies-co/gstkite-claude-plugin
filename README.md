![GSTkite](assets/gstkite-logo-horizontal.png)

# GSTkite

GSTkite by [Snap Technologies](https://snaptechnologies.co) is an MCP connector and AI assistant plugin for GST work in India. It works from files the business uploads (sales and purchase registers, GSTR-2B) and prepares GST work for review.

**GSTkite never files a return, uploads to the GST portal, pays tax or sends anything to anyone.** Every draft says so. The business or its CA reviews and files on the GST portal.

Website: https://gstkite.com · Privacy: https://gstkite.com/privacy · Terms: https://gstkite.com/terms

## What it does

| Tool | What it does |
|---|---|
| `set_business_profile`, `get_business_profile` | GSTIN, legal name, address, last year's turnover (AATO), monthly or quarterly (QRMP) filing, invoice prefix |
| `check_gstin` | Offline check of up to 200 GSTINs: length, format, state code, PAN part, check digit. With `live`, also looks up name, status and registration date (counts toward your plan's monthly live checks) |
| `make_invoice`, `list_invoices` | Rule 46 tax invoice, bill of supply or export/SEZ invoice; CGST+SGST/UTGST or IGST from place of supply; numbering per financial year; HTML and PDF |
| `import_purchases`, `import_sales` | Registers from Tally, Zoho Books, Vyapar, Busy or Excel (CSV or xlsx); finds the header row and columns by name and reports what it used |
| `import_gstr2b` | GSTR-2B JSON from the portal (B2B, B2BA, CDNR, CDNRA, ECO, ISD, IMPG, IMPGSEZ); Excel for B2B and CDNR only |
| `match_itc` | Books vs GSTR-2B: matched, amount or date differences, probable matches, ITC not available, missing in 2B, missing in books; ITC at risk; supplier reminder drafts |
| `draft_gstr1` | B2B, B2CL, B2CS, exports, CDNR, CDNUR, nil/exempt, HSN (Table 12), documents issued (Table 13), portal-style JSON |
| `draft_gstr3b` | Tables 3.1, 3.2, 4, 5, 5.1 and 6.1 with credit set-off in the Rule 88A order |
| `due_dates` | GSTR-1, IFF, GSTR-3B, PMT-06, GSTR-9 |
| `make_credit_debit_note` | Credit or debit note against a GSTkite invoice (Rule 53): original number and date, reason, same place of supply and rates; stops credit beyond what is left and credit notes past the section 34 time limit; flows into GSTR-1 |
| `draft_einvoice` | E-invoice (IRN) request JSON in the NIC schema 1.1 for an invoice or note, checked for document number, PIN codes, HSN digits, totals and the 30-day reporting limit; optional e-way bill details |
| `draft_eway_bill` | E-way bill JSON (Part A and B) with the ₹50,000 rule, validity by distance and the Part B exemption up to 50 km within the state |
| `suggest_hsn` | HSN or SAC code and GST rate (from 22 Sep 2025) for a description, or a code lookup, from a short list of common items; always a suggestion to check |
| `draft_supplier_reminders` | Email and WhatsApp reminder drafts per supplier from the ITC match, biggest ITC at risk first, with the section 16(4) claim date; sends nothing |
| `work_out_tds_tcs` | GST TDS under section 51 (2% above ₹2.5 lakh contracts) and marketplace GST TCS under section 52 (0.5%, 1% before 10 Jul 2024) with a check against the TCS shown |
| `late_fee_interest` | Late fee for GSTR-1, GSTR-3B, GSTR-7 and GSTR-9 by turnover band and nil returns, and 18% interest on tax paid late in cash or ITC wrongly used |
| `draft_gstr9` | GSTR-9 tables 4, 5, 6, 8, 9 and 17 for a financial year, with missing months, GSTR-9C and the due date flagged |
| `delete_uploads` | Deletes uploaded registers or GSTR-2B |

The plugin also has eight skills: monthly GST close, ITC reconciliation, make an invoice, check GSTINs, credit and debit notes, e-invoice and e-way bill, annual return, and GST TDS and TCS.

## Account needed

GSTkite runs on Snap Technologies' hosted server at `https://gstkite.com/mcp`. To use the tools you need a GSTkite account: sign up at https://gstkite.com/signup, then sign in when your AI app asks the first time it connects. Your plan sets how many live GSTIN checks you get each month.

This repository holds the plugin (connection settings, skills and logo) and sample files. It contains no server code.

## Install

### Claude Code (plugin)

```
/plugin marketplace add SnapTechnologies-co/gstkite-claude-plugin
/plugin install gstkite@gstkite
```

The plugin connects to the GSTkite server and adds the eight skills. Run `/mcp` and choose GSTkite to sign in with your GSTkite account.

To add only the connector, without the skills:

```
claude mcp add --transport http gstkite https://gstkite.com/mcp
```

### Claude Desktop and claude.ai

Open Settings > Connectors > Add custom connector, name it GSTkite, enter `https://gstkite.com/mcp` and sign in with your GSTkite account when asked.

### ChatGPT

In ChatGPT, turn on developer mode, add a custom connector with the URL `https://gstkite.com/mcp`, and sign in with your GSTkite account when asked.

### Other MCP clients

Any client that supports remote MCP servers over HTTPS with sign-in (OAuth), such as Cursor, Windsurf or VS Code, can connect to `https://gstkite.com/mcp`. Add it as a remote or HTTP server in the client's MCP settings and sign in when asked.

## Try it with the sample month

The `samples` folder has a made-up November 2026 month: a business profile, sales and purchase registers (CSV and xlsx) and a GSTR-2B JSON. Upload them in a chat and ask GSTkite to match ITC and draft GSTR-1 and GSTR-3B.

## Limits and things to check

- GSTR-1 JSON field names follow the GST offline tool's format as documented by third parties; GSTN publishes no public schema. Import a draft into the GST offline tool to check it before relying on it.
- GSTR-2B Excel sheet and column names may change; the JSON download is the reliable input.
- Outward supplies under reverse charge, Table 3.1.1 (e-commerce, section 9(5)) and supplies to composition dealers or UIN holders in Table 3.2 are left out with a warning.
- GSTkite is a preparation tool, not tax advice. Have a CA review blocked credits, set-off, B2CS netting and amendments before filing.

## License

MIT, see [LICENSE](LICENSE).

GSTkite is a trademark of Snap Technologies. The GSTkite name and logo are not covered by the code license.
