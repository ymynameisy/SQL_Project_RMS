# SQL_Project_RMS
A web-based Restaurant Management System built using Python, Flask, MySQL, HTML, CSS, and JavaScript. It streamlines restaurant operations, including order processing, kitchen ticket management, billing, menu administration, and customer management through an integrated database-driven platform.

## Features

- **Take order:** pick dishes, adjust quantities, choose a customer or walk-in, and send the order to the kitchen
- **Kitchen:** pending and preparing orders as tickets; start cooking, mark completed or cancel
- **Orders and bills:** list of all orders with totals, and a printable bill for each one
- **Menu:** add, edit and delete dishes, or mark them sold out
- **Customers:** add customers and see how many orders each has placed

## Tech stack

- Backend: Python, Flask
- Database: MySQL 8 (mysql-connector-python)
- Frontend: HTML (Jinja templates), CSS, JavaScript

## Database

The `RMS` database has four tables:

| Table | Holds |
|---|---|
| `MENU` | dishes with category, price and availability |
| `CUSTOMERS` | name, phone and email |
| `ORDERS` | customer, date, total and status (Pending, Preparing, Completed, Cancelled) |
| `ORDER_ITEMS` | the dishes, quantities and prices in each order |

`ORDERS` links to `CUSTOMERS`, and `ORDER_ITEMS` links to both `ORDERS` and `MENU`
with foreign keys. The script with tables and sample data is in
[`database/rms.sql`](Restaurant_Management_System/database/rms.sql).

## Setup

You need Python 3.10 or newer and MySQL 8.

1. Clone the repository and go into the project folder:

   ```
   git clone https://github.com/ymynameisy/TASK1.git
   cd TASK1/Restaurant_Management_System
   ```

2. Create a virtual environment and install the packages:

   ```
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```

   On macOS or Linux, activate it with `source venv/bin/activate`.

3. Run `database/rms.sql` in MySQL Workbench (or the `mysql` command line) to create the database.

4. Create a file called `config.py` in the project folder with your MySQL login:

   ```python
   DB_CONFIG = {
       "host": "localhost",
       "port": 3306,
       "user": "root",
       "password": "your MySQL password",
       "database": "RMS",
   }

   SECRET_KEY = "change-me"
   ```

   This file is in `.gitignore`, so your password stays on your computer.

5. Start the app:

   ```
   python app.py
   ```

   Then open http://127.0.0.1:5001.

## Project structure

```
Restaurant_Management_System/
├── app.py              routes and SQL queries
├── db.py               MySQL connection helpers
├── config.py           your database login (not in the repo)
├── database/rms.sql    tables and sample data
├── templates/          HTML pages
├── static/style.css    styling
├── static/order.js     cart on the Take order page
└── requirements.txt
```

## Notes

- There is no login yet, so run it only on your own computer or a network you trust.
- Menu items that appear in past orders can't be deleted because of the foreign key. Mark them sold out instead.
