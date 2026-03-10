# Grocery & Spice POS System - Project Requirements & Roadmap

## 1. Project Overview
A lightweight, offline-first Web-based POS system designed for a retail and wholesale grocery/spice business. The system handles inventory, multi-tier pricing, vendor management, and basic accounting.

---

## 2. Business Requirements (The "What")

### A. Inventory Management
* **Dual Pricing:** Every product must have a 'Retail Price' and a 'Wholesale Price'.
* **Unit Management:** Support for different units (kg, g, packets, bottles).
* **Stock Tracking:** Real-time stock levels with "Low Stock" alerts.
* **Import Tracking:** Ability to log imported items with landing costs (Product price + Shipping + Tax).

### B. Sales & Billing (POS Terminal)
* **Cart System:** Add items via search or barcode.
* **Switchable Pricing:** Toggle between Retail and Wholesale mode per bill.
* **Discounts:** Apply line-item discounts or total bill discounts.
* **Payment Methods:** Cash, Card, or 'Credit' (for regular wholesale customers).
* **Invoicing:** Generate a clean HTML/PDF receipt.

### C. Supplier & Vendor Management
* **Local Vendors:** Track purchases from local suppliers.
* **Import Log:** Record supplier details from overseas.
* **Payments:** Track pending balances to be paid to vendors.

### D. Reporting
* **Daily Sales:** Total revenue and profit.
* **Stock Report:** Current value of inventory.
* **Credit Report:** List of customers who owe money.

---

## 3. Technical Requirements (The "How")

### A. Tech Stack
* **Frontend:** HTML5, Tailwind CSS (via CDN or CLI).
* **Logic:** Vanilla JavaScript (ES6+).
* **Database:** **Dexie.js** (Wrapper for IndexedDB) - *This ensures data stays in the browser even without internet.*
* **Icons:** Heroicons or Lucide-dev.

### B. Database Schema (Dexie.js Structure)
```javascript
const db = new Dexie('ShopDatabase');
db.version(1).stores({
  products: '++id, name, category, sku, stock',
  sales: '++id, date, total, type', // type: retail/wholesale
  vendors: '++id, name, contact',
  purchases: '++id, productId, vendorId, date',
  customers: '++id, name, phone, balance'
});