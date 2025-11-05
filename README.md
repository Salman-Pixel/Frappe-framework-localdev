# 🧭 Frappe Framework – Local Development Setup Guide (macOS / Linux / WSL)

A complete developer setup guide for the **Frappe Framework** — including MariaDB, Redis, Node.js, and Bench configuration.
This guide helps you rebuild a working Frappe environment from scratch anytime in the future.

---

## 📋 Overview

**Frappe** is a full-stack, Python-based web framework that powers **ERPNext** and many other apps.
It includes an integrated backend, database ORM, real-time socket communication, and a low-code web UI builder.

This README walks you through:

* Installing all dependencies
* Setting up Frappe Bench
* Creating sites & apps
* Enabling developer mode
* Managing and troubleshooting services
* Optional cleanup commands

---

## ⚙️ System Requirements

| Component | Version / Notes          |
| --------- | ------------------------ |
| macOS     | 12.0 or newer            |
| Python    | 3.10+ (3.11 recommended) |
| Node.js   | 18.x or 20.x             |
| Redis     | 7.x or newer             |
| MariaDB   | 10.6+ (12.x verified)    |
| Yarn      | Latest                   |
| Git       | Latest                   |
| Bench CLI | Latest stable            |

---

## 🧱 1. Install System Dependencies

### macOS (via Homebrew)

```bash
brew update
brew install git redis mariadb@12 node
brew services start mariadb
brew services start redis
```

### Linux (Ubuntu / WSL)

```bash
sudo apt update
sudo apt install git python3-dev python3-pip python3-venv redis-server mariadb-server curl -y
```

---

## 🧩 2. Secure and Configure MariaDB

```bash
sudo mysql_secure_installation
```

Choose “Yes” for all prompts, then edit the configuration:

```bash
sudo nano /usr/local/etc/my.cnf.d/server.cnf
```

(or `/etc/mysql/mariadb.conf.d/50-server.cnf` on Linux)

Add inside `[mysqld]`:

```
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
```

Restart MariaDB:

```bash
brew services restart mariadb   # macOS
sudo service mysql restart      # Linux
```

---

## 🔑 3. Create Database User

```bash
sudo mariadb
```

Inside the shell:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'RootReset123';
CREATE USER 'frappe'@'localhost' IDENTIFIED BY 'FrappeDevPass';
GRANT ALL PRIVILEGES ON *.* TO 'frappe'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;
```

---

## 🧰 4. Install Bench CLI

```bash
pip3 install frappe-bench
```

Confirm:

```bash
bench --version
```

---

## 🏗️ 5. Create a New Bench (Dev Environment)

```bash
bench init frappe-bench --frappe-branch version-15
cd frappe-bench
```

This sets up:

```
~/frappe-bench/
├── apps/
├── sites/
├── env/
└── logs/
```

---

## 🌐 6. Create Your First Site

```bash
bench new-site fresh.localhost
```

Enter:

* MySQL root password: `RootReset123`
* Administrator password: any secure password (e.g. `Admin123!`)

Make it active:

```bash
bench use fresh.localhost
```

Start Frappe:

```bash
bench start
```

Visit:
👉 [http://127.0.0.1:8001](http://127.0.0.1:8001)

Login as:

```
Administrator
Admin123!
```

---

## 🧩 7. (Optional) Install ERPNext

```bash
bench get-app erpnext --branch version-15
bench --site fresh.localhost install-app erpnext
bench build
bench restart
```

---

## 💡 8. Enable Developer Mode

```bash
bench --site fresh.localhost set-config developer_mode 1
bench --site fresh.localhost clear-cache
bench restart
```

Verify:

```bash
cat sites/fresh.localhost/site_config.json
```

Should show `"developer_mode": 1`

---

## 🧠 9. Create a Custom App

```bash
bench new-app my_custom_app
bench --site fresh.localhost install-app my_custom_app
bench restart
```

Open codebase in VS Code:

```bash
cd ~/frappe-bench
code .
```

---

## 🧩 10. Create Modules & DocTypes

**From Desk UI:**

1. Search → “Module Def” → New → create your module (e.g. `Investor Facilitation`)
2. Search → “DocType” → New → assign it to your module
3. Add fields (Data, Select, Link, Currency, etc.)
4. Save and reload

**Example:**

* DocType: `Investor`

  * Fields: Investor Name, Email, Phone, Country
* DocType: `Investment Opportunity`

  * Fields: Opportunity Name, Amount, Stage (Select), Investor (Link → Investor)

This creates SQL tables like `tabInvestor` and `tabInvestment Opportunity` automatically.

---

## ⚡ 11. Live Development Commands

| Purpose                    | Command                                         |
| -------------------------- | ----------------------------------------------- |
| Start Bench                | `bench start`                                   |
| Build assets               | `bench build`                                   |
| Watch & auto-reload JS/CSS | `bench watch`                                   |
| Migrate schema             | `bench migrate`                                 |
| Restart background workers | `bench restart`                                 |
| Enable scheduler           | `bench --site fresh.localhost enable-scheduler` |
| Backup your site           | `bench --site fresh.localhost backup`           |

---

## 🧯 12. Common Fixes

| Issue                     | Fix                                      |
| ------------------------- | ---------------------------------------- |
| Port in use               | `bench stop && bench start`              |
| MariaDB permission denied | Verify `RootReset123` or `FrappeDevPass` |
| Redis conflict            | `pkill -f redis-server && bench start`   |
| “Site does not exist”     | `bench use sitename.localhost`           |
| Bench crashed             | `bench restart`                          |

---

## 🔁 13. Auto-Start on macOS Login (Optional)

Create script:

```bash
nano ~/start-frappe.sh
```

Paste:

```bash
#!/bin/bash
/usr/local/bin/mariadbd-safe --user=$(whoami) --datadir=/usr/local/var/mysql &
sleep 5
cd ~/frappe-bench || exit
bench start
```

Make executable:

```bash
chmod +x ~/start-frappe.sh
```

Add it to **System Settings → Login Items**.

---

## 💾 14. Backup & Restore

**Backup:**

```bash
bench --site fresh.localhost backup
```

**Restore:**

```bash
bench --site newsite.localhost restore path/to/backup.sql.gz
```

---

## 🧹 15. Cleanup / Uninstall

```bash
pkill -f "bench start" || true
brew services stop mariadb redis
brew uninstall mariadb redis node
pip3 uninstall frappe-bench bench -y
rm -rf ~/frappe-bench ~/start-frappe.sh /usr/local/var/mysql /usr/local/var/db/redis
```

---

## 📘 Resources

* [Frappe Framework Documentation](https://frappeframework.com/docs)
* [ERPNext Docs](https://docs.erpnext.com)
* [Bench CLI Reference](https://frappeframework.com/docs/user/en/bench)
* [Frappe Forum](https://discuss.frappe.io)
* [GitHub – frappe/bench](https://github.com/frappe/bench)

---
