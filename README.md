# Spending Mirror

Drop your bank statement PDF. See where the money actually went. Then read the part you won't like.

**100% private** — the PDF is parsed entirely inside your browser using [pdf.js](https://mozilla.github.io/pdf.js/). Nothing is uploaded, stored, or transmitted anywhere. It's a single self-contained HTML file.

## What it does

- **Balance-over-time chart** with your low point flagged
- **Category breakdown** — where the money went (food delivery, credit-card bills, travel, shopping, …)
- **Top outflow destinations** and a **weekly spending rhythm** chart
- **A blunt "reality check"** — every number computed from your own statement: net kept, daily transaction rate, annualised food-delivery spend, runway if income stopped, and concrete rules to fix it
- **"No income" drawdown mode** — if you're living off savings, enter your total savings and it strips out self-transfers, separates one-off payments from recurring burn, and projects the month your savings hit ₹0
- Full transaction table view, dark-mode support

## Usage

Open `index.html` in any modern browser, or host it on any static host (GitHub Pages, Netlify, Cloudflare Pages). Drag and drop a statement PDF onto the page.

## Compatibility

The parser is tuned for **Kotak Mahindra Bank** savings-account statements (Date / Description / Withdrawal / Deposit / Balance layout). It auto-corrects transaction amounts against the running balance column, so it's fairly robust — but other banks format their PDFs differently and may need parser tweaks.

## License

MIT
