<div align="center">


# Real-Time Food Ordering System

A blazing-fast, fully real-time food ordering platform — from table to kitchen in milliseconds.

[![SvelteKit](https://img.shields.io/badge/SvelteKit-FF3E00?style=for-the-badge)](https://kit.svelte.dev)
[![PocketBase](https://img.shields.io/badge/PocketBase-B8DBE4?style=for-the-badge)](https://pocketbase.io)
[![Bun](https://img.shields.io/badge/Bun-000000?style=for-the-badge)](https://bun.sh)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge)](https://nginx.org)
![VPS](https://img.shields.io/badge/Deployed-VPS-0052CC?style=for-the-badge)



· [Proposal](https://github.com/user-attachments/files/25924644/Proposal.pdf) · [Staff Guide](https://github.com/user-attachments/files/25924709/Staff.Guide_.pdf)

</div>

---

## Overview

A production-grade, real-time food ordering system built entirely in-house — from UI design to backend deployment. Designed for restaurants that need instant updates across all touchpoints: customer orders, kitchen displays, and admin dashboards — all synchronized live via WebSockets.

---

## Features

| Feature | Description |
|---|---|
| Real-Time Everything | Most core functionalities powered by WebSocket connections for instant sync across all clients |
| Multi-Language Support | Japanese language support with live in-app switching — no page reload required |
| Real-Time Search | Instant search results that update as you type, powered by live queries |
| View Transitions | Smooth native view transitions for a polished, app-like experience |
| Billing & Receipts | Full billing workflow with print-ready receipt generation |
| Dynamic Menu Management | Admins can add, edit, or remove categories and menu items — reflected live for all users |
| Income Analytics | Real-time order monitoring with revenue tracking and formatted graphs |
| Admin Dashboard | Centralized control panel for managing orders, menus, and insights |

---

## Screenshots

### Customer Ordering Interface
|  |  |
|--|--|
| <img width="500" src="https://github.com/user-attachments/assets/1be35fcd-0abc-4dc8-a846-18d5c086b1a5" /> | <img width="500" src="https://github.com/user-attachments/assets/9d631376-7881-4228-8029-1fe6eaa5b5a5" /> |
| <img width="500" src="https://github.com/user-attachments/assets/b4ae7761-a168-41df-8bf3-8c2e21b620f2" /> | <img width="500" src="https://github.com/user-attachments/assets/e1d61f72-6457-4188-9e30-935afce71e41" /> |
| <img width="500" src="https://github.com/user-attachments/assets/0fbf3273-1318-4b3d-84fc-1d0195ec121e" /> | <img width="500" src="https://github.com/user-attachments/assets/e495aa5c-851f-4929-a45e-a43ad4c2d56c" /> |
## Tech Stack

### Frontend

- **Svelte / SvelteKit** — Component framework with native view transitions
- **WebSockets** — Real-time two-way communication for live updates
- **i18n** — Multi-language support (English / Japanese) with runtime switching

### Backend

- **PocketBase** — Backend-as-a-service with built-in real-time subscriptions, authentication, and file storage

### Infrastructure

- **Bun** — JavaScript runtime for serving the SvelteKit app
- **Nginx** — Reverse proxy handling routing and SSL termination
- **VPS** — Self-hosted on a Virtual Private Server
