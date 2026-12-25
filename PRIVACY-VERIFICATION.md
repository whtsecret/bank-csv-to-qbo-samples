# Privacy Architecture & Zero-Upload Self-Verification Guide

**BankCSVtoQBO** processes financial statements directly inside your browser tab. You never need to trust a marketing claim — verify it yourself in 10 seconds.

## 1. Verify Zero Statement Uploads in Chrome DevTools

1. Open [bankcsvtoqbo.com](https://bankcsvtoqbo.com/) (for `.CSV`) or [bankcsvtoqbo.com/pdf-bank-statement-to-qbo](https://bankcsvtoqbo.com/pdf-bank-statement-to-qbo) (for digital or scanned `.PDF`).
2. Press **`F12`** (or `Cmd+Option+I` on macOS) and switch to the **Network** tab.
3. Click the **Clear** icon (🚫) to clear initial page-load requests.
4. Drop any bank statement CSV, QFX, OFX, or PDF file into the converter.
5. Inspect the Network log:
   - **CSV / QFX / OFX tools:** **Zero** outbound requests are sent. All libraries are bundled inline — you can even disconnect Wi-Fi after loading the page and continue converting.
   - **PDF / OCR tool:** On the very first PDF parsed, your browser fetches open-source `PDF.js` (`cdnjs`) and/or `Tesseract.js` (`jsdelivr`) parsing engines from public CDNs. **Zero bytes of your PDF statement or transaction descriptions ever leave your browser tab.**

## 2. Unlock Metadata Hygiene (v19+)

When you unlock a full PDF export with a paid credit, only a short non-reversible file hash (`PDF Statement #<hash>`) is stored on your account ledger so you can re-download the same statement without paying twice. Original filenames — which often contain account numbers or client names — are **never** transmitted to our servers.

## 3. Related Links

- Free CSV → QBO Converter: https://bankcsvtoqbo.com/
- Free QFX → CSV Converter: https://bankcsvtoqbo.com/qfx-to-csv-converter
- Free OFX → CSV Converter: https://bankcsvtoqbo.com/ofx-to-csv-converter
- PDF Bank Statement → QBO (Local OCR + Reconciliation): https://bankcsvtoqbo.com/pdf-bank-statement-to-qbo
- Bank-Specific PDF Presets: [Wells Fargo](https://bankcsvtoqbo.com/wells-fargo-pdf-to-qbo) · [Bank of America](https://bankcsvtoqbo.com/bank-of-america-pdf-to-qbo) · [Chase](https://bankcsvtoqbo.com/chase-pdf-to-qbo) · [Credit Cards](https://bankcsvtoqbo.com/credit-card-pdf-to-qbo)
