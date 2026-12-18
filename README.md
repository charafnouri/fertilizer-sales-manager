# Agricultural Fertilizer Sales Manager — Trial Version

A standalone trial web app for managing agricultural fertilizer sales: inventory,
customers (with full history), suppliers, sales, purchases, payments, expenses,
reports, capital and profit. Interface in **Arabic, French and English**
(language switcher at the top; Arabic is right-to-left). Currency: Algerian
dinar (DZD/DA).

## Important: trial / data storage

This is a **trial version**. It is a single static page (`index.html`) with no
server and no account. **All data is stored only in each visitor's own browser
(`localStorage`)**. Each person who opens the link first sees the same standard sample/demo data in their own copy;
data is **not shared** between devices or people, and clearing the browser's
site data erases it. Use the built-in **Export JSON** backup regularly; the
file can be re-imported on any device.

For shared, multi-user data with a login, a backend/database service would be
required — that is intentionally out of scope for this trial.

## Features

- Dashboard: current capital, realized net profit, cash, customer debts,
  pending DSA receivables, supplier debts, inventory value, low-stock alerts,
  opening cash setting.
- Products/inventory with search and low-stock highlighting.
- Customers (farmers) with a file view: total bought, total paid, remaining
  debt, chronological history of sales and payments with the running debt, a
  document checklist (received/missing, date, notes — no file uploads), and a
  printable invoice for each individual sale.
- Suppliers and supplier debt (demo supplier: Asmidal, paid directly).
- Purchases are quotas/batches: each purchase has a quota name/number and is
  kept separate for debt, profit and dates. Leaving the paid amount empty
  records it as paid in full immediately. A quota summary shows quantity
  bought/sold/remaining, cost, farmer halves received, DSA received/pending,
  expected vs realized profit, and open/closed status.
- Sales are linked to a quota (quantity cannot exceed the quota remaining or
  stock) and are subsidized by default: the farmer pays his half (50%)
  immediately and the other half stays pending with the DSA (Direction des
  Services Agricoles). Non-subsidized sales keep cash/credit/partial behavior.
  Printable invoice from Sales and from the customer file; subsidized invoices
  show the farmer half, DSA half, DSA received/pending and the quota.
- Payments panel: pending DSA amounts with days waiting, recording DSA
  reimbursements per sale (partial or full), plus customer and supplier
  payments. Expenses and date-range reports (realized vs expected/pending
  profit).
- JSON export/import backup, clearly labelled sample/demo data, and
  clear-all-data with confirmation.
- Starts with standard sample/demo data on first visit (clear all data in
  Settings to start for real; it will not reload after clearing); responsive
  for phone and desktop, wide tables swipe sideways on mobile.

Formulas: subsidized sale total is split 50/50 — farmer debt only ever covers
his half minus what he paid (normally zero, paid immediately), the DSA half is
a separate pending receivable; customer debt = farmer dues − payments on sales
− later payments; supplier debt likewise for purchases; cash = opening cash +
farmer payments + customer payments + DSA reimbursements − purchase payments −
supplier payments − expenses; inventory value = Σ stock × purchase price;
current capital = cash + inventory value + customer debts + pending DSA −
supplier debts. Profit on a subsidized sale is realized only once its DSA half
has been fully received (non-subsidized profit counts immediately);
net profit = realized gross profit − expenses. Prices/margin are editable per
product and per quota — nothing is hard-coded.

## Run locally

Open `index.html` in any modern browser. No build step and no dependencies.

## Publish with GitHub Pages

GitHub Pages is enabled for this repository with **Deploy from a branch**
(`main`, `/ (root)`), so every push to `main` republishes the app. It is live at
https://charafnouri.github.io/fertilizer-sales-manager/ and anyone with the
link can open it without an account.
