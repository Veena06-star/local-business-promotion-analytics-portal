# LocalPulse — Local Business Promotion & Market Analytics Portal

## Overview
**LocalPulse** is a browser-based web application developed for Project-Based Learning (PBL) that connects neighborhood customers with hyper-local deals while equipping small business owners with real-time market analytics. Designed as a standalone, zero-backend prototype (`index.html`), the portal bridges local discovery and vendor promotion management—allowing customers to claim digital vouchers by locality and enabling merchants to launch offers and track engagement metrics instantaneously.

---

## Key Features
- **Locality & Category Filtering:** Browse active neighborhood deals filtered by specific localities (including Bannerughatta Road, Jayanagar, Koramangala, and Indiranagar) and business categories (Cafes & Dining, Retail, Fitness & Wellness, Services).
- **Instant Coupon & QR Voucher Claims:** One-click deal redemption generating unique, scannable digital QR coupon codes with real-time claim counters.
- **Interactive Market Analytics Dashboard:** Visualizes customer engagement, voucher redemptions, peak activity trends, and category-wise demand using responsive **Chart.js** graphs.
- **Live Vendor Promotion Studio:** Built-in merchant workspace to create, preview, and publish new promotional campaigns directly onto the live customer feed.
- **Standalone Zero-Setup Architecture:** Runs completely client-side in any modern web browser without requiring local server installations or external databases.

---

## Tech Stack
| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Structure** | HTML5 | Semantic layout for Customer Portal, Vendor Studio, and Analytics views |
| **Styling** | Tailwind CSS (CDN) | Responsive UI components, modern card grids, and mobile-friendly design |
| **Logic & State** | Vanilla JavaScript (ES6+) | Dynamic filtering, QR voucher generation, modal interactions, and live state updates |
| **Data Visualization** | Chart.js (CDN) | Interactive bar, line, and doughnut charts for market analytics |
| **Version Control** | Git & GitHub | Branching, commits, pull requests, and static hosting via GitHub Pages |

---

## Project Structure
```text
localpulse-portal/
├── index.html      # Complete standalone application (UI, styles, analytics, and logic)
└── README.md       # Project documentation, setup guide, and team details

Team Members:-
Veena(1AM25CD095)-Architecture, Locality Filtering and GitHub Repository Management
Sadiya(1AM25CD073)-Testing, Documentation & PBL Report Compilation
Razan(1AM25CD0071)-Live Vendor Promotion Studio & QR Voucher Logic
Samradh(1AM25CD076)-Market Analytics DashBoard

##Evaluation & Demo Status
