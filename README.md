# Pharmacy Management System

A pharmacy management product built as **two separate applications** for two different roles: a Windows Desktop POS for daily pharmacy operations and an independent Android Owner App for remote business monitoring.

> **Showcase repository:** This repository presents the product and its capabilities. It does not contain the application's source code or private configuration.

## Product overview

The product is delivered as two distinct applications:

### 1. Windows Desktop POS

The primary application used inside the pharmacy for daily work.

- Point-of-sale and sales management.
- Medicine and product inventory workflows.
- Local-first operation using an on-device SQLite database.
- Desktop interface packaged with Electron.

### 2. Android Owner App

A **standalone mobile application**, separate from the Windows POS. It is intended for the pharmacy owner and provides read-only access to selected business information and dashboard snapshots.

- Independent Android application.
- Owner-focused business overview and performance snapshots.
- Receives selected data synchronized from the Desktop POS through Firebase / Cloud Firestore.
- Does not act as the desktop POS or replace its operational workflows.

## How the two apps work together

The applications are separate products with different responsibilities. The Windows Desktop POS remains the operational system and stores its primary data locally. Selected information is synchronized to Firebase / Cloud Firestore so the standalone Android Owner App can display it.

```text
Windows Desktop POS                 Standalone Android Owner App
(Pharmacy operations)               (Owner visibility / read-only)
         |                                      ^
         | Selected business data              |
         v                                      |
              Firebase / Cloud Firestore
```

## Core capabilities

- Sales and point-of-sale workflows.
- Inventory and medicine stock management.
- Business dashboards and visual analytics.
- Local-first desktop data storage.
- Separate owner-facing Android experience.
- Cloud synchronization of selected business snapshots.
- Arabic, right-to-left user experience.

## Technology overview

| Component | Technologies |
|---|---|
| Windows Desktop POS | Electron, React, TypeScript |
| Desktop local storage | SQLite |
| Android Owner App | Android, Capacitor |
| Cloud synchronization | Firebase Authentication, Cloud Firestore |
| Build tooling and UI | Vite, Tailwind CSS, Recharts, Motion |

## Project highlights

This project demonstrates:

- Building and maintaining two separate applications with distinct user roles.
- Developing a Windows desktop POS with local-first data storage.
- Developing an independent Android application for owner access.
- Synchronizing selected business data through cloud services.
- Designing business dashboards and Arabic RTL user interfaces.

## Screenshots

Current, verified screenshots of **both the latest Windows Desktop POS and the standalone Android Owner App** will be added here. Older screenshots have intentionally been removed because they do not represent the current separated-app release.

## Repository scope

This is a curated presentation repository. It contains project documentation and approved showcase media only. It intentionally excludes source code, credentials, database files, Firebase security rules, and private deployment configuration.

---

**Platforms:** Windows Desktop POS + standalone Android Owner App  
**Product focus:** Pharmacy operations, inventory, sales, and owner business visibility
