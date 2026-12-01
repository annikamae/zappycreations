# ZappyRentalCo.

ZappyRentalCo. is a CMSC 3 final-project prototype for a local Davao City business (ZappyCreations) that rents formal and couture gowns. The project consists of two main interfaces: a customer storefront for browsing and a management dashboard for administrators.

> **Project status:** Front-end prototype. The site currently uses sample product, price, and availability data; it is not connected to a live backend, booking service, or payment provider.

## Interfaces

### 1. Customer Storefront (`main.html`)
A responsive, mobile-first website designed for customers to explore the gown collection and simulate the rental process.
- **Responsive Catalog:** Featured gowns and collections with sample photos and rental prices.
- **Product Details:** Detailed views for each item (color, material, size, description).
- **Rental Workflow:** Interactive date selection and cost breakdown.
- **Customer Features:** Wishlist (session-based), profile management, and notification simulations.
- **Multi-language Support:** English, Filipino, Cebuano, Ilocano, and Hiligaynon.
- **Support Tools:** Automated chat prototype and comprehensive help/support panels.

### 2. Admin Dashboard (`admin.html`)
A management interface for business owners to oversee inventory, reservations, and customer interactions.
- **Dashboard Overview:** Real-time stats on rentals, revenue, and upcoming tasks.
- **Inventory Management:** Tools to add, edit, or remove gowns and track their maintenance status.
- **Reservation Tracking:** Manage the lifecycle of a rental from pending to returned.
- **Business Settings:** Configuration for store details, rental rules, and pricing.
- **Support Management:** View and respond to customer reviews and inquiries.
- **Security:** Demo authentication and administrative controls.

## Project structure

```text
cmsc3/
├── main.html           # Customer storefront interface
├── admin.html          # Admin management dashboard
├── stylesheet/
│   ├── main.css        # Styles for the customer storefront
│   └── admin.css       # Styles for the admin dashboard
├── images/             # Product and interface images for the storefront
└── admin-images/       # Interface icons and assets for the admin dashboard
```

## How to run locally

This prototype uses plain HTML, CSS, and JavaScript and does not require a package manager or build step.

1. Download or clone this repository.
2. **For Customers:** Open `main.html` in a modern web browser.
3. **For Admin:** Open `admin.html` in a modern web browser.
   - *Login credentials:* `admin` / `admin123`

## Current prototype limitations

- **Data Persistence:** Uses browser `localStorage`. Changes are local to the device and browser used.
- **Simulation:** Confirmation of rentals only shows browser alerts; it does not process real payments or create persistent database entries.
- **Chat:** Hard-coded replies; no real-time connection to support staff.
- **Availability:** Sample date data; not connected to a live inventory system.

## Cross-Interface Synchronization

The customer storefront (`main.html`) and admin dashboard (`admin.html`) share data through a common `localStorage` namespace (`zadmin-db`), so actions taken by a customer appear immediately in the admin views:

- **Rentals sync:** When a customer confirms a rental in the storefront, a reservation record is written to `zadmin-db` under the `reservations` array. It appears in the admin Dashboard stats, Reservations list, Calendar & Maintenance, Billings & Payments, Customers, and Notifications views.
- **Cross-tab updates:** The admin listens for `storage` events, so opening both interfaces in separate tabs keeps them in sync automatically.
- **Reservation lifecycle:** Admin-side reservations follow the status flow `pending → confirmed → approved → ready → rented → returned`, which drives inventory availability derived from reservations and maintenance records.
- **Shared credentials:** Admin login is `admin` / `admin123` (demo authentication via `sessionStorage`).

## Built with

- HTML5, CSS3, and JavaScript (ES6+)
- [Albert Sans](https://fonts.google.com/specimen/Albert+Sans) via Google Fonts

Created as a CMSC 3 final project submitted by Pasaje and Patron of UPMin 1-BSCS.
