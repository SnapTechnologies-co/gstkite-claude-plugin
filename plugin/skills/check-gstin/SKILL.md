---
name: "check-gstin"
description: "Check whether GSTINs are valid with GSTkite. Use when the user asks to verify, validate or check a GSTIN or a list of customer or supplier GSTINs."
---

# Check GSTINs with GSTkite

1. Call `check_gstin` with all the GSTINs at once (up to 200). Set `live: true` if the user wants the name, status or registration date. Live checks count toward the monthly limit of the user's GSTkite plan, so only go live when they want those details.
2. Report which passed and, for each one that failed, the reason in plain words.
3. For live results, give the legal name, status and registration date. If a result is marked as sample data, say plainly that it is test data and not the real registration.
4. Be clear about the limit: the offline check catches typos (length, state code, PAN part, check digit) but can't say whether a GSTIN is active, suspended or cancelled. Only a live lookup can. If the monthly live checks are used up, say so and mention that a higher GSTkite plan includes more.
