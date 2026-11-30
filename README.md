# Ledgerly — Small Business Profit & Expense Calculator

Ledgerly is a lightweight financial dashboard for small businesses, designed with Nigerian business needs in mind. Record sales and operating costs, understand gross and net profit, track customer balances, and export a useful record of transactions.

**Live application:** https://canuhackij.github.io/small-business-profit-calculator/  
**Currency:** Nigerian naira (₦) by default  
**Privacy:** Records are kept in browser storage on your device. There is no account or server.

## Features

- Dashboard with revenue, cost of goods sold, gross profit, operating expenses, net profit, margin, expense coverage ratio, and outstanding customer payments.
- Sales ledger with product or service, quantity, unit price, per unit cost, amount received, customer, source, date, and balance due.
- Expense ledger with editable categories, dates, search, and date filters.
- Monthly revenue and expense trend charts, expense category breakdown, and period summaries.
- Profit target calculator estimating revenue, expenses, and sales volume at an expected net margin.
- CSV report export, print-friendly browser reports, and JSON backup/import.
- Responsive layout and selectable currency.
- Optional illustrative demo records, explicitly labeled as demo data.

## Accounting assumptions

- Sales revenue is quantity multiplied by selling price. A sale counts as revenue when recorded, including when the customer has not paid in full. Outstanding balances are shown separately; this is a simple accrual-style sales view.
- Cost of goods sold is quantity multiplied by the per-unit cost entered on a sale. Gross profit is revenue minus cost of goods sold.
- Net profit is gross profit minus recorded operating expenses. Profit margin is net profit divided by revenue; it is zero when revenue is zero.
- The app does not calculate tax, depreciation, inventory valuation, refunds, or payable liabilities. It is a record-keeping aid, not a substitute for formal accounts or tax advice.

## Use the application

Open the live link, choose **Settings** to enter a business name and currency, then add sales and expenses. Use the period selector to update the dashboard. Sales and expense pages have their own search and date filters. From **Reports**, export the selected period as CSV or print it to save as PDF using your browser. From **Settings**, export a JSON backup regularly; import it on the same or a different device to restore records.

Data remains in the current browser profile. Private browsing, clearing site data, or switching browsers/devices can make those records unavailable, so keep backups. Do not enter sensitive customer payment details.

## Run locally

This is a static application with no build step or package installation. Open `index.html` in a modern browser, or serve the project folder with any static file server. For example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deployment

GitHub Pages deployment is configured through `.github/workflows/pages.yml`. On GitHub, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions** if Pages has not already been enabled for this repository. Once enabled, pushes to `main` publish the static site at the live URL above. The workflow can also be run manually from the Actions tab.

## Project structure

```text
index.html                 Application markup, styles, and client-side logic
.github/workflows/pages.yml  GitHub Pages deployment workflow
README.md                  Usage, accounting assumptions, and deployment notes
```

## License

MIT. See [LICENSE](LICENSE).

