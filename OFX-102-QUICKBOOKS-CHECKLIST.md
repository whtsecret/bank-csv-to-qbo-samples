# OFX 1.02 QuickBooks Web Connect (`.QBO`) Compliance Checklist

QuickBooks `.QBO` files use legacy **OFX 1.02 SGML** (not XML). Every checklist item below prevents the most common import failures in QuickBooks Desktop and QuickBooks Online:

## 1. Line Endings & 9-Line Header (Prevents Silent Rejects & `OL-222`)
- Enforce Windows **`CRLF` (`\r\n`)** line endings (avoid Unix `LF`).
- Include all 9 required header lines before `<OFX>`:
  ```text
  OFXHEADER:100
  DATA:OFXSGML
  VERSION:102
  SECURITY:NONE
  ENCODING:USASCII
  CHARSET:1252
  COMPRESSION:NONE
  OLDFILEUID:NONE
  NEWFILEUID:NONE
  ```

## 2. Character Sanitization (Fixes `OL-222`)
- Escape `&` → `&amp;` inside `<NAME>` and `<MEMO>` (e.g., `AT&T`, `H&R Block`, `Bed Bath & Beyond`).
- Escape `<` → `&lt;` and `>` → `&gt;`.
- Convert Unicode smart quotes (`’` / `“`), em-dashes (`—`), and non-breaking spaces to strict **US-ASCII** before exporting under `ENCODING:USASCII` / `CHARSET:1252`.
- Strip UTF-8 BOM (`\uFEFF`) and raw control bytes/tabs.
- Truncate `<NAME>` to **32 characters max**; preserve the full merchant description inside `<MEMO>` (up to 255 characters).

## 2b. PDF Statement Edge Cases (Prevents Year-End Reconciliation Errors)
- **Dec → Jan Year Rollover:** When a statement period spans `December 15, 2026 – January 14, 2027` and rows omit the year (`01/04`), assign `2027` to January rows — never blindly apply the start year.
- **Same-Line Balance Headers:** Parse `Beginning Balance` and `Ending Balance` anchored directly to each label instead of taking the last number on the line.
- **Unsigned Deposits/Withdrawals Columns:** Use running-balance delta (`currentBal - previousBal`) to infer debit/credit polarity accurately when statements omit `-` signs.
- **Multi-Line Wrapped Descriptions:** Concatenate continuation lines before creating `<STMTTRN>` so memo details and check numbers aren't silently dropped.

## 3. Institution & Container Matching (Fixes `OL-221`)
- Supply a valid active `<INTU.BID>` from Intuit's `fidir.txt` (default universal fallback: `3000` or `2430`).
- Checking & Savings accounts **must** use `<BANKMSGSRSV1>` → `<STMTRS>` → `<BANKACCTFROM>`.
- Credit Card accounts **must** use `<CREDITCARDMSGSRSV1>` → `<CCSTMTRS>` → `<CCACCTFROM>`.

## 4. Polarity & Deduplication
- Outflows, debits, and credit card purchases must be **negative** (`-45.00`).
- Deposits, refunds, and card payments must be **positive** (`+500.00`).
- Give every `<STMTTRN>` a deterministic `<FITID>` so re-importing overlapping monthly CSVs does not duplicate transactions.
- Map check numbers into `<CHECKNUM>` and set `<TRNTYPE>CHECK`.

Try the automated browser-local validator (zero uploads, `$0` free forever):
https://bankcsvtoqbo.com/
