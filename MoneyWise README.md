# MoneyWise — Student Pocket Money & Savings Tracker

**Problem Statement:** PS 01 — BUILD - Financial Literacy (IAIB 2026)  
**Live Demo:** [Add your Vercel or GitHub Pages URL here]  
**Demo Video:** [Add your Unlisted YouTube or Google Drive URL here]

---

## Overview

**MoneyWise** is a mobile-first, browser-based personal finance and savings tracker built for students. Pocket money can disappear quickly on daily snacks, travel, and supplies without a clear picture of spending habits. MoneyWise helps students record money received and spent, visualize where their money goes, and calculate daily savings targets to reach a dated savings goal—all without accounts, passwords, or external servers.

---

## Key Features

### Mandatory Features (F1 – F6)
* **F1 — Add an Entry with Strict Validation:** Log transactions with `Date`, `Money In / Out`, `Category`, `Amount (₹)`, and an optional `Note`. Rejects blank fields, zero or negative amounts, and impossible calendar dates (such as February 30).
* **F2 — Persistent Saved History:** Displays all transactions newest-first. Data is saved automatically in browser `localStorage` so records remain intact across page refreshes and browser restarts.
* **F3 — Instant Edit & Delete:** Edit or remove any entry with immediate recalculation of totals, category charts, savings goal progress, and smart alerts.
* **F4 — Search & Multi-Filter:** Find records quickly using keyword search (across notes, categories, dates, and amounts), transaction type (`In` / `Out`), category dropdown, and `From` / `To` date range filters.
* **F5 — Savings Goal & Interactive Dashboard:** Set a custom savings target (`₹`) and target date. Displays **Total Money Received**, **Total Money Spent**, **Current Balance**, a **Spending by Category** breakdown chart, and a **Savings Goal Progress Bar**.
* **F6 — Date & Data-Driven Smart Alerts:**
  * *Daily Savings Target:* Calculates remaining rupees needed and days left until the target date (e.g., *"Save ₹55 a day to reach your goal in 20 days"*).
  * *Top Spending Share:* Dynamically highlights the highest spending category percentage (e.g., *"Snacks are 45% of your spending"*).

### Bonus Features Implemented
* **Monthly Spending Budget Guardrail:** Set an optional monthly spend limit with live alerts at 80% usage and if exceeded.
* **Savings Milestones:** Unlocks 25%, 50%, 75%, and 100% progress badges as savings grow toward the target.
* **One-Click Fictional Sample Data:** Preloads realistic sample entries so anyone testing the live link can explore all features immediately without entering personal information.

---

## Screenshots

> *Tip: Replace these placeholders with actual screenshots of your desktop and mobile views before final submission.*

| Desktop Dashboard | Mobile View |
| :---: | :---: |
| ![Desktop Screenshot](screenshots/desktop.png) | ![Mobile Screenshot](screenshots/mobile.png) |

---

## Tools, Libraries & AI Used

In accordance with IAIB 2026 submission guidelines, all tools and libraries used to build this project are listed below:

* **Frontend Framework:** React 18 (loaded via UNPKG CDN)
* **JSX Transpilation:** Babel Standalone (loaded via UNPKG CDN for zero-build browser execution)
* **Styling:** Tailwind CSS (loaded via Tailwind CDN)
* **Storage:** Browser `localStorage` API (zero backend, zero external APIs, zero user authentication)
* **Hosting & Version Control:** GitHub & Vercel / GitHub Pages
* **AI Assistant Used:** Google Gemini (used for architecture planning, React component generation, validation logic, and documentation)

---

## How to Run Locally

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Safari, or Firefox).
3. No `npm install`, build step, API keys, or backend server is required.

---

## Privacy & Data Safety

* All data is stored locally inside the user's browser (`localStorage`).
* No personal details, passwords, or API keys are collected or stored in this repository.