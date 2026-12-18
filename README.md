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

- Dashboard: current capital, net profit, cash, customer debts, supplier
  debts, inventory value, low-stock alerts, opening cash setting.
- Products/inventory with search and low-stock highlighting.
- Customers with a file view: total bought, total paid, remaining debt, and a
  chronological history of sales and payments with the running debt.
- Suppliers and supplier debt.
- Sales (cash, credit, or partial payment) with automatic profit, stock
  decrease, and a printable invoice/receipt.
- Purchases with stock increase and weighted-average purchase cost.
- Separate customer and supplier payments, expenses, and date-range reports.
- JSON export/import backup, clearly labelled sample/demo data, and
  clear-all-data with confirmation.
- Starts with standard sample/demo data on first visit (clear all data in Settings to start for real; it will not reload after clearing); responsive for phone and desktop.

Formulas: customer debt = sales − payments on sales − later payments;
supplier debt likewise for purchases; cash = opening cash + receipts −
payments out − expenses; inventory value = Σ stock × purchase price;
current capital = cash + inventory value + customer debts − supplier debts;
net profit = gross profit − expenses.

## Run locally

Open `index.html` in any modern browser. No build step and no dependencies.

## Publish with GitHub Pages

GitHub Pages is enabled for this repository with **Deploy from a branch**
(`main`, `/ (root)`), so every push to `main` republishes the app. It is live at
https://charafnouri.github.io/fertilizer-sales-manager/ and anyone with the
link can open it without an account.
