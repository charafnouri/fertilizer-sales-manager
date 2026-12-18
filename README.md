# Agricultural Fertilizer Sales Manager — Trial Version

A standalone trial web app for managing agricultural fertilizer sales: inventory,
customers (with full history), suppliers, sales, purchases, payments, expenses,
reports, capital and profit. Interface in **Arabic, French and English**
(language switcher at the top; Arabic is right-to-left). Currency: Algerian
dinar (DZD/DA).

## Important: trial / data storage

This is a **trial version**. It is a single static page (`index.html`) with no
server and no account. **All data is stored only in each visitor's own browser
(`localStorage`)**. Each person who opens the link gets their own empty copy;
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
- Starts empty; responsive for phone and desktop.

Formulas: customer debt = sales − payments on sales − later payments;
supplier debt likewise for purchases; cash = opening cash + receipts −
payments out − expenses; inventory value = Σ stock × purchase price;
current capital = cash + inventory value + customer debts − supplier debts;
net profit = gross profit − expenses.

## Run locally

Open `index.html` in any modern browser. No build step and no dependencies.

## Publish with GitHub Pages

The included workflow (`.github/workflows/pages.yml`) deploys the repository
root to GitHub Pages on every push to `main` (and can be run manually from the
Actions tab). It uses `actions/configure-pages` with `enablement: true`, so
Pages is enabled automatically on the first run. Once the workflow succeeds,
the app is available at `https://<username>.github.io/<repository>/` and anyone
with the link can open it without an account.
