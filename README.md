# Free Bank CSV to QuickBooks `.QBO` Samples & OFX 1.02 Troubleshooting Guide

> **100% synthetic, anonymized sample CSV files** demonstrating the exact formatting quirks that break QuickBooks Desktop and QuickBooks Online Web Connect (`.QBO`) imports — plus verified `INTU.BID` codes and `OL-221` / `OL-222` fixes.

Need to convert a real bank CSV to `.QBO` **locally in your browser with zero server uploads (`$0` free forever)**? Use our pre-configured browser-local converters:

- **All Banks (Multi-CSV Batch Merge & Deduplication):** [BankCSVtoQBO.com](https://bankcsvtoqbo.com/)
- **JPMorgan Chase (`INTU.BID 10898`):** [Chase CSV to QBO Converter](https://bankcsvtoqbo.com/chase-csv-to-qbo)
- **Wells Fargo Headerless 5-Column (`INTU.BID 3000`):** [Wells Fargo CSV to QBO Converter](https://bankcsvtoqbo.com/wells-fargo-csv-to-qbo)
- **Bank of America Messy Summary Cleaner (`INTU.BID 6812`):** [Bank of America CSV to QBO Converter](https://bankcsvtoqbo.com/bank-of-america-csv-to-qbo)
- **American Express Auto Sign-Flip (`INTU.BID 3101`):** [Amex CSV to QBO Converter](https://bankcsvtoqbo.com/amex-csv-to-qbo)
- **Stripe & PayPal Multi-Currency (`INTU.BID 2430`):** [Stripe & PayPal CSV to QBO Converter](https://bankcsvtoqbo.com/stripe-csv-to-qbo)
- **NEW — Digital & Scanned PDF Bank Statements → `.QBO` (100% Local OCR + Reconciliation):** [PDF Bank Statement to QBO Converter](https://bankcsvtoqbo.com/pdf-bank-statement-to-qbo) *(free Chase PDF sample & 5-row `.QBO` preview export before paying; [Pricing](https://bankcsvtoqbo.com/pricing))*
- **Dedicated Bank PDF Pages:** [Wells Fargo PDF → QBO](https://bankcsvtoqbo.com/wells-fargo-pdf-to-qbo) · [Bank of America PDF → QBO](https://bankcsvtoqbo.com/bank-of-america-pdf-to-qbo) · [Chase PDF → QBO](https://bankcsvtoqbo.com/chase-pdf-to-qbo) · [Credit Card PDF → QBO](https://bankcsvtoqbo.com/credit-card-pdf-to-qbo)
- **Free Reverse Tools (`$0`):** [QFX to CSV Converter](https://bankcsvtoqbo.com/qfx-to-csv-converter) · [OFX to CSV Converter](https://bankcsvtoqbo.com/ofx-to-csv-converter)
- **Security Audit:** [How to verify zero uploads yourself in Chrome DevTools (`PRIVACY-VERIFICATION.md`)](PRIVACY-VERIFICATION.md)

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
| **Capital One** | `1009` | `<CREDITCARDMSGSRSV1>` | Split Debit/Credit ready |
| **Citibank** | `24909` | `<BANKMSGSRSV1>` / `<CREDITCARDMSGSRSV1>` | Watch parenthesized negatives like `($45.00)` |
| **Generic / Stripe / PayPal / Wise** | `2430` | `<BANKMSGSRSV1>` | Safe universal clearing-account ID |

---

## Quick `OL-221` & `OL-222` Fix Checklist

See [`OFX-102-QUICKBOOKS-CHECKLIST.md`](OFX-102-QUICKBOOKS-CHECKLIST.md) or the full online guide at [Fix QuickBooks Errors OL-221 & OL-222](https://bankcsvtoqbo.com/fix-ol-221-ol-222).

## License

MIT License — all sample CSVs contain 100% fictional test data for accounting QA and parser testing.
