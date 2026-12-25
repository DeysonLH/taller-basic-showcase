# Taller Basic

An offline desktop system for car repair shops. It follows each work order from arrival to delivery and keeps the shop's records on its own computer.

[Versión en español](README.es.md)

> This is a commercial product in development, so the source code is private. This page shows what it does and how it is built.

![Dashboard](screenshots/dashboard.png)

## What it does

- **Work orders** that move through fixed stages, with a history of every change.
- **Customers and vehicles,** with the full service history of each plate.
- **PDF orders** with the shop's logo, and a ready-to-send WhatsApp message.
- **Daily closing** and reports by date, status, technician and service.
- **Automatic backups** at startup, every hour and on exit.

| Work orders | Reports |
|---|---|
| ![Orders](screenshots/orders.png) | ![Reports](screenshots/reports.png) |

## How it is built

| Part | Decision |
|---|---|
| App | Tauri 2 with a Rust core and a React + TypeScript interface |
| Data | Local SQLite. Order numbering, items and history are saved in one transaction |
| Prices | Stored in cents, and past orders keep the price they were created with |
| Security | Passwords hashed with Argon2, roles, and CSV exports protected against formula injection |

## Status

Version 0.3.2, in development and not ready for real customer data. The PDF orders are not tax receipts. The screenshots come from demo mode, with fictional data.

---
© 2026 Deyson Loroña. Published for portfolio review. All rights reserved: no permission is granted to copy, sell or redistribute this work.
