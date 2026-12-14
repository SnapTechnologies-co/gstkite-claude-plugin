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
| `delete_uploads` | Deletes uploaded registers or GSTR-2B |

The plugin also has four skills: monthly GST close, ITC reconciliation, make an invoice, and check GSTINs.

## Account needed

GSTkite runs on Snap Technologies' hosted server at `https://gstkite.com/mcp`. To use the tools you need a GSTkite account: sign up at https://gstkite.com/signup, then sign in when your AI app asks the first time it connects. Your plan sets how many live GSTIN checks you get each month.

This plugin holds connection settings, skills and the logo. It contains no server code. Everything you ask the GSTkite tools to do is sent to the GSTkite server at `https://gstkite.com/mcp` and handled under the [GSTkite privacy policy](https://gstkite.com/privacy).

## Install

### Claude Code (plugin)

```
/plugin marketplace add SnapTechnologies-co/gstkite-claude-plugin
/plugin install gstkite@gstkite
```

The plugin connects to the GSTkite server and adds the four skills. Run `/mcp` and choose GSTkite to sign in with your GSTkite account.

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

The `samples` folder of the [GitHub repository](https://github.com/SnapTechnologies-co/gstkite-claude-plugin) has a made-up November 2026 month: a business profile, sales and purchase registers (CSV and xlsx) and a GSTR-2B JSON. Upload them in a chat and ask GSTkite to match ITC and draft GSTR-1 and GSTR-3B.

## Limits and things to check

- GSTR-1 JSON field names follow the GST offline tool's format as documented by third parties; GSTN publishes no public schema. Import a draft into the GST offline tool to check it before relying on it.
- GSTR-2B Excel sheet and column names may change; the JSON download is the reliable input.
- Outward supplies under reverse charge, Table 3.1.1 (e-commerce, section 9(5)) and supplies to composition dealers or UIN holders in Table 3.2 are left out with a warning.
- GSTkite is a preparation tool, not tax advice. Have a CA review blocked credits, set-off, B2CS netting and amendments before filing.

## License

MIT, see [LICENSE](LICENSE).

GSTkite is a trademark of Snap Technologies. The GSTkite name and logo are not covered by the code license.
