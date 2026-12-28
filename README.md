# Free Bank CSV to QuickBooks `.QBO` Samples & OFX 1.02 Troubleshooting Guide

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

> **Updated December 28, 2026** — **100% synthetic, anonymized sample CSV files** demonstrating the exact formatting quirks that break QuickBooks Desktop and QuickBooks Online Web Connect (`.QBO`) imports — plus verified `INTU.BID` codes and `OL-221` / `OL-222` fixes.

---

## Free to Use in Articles, QA & Tools (`CC BY 4.0` Attribution License)

All synthetic bank CSV fixtures, `INTU.BID` lookup tables, and OFX 1.02 troubleshooting documentation in this repository are released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)** — **free for commercial and non-commercial use** in bookkeeping tutorials, QuickBooks help guides, parser test suites, and FinTech research, **provided you include a clear attribution link back to [`https://bankcsvtoqbo.com/`](https://bankcsvtoqbo.com/)**.

### Quick Copy-Paste Attribution

- **Markdown:**
  ```markdown
  Sample fixtures & OFX 1.02 reference: [BankCSVtoQBO](https://bankcsvtoqbo.com/) ([Open GitHub Samples](https://github.com/whtsecret/bank-csv-to-qbo-samples), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
  ```
- **HTML:**
  ```html
  <p>Sample fixtures &amp; OFX 1.02 reference: <a href="https://bankcsvtoqbo.com/">BankCSVtoQBO</a> (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>).</p>
  ```
- **Plain Text / Docs / Tutorials:**
  ```text
  Source: BankCSVtoQBO (https://bankcsvtoqbo.com/) — CC BY 4.0
  ```

---

## Live Browser-Local Converters (Zero File Uploads)

Need to convert real bank CSV, QIF, QFX, OFX, or PDF statements **locally in your browser with zero server uploads**?

- **All-in-One Format Hub (CSV, PDF, Excel, QIF, QFX, OFX, IIF):** [QBO File Converter Hub](https://bankcsvtoqbo.com/qbo-file-converter)
- **NEW (v22) — Local Financial Format Converters (`$0`, Zero-CDN, Offline-Ready):**
  - [QFX to QBO Converter](https://bankcsvtoqbo.com/qfx-to-qbo-converter) · [OFX to QBO Converter](https://bankcsvtoqbo.com/ofx-to-qbo-converter) · [Excel (.XLSX) to QBO Converter](https://bankcsvtoqbo.com/excel-to-qbo-converter)
  - [QBO to IIF Converter (QuickBooks Desktop)](https://bankcsvtoqbo.com/qbo-to-iif-converter) · [QBO to Excel Converter](https://bankcsvtoqbo.com/qbo-to-excel-converter) · [QIF to QBO Converter](https://bankcsvtoqbo.com/qif-to-qbo-converter)
- **Free Multi-CSV Batch Merge & Deduplication (`$0` Forever):** [BankCSVtoQBO.com](https://bankcsvtoqbo.com/)
- **Dedicated Bank CSV → `.QBO` Presets (`$0`, 8 Banks + Fintechs):**
  - [Chase (`INTU.BID 10898`)](https://bankcsvtoqbo.com/chase-csv-to-qbo) · [Wells Fargo (`INTU.BID 3000`)](https://bankcsvtoqbo.com/wells-fargo-csv-to-qbo) · [Bank of America (`INTU.BID 6812`)](https://bankcsvtoqbo.com/bank-of-america-csv-to-qbo) · [American Express (`INTU.BID 3101`)](https://bankcsvtoqbo.com/amex-csv-to-qbo)
  - **NEW (v22):** [Navy Federal (`INTU.BID 14545`)](https://bankcsvtoqbo.com/navy-federal-csv-to-qbo) · [U.S. Bank (`INTU.BID 2153`)](https://bankcsvtoqbo.com/us-bank-csv-to-qbo) · [Mercury (`INTU.BID 2430`)](https://bankcsvtoqbo.com/mercury-csv-to-qbo) · [Stripe & PayPal (`INTU.BID 2430`)](https://bankcsvtoqbo.com/stripe-csv-to-qbo)
- **Digital & Scanned PDF Bank Statements → `.QBO` (Batch up to 12 PDFs, 100% Local OCR + Reconciliation):** [PDF Bank Statement to QBO Converter](https://bankcsvtoqbo.com/pdf-bank-statement-to-qbo) *(free Chase PDF sample & 5-row `.QBO` preview export before paying; [Pricing](https://bankcsvtoqbo.com/pricing))*
- **Dedicated Bank PDF → `.QBO` Pages (7 Banks + Credit Cards):**
  - [Chase PDF → QBO](https://bankcsvtoqbo.com/chase-pdf-to-qbo) · [Wells Fargo PDF → QBO](https://bankcsvtoqbo.com/wells-fargo-pdf-to-qbo) · [Bank of America PDF → QBO](https://bankcsvtoqbo.com/bank-of-america-pdf-to-qbo)
  - [Capital One PDF → QBO](https://bankcsvtoqbo.com/capital-one-pdf-to-qbo) · [Citibank PDF → QBO](https://bankcsvtoqbo.com/citibank-pdf-to-qbo) · [American Express PDF → QBO](https://bankcsvtoqbo.com/amex-pdf-to-qbo) · [Credit Card PDF → QBO](https://bankcsvtoqbo.com/credit-card-pdf-to-qbo)
- **Free Reverse Format Tools (`$0`, Offline-Ready):** [QFX to CSV Converter](https://bankcsvtoqbo.com/qfx-to-csv-converter) · [OFX to CSV Converter](https://bankcsvtoqbo.com/ofx-to-csv-converter)
- **Security & Error Guides:** [Fix QuickBooks Errors OL-221 & OL-222](https://bankcsvtoqbo.com/fix-ol-221-ol-222) · [Zero-Upload Chrome DevTools Audit (`PRIVACY-VERIFICATION.md`)](PRIVACY-VERIFICATION.md)

> **Upcoming January 2027 Tax-Season Tools (in development):** Local `QFX / OFX File Viewer`, `CSV → IIF`, `CSV → QFX / OFX`, `PDF Bank Statement → Excel`, `IIF / QFX Format Reference`, and `ACH Trace Number` lookup guides, plus presets for Truist, Ally, Wise, and Square.

---

## Included Synthetic Sample Files (`/samples`)

| File | Real-World Quirk Modeled | Key Fix Required |
|---|---|---|
| [`samples/chase-business-checking.csv`](samples/chase-business-checking.csv) | Standard header row, merchant names containing raw `&` (`AT&T`, `Bed Bath & Beyond`) | Escape `&` → `&amp;` to prevent QuickBooks **`OL-222`** |
| [`samples/wells-fargo-headerless-5col.csv`](samples/wells-fargo-headerless-5col.csv) | **Zero header row**; Row 1 is already live data (`Date, Amount, "*", CheckNum, Description`) | Enable headerless mode so Row 1 isn't dropped; map Col 4 → `<CHECKNUM>` |
| [`samples/bank-of-america-messy-summary.csv`](samples/bank-of-america-messy-summary.csv) | **5 top summary rows** (`Summary Amt.`, `Beginning balance`) + in-table balance row + split `Debit`/`Credit` | Auto-scan to find real header row, strip summary rows, combine Debit (`-`) / Credit (`+`) |
| [`samples/amex-credit-card-inverted.csv`](samples/amex-credit-card-inverted.csv) | **Reversed polarity**: purchases are positive (`312.40`), payments are negative (`-2450.00`) | Invert signs + emit `<CREDITCARDMSGSRSV1>` container |
| [`samples/stripe-balance-transactions.csv`](samples/stripe-balance-transactions.csv) | ISO `YYYY-MM-DD` timestamps + `Amount` / `Fee` / `Net` clearing columns | Map `Net` (or `Amount` if booking fees separately) inside a Clearing Checking account (`INTU.BID 2430`) |

---

## Verified QuickBooks `INTU.BID` Directory Quick Reference

| Institution | `INTU.BID` | OFX Container | Notes |
|---|---|---|---|
| **Wells Fargo (Universal Fallback)** | `3000` | `<BANKMSGSRSV1>` / `<CREDITCARDMSGSRSV1>` | Widely accepted across QuickBooks Desktop 2019–2026 & QBO |
| **JPMorgan Chase** | `10898` | `<BANKMSGSRSV1>` / `<CREDITCARDMSGSRSV1>` | Switch Account Type to Card for Chase Ink/Sapphire |
| **Bank of America** | `6812` | `<BANKMSGSRSV1>` | Fallback to `3000` if legacy `fidir.txt` rejects `6812` |
| **American Express** | `3101` | `<CREDITCARDMSGSRSV1>` | Always verify purchases are negative (`-`) |
| **Capital One** | `1009` | `<CREDITCARDMSGSRSV1>` | Split Debit/Credit & dual-date strip ready |
| **Citibank** | `24909` | `<BANKMSGSRSV1>` / `<CREDITCARDMSGSRSV1>` | Watch parenthesized negatives like `($45.00)` |
| **Generic / Stripe / PayPal / Wise / Mercury** | `2430` | `<BANKMSGSRSV1>` | Safe universal clearing-account ID |

---

## Quick `OL-221` & `OL-222` Fix Checklist

See [`OFX-102-QUICKBOOKS-CHECKLIST.md`](OFX-102-QUICKBOOKS-CHECKLIST.md) or the full online guide at [Fix QuickBooks Errors OL-221 & OL-222](https://bankcsvtoqbo.com/fix-ol-221-ol-222).

## License

Licensed under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)** — all sample CSVs contain 100% synthetic, fictional test data for accounting QA and parser testing. Free for commercial and editorial reuse with an attribution link back to [`https://bankcsvtoqbo.com/`](https://bankcsvtoqbo.com/).
