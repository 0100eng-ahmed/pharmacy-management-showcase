# Pharmacy Management System V3

A professional showcase of a pharmacy operations platform built around a **Windows Desktop Point of Sale (POS)** and a companion **Android Owner App**. The system combines daily sales and inventory workflows with cloud-connected business monitoring.

> **Showcase repository:** this repository contains project documentation and selected product screenshots only. It intentionally does not publish the application's source code, database files, Firebase configuration, credentials, or deployment secrets.

## Product overview

The platform is delivered as two separate applications with distinct responsibilities:

### 1. Windows Desktop — Point of Sale

The desktop application is designed for the pharmacy counter. Staff can search the medicine catalogue, add items to the current basket, review the sale, apply eligible discounts, and choose a payment method. A dedicated review and confirmation step helps prevent an invoice from being finalized before the user confirms it.

### 2. Inventory and expiry management

The inventory workspace brings stock information into one place. It presents medicine and batch details such as available quantity, unit cost, expiry date, and sale eligibility. Expired and near-expiry batches are highlighted so they can be identified during routine stock checks. The interface also provides a workflow for adding a medicine to the catalogue.

### 3. Android Owner App

The companion Android app is focused on owner oversight rather than cashier operations. Its dashboard presents key business indicators, including daily and monthly sales, returns, net monthly profit, open and overdue receivables, and sales analytics. The owner can review trends and the most requested products from a phone without using the desktop POS.

## Core capabilities

- **Point of sale:** medicine lookup, basket management, discounts, payment selection, and sale review before confirmation.
- **Inventory control:** medicine catalogue, stock quantities, batch details, and cost information.
- **Expiry monitoring:** expiry-date visibility with indicators for expired and near-expiry stock.
- **Owner dashboard:** sales, returns, net profit, receivables, and business performance summaries.
- **Analytics:** visual sales trends and product-demand insights in the owner experience.
- **Offline-first desktop workflow:** core desktop operations use local persistence rather than depending on a constant internet connection.
- **Cloud-connected monitoring:** selected business information is synchronized through Firebase for the separate owner app.

## Screenshots

The screenshots below show selected interfaces from V3. Account and workspace identifiers have been obscured for public display.

### Desktop point of sale

![Desktop point-of-sale screen](screenshots/desktop-pos.webp)

### Inventory and expiry management

![Inventory and expiry management screen](screenshots/desktop-inventory-expiry.webp)

### Android owner dashboard

![Android owner dashboard](screenshots/android-owner-dashboard.webp)

## Architecture overview

The platform uses a local-first desktop workflow with a separate cloud-connected owner experience:

~~~mermaid
flowchart LR
    Staff[Pharmacy staff] --> POS[Windows Desktop POS<br/>Electron]
    POS --> LocalDB[(Local SQLite database)]
    LocalDB --> Sync[Cloud synchronization]
    Sync --> Firebase[Firebase Authentication<br/>and Cloud Firestore]
    Firebase --> Owner[Android Owner App<br/>Capacitor]
    Owner --> OwnerView[Remote business dashboard]
~~~

- The **desktop POS** uses a local SQLite database for operational data and can continue its core workflow without relying on a constant internet connection.
- **Firebase Authentication and Cloud Firestore** provide the cloud layer used by the connected owner experience.
- The **Android Owner App** consumes synchronized business information and presents it in a mobile dashboard. It is separate from the desktop cashier workflow and is intended for read-only monitoring.

## Technology stack

| Area | Technologies |
|---|---|
| User interface | React 19, TypeScript, Tailwind CSS 4 |
| Desktop application | Electron 45, Node.js, SQLite (node:sqlite) |
| Android application | Capacitor 8, Android |
| Cloud services | Firebase Authentication, Cloud Firestore |
| Backend/runtime services | Node.js, Express |
| Charts and interaction | Recharts, Motion, Lucide |
| Build tooling | Vite |

## Engineering highlights

- **Offline-first operation:** core desktop workflows use local persistence instead of requiring every action to round-trip to a cloud service.
- **Separation of responsibilities:** the desktop application handles pharmacy operations, while the Android app focuses on owner-level monitoring.
- **Persistent local data:** the desktop application is designed to keep its SQLite database outside the installed application bundle so normal application updates do not replace operational data.
- **Safer sale completion:** the POS includes a review and confirmation step before a sale is finalized.
- **Operational visibility:** stock expiry indicators and business analytics help surface information that needs attention.

## Repository scope and privacy

This public repository is intentionally a **product presentation**, not a source-code distribution. It contains documentation and approved showcase screenshots only. It excludes application source code, Firebase project configuration, authentication secrets, signing keys, local databases, and internal deployment instructions.

For questions about the product or a technical walkthrough, please use the contact details on the repository owner's GitHub profile.

---

**Project:** Pharmacy Management System V3  
**Platforms:** Windows Desktop and Android  
**Focus:** Point of Sale · Inventory · Expiry Tracking · Owner Analytics · Cloud Synchronization
