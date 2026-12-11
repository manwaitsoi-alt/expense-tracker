# Expense Tracker

Version 1.0.0

A single-file, offline expense tracker. Open `index.html` in a browser; there is nothing to install and no server. All data stays in your browser.

## Features
- Log expenses: amount, date, category, vendor, payment method, note, optional receipt image
- Dashboard: monthly total, daily average, category donut chart, 6-month trend
- Monthly budget per category, with green / amber (80%) / red (over) bars
- Filter the list by date range and category; export the filtered list as CSV for accounting
- Editable categories and payment methods (add, rename, archive)
- Duplicate warning, JSON backup and restore (including receipts), phone-friendly layout

## Notes
- One currency for the whole app, chosen at first run. Amounts are never converted.
- Receipts are shrunk to 1400px JPEG and stored in IndexedDB. Browsers can clear site data, so download a backup from Settings now and then.
- Not in v1: multiple users or sync, recurring expenses, multi-currency, refunds, PDF receipts. See `PLAN.md`.

## Run with a local server (optional)
```bash
python3 -m http.server 8765
```
Then open http://localhost:8765.
