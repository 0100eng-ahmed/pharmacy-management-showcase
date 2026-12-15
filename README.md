# Pharmacy Management System

A modern, Arabic-first pharmacy management solution designed around a fast Windows point-of-sale experience and a companion Android app for pharmacy owners.

This repository is a **public project showcase**. It presents the product, selected screenshots, core capabilities, and technology stack. The application source code and private configuration are intentionally not included.

## Product overview

The system is built around two connected applications:

- **Desktop POS (Windows):** the primary workspace for day-to-day pharmacy operations, including sales and inventory workflows.
- **Owner App (Android):** a read-only companion that gives the owner access to business snapshots and key performance information away from the desktop.

The desktop application is designed to keep its primary data locally available, while cloud synchronization makes selected information available to the companion app.

## Key capabilities

- **Point of Sale:** a desktop workflow for recording and managing pharmacy sales.
- **Inventory management:** view and manage medicine and product stock.
- **Business overview:** review sales, stock, and other operational indicators.
- **Visual analytics:** dashboard cards and charts make business activity easier to understand.
- **Offline-first desktop workflow:** local SQLite storage keeps the core desktop data close to the application.
- **Owner companion:** access selected business information from Android.
- **Arabic RTL interface:** an interface designed for Arabic users and right-to-left reading.

## Screenshots

### Desktop — Inventory and operations

![Desktop inventory and operations screen](assets/desktop-inventory.png)

### Desktop — Analytics dashboard

![Desktop analytics dashboard](assets/desktop-analytics.png)

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Desktop application | Electron, Vite |
| Local database | SQLite |
| Android companion | Capacitor, Android |
| Cloud services | Firebase Authentication, Cloud Firestore |
| Charts and analytics | Recharts |
| UI and styling | Tailwind CSS, Motion |

## High-level architecture

```text
Windows Desktop POS
       |
       | Local-first application data
       v
    SQLite
       |
       | Selected cloud-synced information
       v
 Firebase / Firestore
       |
       v
 Android Owner App
 (read-only business views)
```

## Project highlights

This project brings together desktop application development, local data management, mobile application packaging, cloud synchronization, and business-oriented dashboard design in one cohesive product.

It demonstrates practical experience with:

- Building a cross-platform product with separate desktop and mobile experiences.
- Designing an offline-first desktop workflow backed by a local database.
- Connecting a desktop application to cloud services.
- Presenting operational data through clear dashboards and charts.
- Building an Arabic, right-to-left user interface.

## Repository scope

This is a presentation repository, not the application source repository. It contains curated documentation and screenshots only. Source code, credentials, database files, security rules, and deployment configuration are deliberately excluded.

---

**Project:** Pharmacy Management System  
**Platforms:** Windows Desktop and Android  
**Focus:** Pharmacy POS, inventory, business visibility, and owner access
