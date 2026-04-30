# PrestaShop 1.6 Legacy Migration Rescue Kit

Automated migration toolkit designed to safely upgrade legacy PrestaShop 1.6.1.x stores to modern PrestaShop 8.x using a controlled ETL (Extract → Transform → Load) approach.

---

## 🎯 Purpose

This project exists to solve real-world migration problems:

- outdated PrestaShop 1.6 installations
- incompatible modules and themes
- risk of SEO loss during migration
- lack of reliable upgrade paths

Instead of a direct upgrade, this toolkit performs a structured data migration.

---

## ⚙️ Migration Strategy (ETL)

1. **Extract**
   - read legacy database (1.6)
   - export products, categories, customers, orders

2. **Transform**
   - normalize data
   - map legacy schema to PrestaShop 8 structure
   - clean inconsistencies

3. **Load**
   - insert into PrestaShop 8 database
   - rebuild relations and indexes

---

## 🚀 Supported Versions

- Source: PrestaShop 1.6.1.x
- Target: PrestaShop 8.x

Tested on:
- 1.6.1.24 → 8.1

---

## 📦 Scope

- Products
- Categories
- Customers
- Orders
- Addresses
- Attributes & combinations
- CMS pages
- SEO (URLs, meta)

---

## 🧠 Key Principles

- ZERO data loss
- ZERO SEO regression
- reproducible migration (script-based)
- no direct core upgrades
- full control over data transformation

---

## 🧰 Tech Stack

- PHP (CLI scripts)
- MySQL
- Docker (local environments)

---

## 📁 Project Structure
