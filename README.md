# Bata POS & Inventory Management System

A multi-branch point-of-sale and inventory system built with **Oracle APEX** and **PL/SQL**. Every sale deducts stock from the selling branch's own inventory, produces a printable invoice, and feeds a branch-wise dashboard. Branch staff see only their own branch, while the Head Branch can view and manage every branch.

> Built as a database-management project at the University of Dhaka (MIS).

---

## Demo

| Video | What it shows |
|---|---|
| [POS sale and invoice](media/pos-sale-demo.mp4) | Add shoes to the cart, complete a sale, invoice popup, print |
| [Dashboard](media/dashboard-demo.mp4) | KPIs, 7-day sales chart, top products, branch summary, restock alerts |
| [Inventory](media/inventory-demo.mp4) | Stock by size, add stock, add product (Head Branch only) |

> Click a link, then press play on the GitHub video viewer.

![Login screen](media/login.jpeg)

---

## Features

### Point of Sale
- Product grid with live stock per branch, search by name or SKU
- Cart with quantity controls, discount, and Cash / Card / bKash payment
- Customer name and phone captured on every sale (existing customers are matched by phone)
- Prices always come from the database, never from the browser

### Automatic stock control
- Each sale **reduces stock only in the selling branch**
- Stock rows are locked (`SELECT ... FOR UPDATE`) and checked before the sale is saved, so two cashiers cannot oversell the same item
- If anything fails, the whole sale is rolled back

### Invoice
- Popup invoice with branch details, cashier, customer, items, subtotal, discount, and total
- Print-friendly layout
- Built with an APEX AJAX callback that returns JSON (`apex_json`) and a small JavaScript renderer

### Branch-wise dashboard
- 8 KPI cards: today's sales, items sold, monthly sales, all-time sales, orders, stock in hand, low / out-of-stock
- Sales for the last 7 days
- Top 5 products by items sold
- Needs-restock table
- Branch-wise summary table (Head Branch only)

### Role and branch based access
| User | Sees |
|---|---|
| Branch manager / cashier | Only their own branch (data, dashboard, inventory) |
| Head Branch (admin) | A branch dropdown to switch between any branch or all branches |

Access is enforced **on the server** using the logged-in user's branch, not by hiding buttons.

### Inventory management (Head Branch)
- Stock-by-size table with In stock / Low stock / Out of stock status
- **Add stock** to any branch (writes directly to the database)
- **Add product** (inserts into the products table, with duplicate SKU check)

### Authentication
- Custom APEX authentication scheme
- Passwords stored as salted SHA-256 hashes, never as plain text
- Post-login procedure loads the user's role and branch into application items

---

## Tech stack

| Layer | Technology |
|---|---|
| Platform | Oracle APEX |
| Database | Oracle SQL, PL/SQL (package, function, procedure) |
| Front end | HTML, CSS, JavaScript (AJAX, JSON) |
| Dynamic content | PL/SQL Dynamic Content regions, Dynamic Actions, Modal Dialog pages |

---

## Database design

Eight tables, all prefixed with `BATA_`:

```
bata_branches ──< bata_employees
      │
      ├──< bata_inventory >── bata_products >── bata_categories
      │
      └──< bata_sales >──< bata_sale_items >── bata_products
                │
                └── bata_customers
```

| Table | Purpose |
|---|---|
| `bata_branches` | Branches, with an `is_head` flag for the Head Branch |
| `bata_employees` | Users, role (admin / manager / cashier), branch, password hash |
| `bata_categories` | Men, Women, Kids, Slippers |
| `bata_products` | Name, SKU, price, colour, category |
| `bata_inventory` | Stock per product, **per branch, per size**, with reorder level |
| `bata_customers` | Customers, unique by phone |
| `bata_sales` | One row per sale (branch, cashier, customer, totals, payment method) |
| `bata_sale_items` | Items in each sale (size, quantity, unit price, line total) |

### PL/SQL objects
- `pos_pkg.checkout` : validates, locks stock, saves the sale and items, deducts stock in one transaction
- `pos_pkg.add_stock` : adds or tops up stock for a branch (admin / manager only)
- `pos_pkg.hash_pw` : salted SHA-256 hashing
- `pos_login` : custom authentication function
- `pos_post_auth` : sets branch and role after login

---

## How to run it

1. Create a free workspace at [apex.oracle.com](https://apex.oracle.com).
2. Open **SQL Workshop → SQL Scripts → Create**, paste the contents of [`bata_pos_oracle.sql`](bata_pos_oracle.sql) and **Run**.
3. Create a new APEX application and add:
   - a **Custom authentication scheme** with function `pos_login` and post-authentication procedure `pos_post_auth`
   - application items `G_EMP_ID`, `G_EMP_NAME`, `G_ROLE`, `G_BRANCH_ID`, `G_BRANCH_NAME`
4. Build pages: POS (1), Dashboard (2), Inventory (3), Add stock (4, modal), Add product (5, modal).
5. Sign in with a demo account. The default passwords are set in the SQL script and should be changed before sharing the app publicly.

---

## What I learned

- Designing a normalised schema for a multi-branch business, with stock tracked per branch and size
- Writing transaction-safe PL/SQL (row locking, validation, rollback)
- Enforcing access rules on the server instead of only in the interface
- Connecting APEX with JavaScript through AJAX callbacks and JSON
- Turning raw sales data into KPIs and charts a manager can act on

---

## Author

**MD. Suffiullah**: MIS student, University of Dhaka. Aspiring Data Analyst (Power BI, Excel, SQL, Python).

[Portfolio](https://safi2211.github.io/portfolio/) · [GitHub](https://github.com/safi2211)
