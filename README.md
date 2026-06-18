# 💰 Finance Tracker

A full-stack personal finance management web application built with **PHP**, **MySQL**, and **Vanilla CSS** — running on XAMPP.

---

## ✨ Features

- **Authentication** — Secure sign-up and sign-in with PHP sessions
- **Dashboard** — Overview of current balance, total income, total expenses, and recent transactions
- **Transaction Tracking** — Record and categorize income & expense transactions
- **Smart Budgeting** — Set budget limits per category and track spending progress
- **Charts & Insights** — Income vs. Expenses line chart and Budget Progress doughnut chart (Chart.js)
- **Settings** — Manage user account preferences

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3 (Vanilla), JavaScript |
| Backend | PHP 8+ |
| Database | MySQL (via PDO) |
| Charts | Chart.js (CDN) |
| Icons | Font Awesome 6 |
| Fonts | Google Fonts — Poppins |
| Server | XAMPP (Apache + MySQL) |

---

## 📂 Project Structure

```
finance_project/
├── index.html              # Landing page
├── signup.html / signup.php    # User registration
├── signin.html / signin.php    # User login
├── auth.php / auth.css         # Auth helpers & styles
├── dashboard.php / dashboard.css   # Main dashboard
├── transactions.php / transactions.css  # Transaction management
├── budgeting.php / budgeting.css        # Budget management
├── budgeting_api.php           # Budget AJAX API
├── settings.html / settings.php / settings.js / settings.css  # User settings
├── logout.php              # Session destroy
├── db_config.php           # Database connection (⚠️ not committed)
├── style.css               # Global styles
└── Web_finance.sql         # Database schema & seed data
```

---

## 🚀 Getting Started

### Prerequisites

- [XAMPP](https://www.apachefriends.org/) (Apache + MySQL)
- PHP 8.0 or higher

### Installation

1. **Clone the repository** into your XAMPP `htdocs` folder:
   ```bash
   git clone https://github.com/<your-username>/finance_project.git
   ```
   Or place the project folder at `C:\xampp\htdocs\finance_project\`

2. **Import the database:**
   - Start XAMPP and open [phpMyAdmin](http://localhost/phpmyadmin)
   - Create a new database named `finance`
   - Import `Web_finance.sql`

3. **Configure the database connection:**
   - Create `db_config.php` in the project root (see template below)

4. **Run the app:**
   - Start Apache and MySQL in XAMPP Control Panel
   - Open [http://localhost/finance_project](http://localhost/finance_project)

### `db_config.php` Template

```php
<?php
$host     = "localhost";
$dbname   = "finance";
$user     = "root";
$password = "your_password_here";

try {
    $conn = new PDO("mysql:host=$host;dbname=$dbname", $user, $password);
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    http_response_code(500);
    echo json_encode(['error' => 'DB connection failed: ' . $e->getMessage()]);
    exit;
}
?>
```

---

## 🗄️ Database Schema

The `Web_finance.sql` file includes the full schema with tables for:
- `users` — User accounts
- `accounts` — Bank/wallet accounts with balances
- `transactions` — Income and expense records
- `budgets` — Category-wise budget limits

---

## ⚠️ Security Notes

- `db_config.php` is listed in `.gitignore` and **never committed** — always configure it locally
- Passwords are hashed before storage
- All DB queries use **PDO prepared statements** to prevent SQL injection
- User input is sanitized with `htmlspecialchars()` before rendering

---

## 📄 License

This project is for educational purposes.
