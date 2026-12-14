# Junk Dog Industries (JDIndustries)

An early plain **PHP/MySQL** e-commerce website: a product catalog with categories, user accounts, product requests, comments, and an admin control panel.

## What's included

- **Storefront** — home page with site logo/settings, a Bootstrap carousel, published products, and a sidebar login panel.
- **Product pages** — `item.php` shows a single product, with a comments section (`include/comment_process.php`).
- **User accounts** — registration, login, profile, edit profile, and logout (`register.php`, `profile.php`, `edite_profile.php`, `logout.php`).
- **Product requests** — `request.php` lets users submit requests, with uploaded files stored under `request_file/`.
- **About & contact** pages.
- **Admin control panel** (`admin_cp/`) — add/edit products, manage categories, users, comments, orders, and site settings.
- **Database** — MySQL schema in `junkdogindustries.sql`; connection settings in `include/connect.php` (edit with your own values and never commit real credentials).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP |
| Frontend | HTML, Bootstrap, JavaScript |
| Database | MySQL (`junkdogindustries.sql`) |

## Getting started

### Requirements

- PHP with MySQL support
- MySQL
- A web server (Apache/XAMPP or PHP's built-in server)

### Installation

```bash
git clone https://github.com/mohamedelfert/junkdogindustries.git
cd junkdogindustries
```

1. Create a MySQL database and import `junkdogindustries.sql`.
2. Set your database credentials in `include/connect.php`.
3. Serve the project root:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000` for the storefront and `http://localhost:8000/admin_cp` for the admin panel.
