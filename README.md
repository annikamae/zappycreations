# ZappyRentalCo.

ZappyRentalCo. is a CMSC 3 final-project prototype for a local Davao City business (ZappyCreations) that rents formal and couture gowns. The website is designed to make browsing rental pieces and exploring the rental process easier for customers. 

> **Project status:** Front-end prototype. The site currently uses sample product, price, and availability data; it is not connected to a booking service or payment provider.

## What the website includes

- **Responsive storefront:** A mobile-first layout with a promotional banner, navigation, product catalog, and footer.
- **Featured gowns:** Product cards with sample photos, descriptions, rental prices in Philippine pesos, and rental counts.
- **Collections view:** Collection sections to browse additional pieces. The entries in these sections are placeholders.
- **Product details:** Selecting a product opens its details, including color, material, size, and a longer description.
- **Rental preview:** A rental dialog displays a calendar, sample unavailable dates, a selectable date, and a cost breakdown.
- **Wishlist interaction:** The wishlist button toggles its saved appearance for the current page view.
- **Help and support:** Desktop and mobile support panels include prototype FAQs and the business's public contact details.
- **Language preference:** English, Filipino, Cebuano, Ilocano, and Hiligaynon preferences can be selected and saved in the current browser. Dynamic elements like dates, button labels, and costume subtitles are translated.
- **Notifications:** A responsive notification panel provides an empty state until account and booking updates are connected.
- **Automated support chat:** Suggested prompts and common questions receive hard-coded replies; no AI or admin notification is used.
- **Business information:** The footer presents contact and social links, location details, and payment-method logos.

## Current prototype limitations

- Product, rental, and availability information is hard-coded in the page. Calendar availability is sample data, including October 2026 dates, and does not reflect live inventory.
- Confirming a rental only shows a browser alert. It does not create a booking or add an item to a persistent cart.
- Search and filter controls and the profile control are presentation-only. Notifications do not yet receive live account or booking updates.
- Multi-language support (English, Filipino, Cebuano, Ilocano, Hiligaynon) saves a preference and translates static and dynamic page content.
- Wishlist changes are not saved after leaving or refreshing the page.
- Chat replies to a small set of common questions using fixed responses. Unknown or owner-specific questions direct customers to public business contact details; the chat does not send messages to an admin or connect to a support service.
- Payment logos are informational only; there is no payment processing.
- Some collection cards have placeholder content and images.

## Recommended development to-do list

### Core rental workflow

- [ ] Replace sample catalog and collection entries with complete product information and images.
- [ ] Add a backend and database for products, customers, rental requests, and booking status.
- [ ] Make availability inventory-aware and prevent overlapping bookings for the same item.
- [ ] Build a cart and checkout flow with rental dates, pickup/return instructions, and an order summary.
- [ ] Add booking confirmation and rental-status updates for both customers and the business.
- [ ] Integrate a payment provider only after confirming the business's payment and refund policies.

### Customer and business tools

- [ ] Implement working product search and filters (such as size, color, price, and availability).
- [ ] Add customer accounts or a secure guest-booking flow, plus persistent wishlists and rental history.
- [ ] Create an admin area to manage products, prices, availability, bookings, and customer inquiries.
- [ ] Connect the chat interface to real support workflows or replace it with clear contact options.
- [ ] Add input validation, privacy and terms pages, and appropriate handling of customer data.

### Quality and launch readiness

- [ ] Test the site on common mobile and desktop screen sizes and browsers.
- [ ] Improve accessibility, including keyboard navigation, focus states, and clear status announcements.
- [ ] Add automated tests for catalog, date selection, booking, and checkout behavior.
- [ ] Review all product details, rental policies, contact information, and links with the business before launch.
- [ ] Deploy the site and document how to update content and maintain the service.

## Run locally

This prototype uses plain HTML, CSS, and JavaScript and does not require a package manager or build step.

1. Download or clone this repository.
2. Open `main.html` in a modern web browser.

The stylesheet and images are loaded using relative paths, so keep the `stylesheet/` and `images/` folders alongside `main.html`.

## Project structure

```text
cmsc3/
├── main.html
├── stylesheet/
│   └── main.css
└── images/
    ├── product and brand images
    ├── interface icons
    └── payment and social logos
```

## Built with

- HTML
- CSS
- JavaScript
- [Albert Sans](https://fonts.google.com/specimen/Albert+Sans) via Google Fonts

Created as a CMSC 3 final project submitted by Pasaje and Patron of UPMin 1-BSCS.
