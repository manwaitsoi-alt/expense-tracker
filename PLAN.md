# Expense Tracker: build plan (revised)

## Settled decisions
| # | Decision |
|---|----------|
| 1 | Single user, all data in the browser (localStorage for expenses/settings, IndexedDB for receipts). No accounts or server. |
| 2 | Responsive web page, phone-friendly (camera capture for receipts). No native app. |
| 3 | Editable categories: add, rename, archive. Start with 9 defaults. Rename updates old expenses; archived categories stay on old expenses but leave the pickers. |
| 4 | One monthly budget per category, applied to every month, no rollover. |
| 5 | One currency for the whole app, chosen at first run. No conversion. |
| 6 | CSV columns: Date, Category, Vendor, Payment Method, Amount, Currency, Note, Has Receipt. Respects current filters. No tax column, no zipped receipts. |
| 7 | No recurring expenses in v1. |
| 8 | Receipts: images only, one per expense, shrunk to 1400px JPEG. Warn when stored receipts pass about 200 MB. No PDFs. |
| 9 | Amounts must be positive. No refunds or negative amounts; edit or delete the original instead. |
| 10 | Duplicate warning when date + amount + vendor match an existing expense. One-click override, never blocks saving. |
| 11 | Payment methods are editable like categories (add, rename, archive), with Cash, Credit card, Debit card, Bank transfer, Mobile pay as defaults. |
| 12 | Archiving a category removes its budget from the current dashboard. Past months with spending in it still show it, as spending without a budget. |
| 13 | Budget bar: green under 80%, amber from 80%, red over budget with the amount over. No end-of-month projection. |
| 14 | Dashboard follows its month picker only; list and CSV follow the filters. An "Export this month" shortcut sets the filters to the dashboard's month. |
| 15 | JSON backup holds everything (expenses, categories, payment methods, budgets, currency, receipts). Restore replaces all data after a confirmation showing how many expenses will be overwritten. No merge. |
| 16 | Testing is done by driving the real page in the browser at desktop and phone widths, with seeded data. No test framework. |

## Current state
`index.html` is a working prototype of the core: add/edit/delete, receipts, dashboard, budgets, filters, CSV. It has fixed categories and payment methods, a currency picker in the header, and no vendor field. It has not been tested yet.

## Steps
1. **Test the prototype**: seed data, check totals, budget bars, filters, CSV quoting and formula-injection guard, receipt upload and view.
2. **Data model change**: categories and payment methods become stored lists with an archived flag. Expenses keep the name, and rename migrates them.
3. **Category and payment-method management**: one settings dialog with add, rename and archive. Archived items leave pickers and current budgets (decision 12).
4. **First-run setup**: pick the currency, then lock it. Changing it later is in settings, with a warning that amounts are not converted.
5. **Vendor field**: form, list column, CSV column.
6. **Duplicate warning** on save (decision 10).
7. **Receipt storage warning** at about 200 MB, using the stored image sizes.
8. **Export this month** shortcut next to the dashboard month picker.
9. **Backup and restore** as one JSON file, with the overwrite confirmation (decision 15).
10. **Mobile pass**: camera `capture` input, table to cards under 600px, touch-sized controls.
11. **Final test**: every flow at desktop and phone widths, then fix what breaks.

## Out of scope for v1
Multi-user, sync, recurring expenses, multi-currency, tax columns, receipt zip export, PDFs, refunds, per-month budget overrides, rollover, spend projection, merge on restore.
