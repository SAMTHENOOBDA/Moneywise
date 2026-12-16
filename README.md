# MoneyWise — Student Pocket Money & Savings Tracker

**IAIB 2026 — Problem Statement 01 (Financial Literacy)**

MoneyWise is a mobile-friendly, browser-based personal finance tracker designed to help students record pocket money received and daily expenses, understand spending habits by category, and stay on track toward a savings goal with a target date.

- **Live Demo:** [https://github.com/SAMTHENOOBDA/Moneywise.git ]
- **Demo Video (2–3 min):** [Add your Unlisted YouTube / Google Drive link here]

---

## Features

### Mandatory Features (F1–F6)
- **F1 — Add an Entry (with Validation):** Log transactions with Date, Money In / Out toggle, Category, Amount (₹), and an optional Note. Rejects blank fields, zero/negative amounts, and invalid calendar dates.
- **F2 — Saved History (`localStorage`):** Displays all saved transactions newest-first. Data persists automatically in the browser across refreshes and restarts without requiring login or a backend server.
- **F3 — Edit & Delete:** Edit or remove any transaction with immediate recalculation of totals, category percentages, goal progress, and smart alerts.
- **F4 — Filter & Search:** Filter records by Money In/Out type, category, and start/end date range, or search by keyword across notes, categories, amounts, and dates.
- **F5 — Savings Goal & Dashboard:** Tracks Total Money Received, Total Money Spent, Current Balance, a Spending by Category bar chart, and a visual progress bar toward a dated savings target.
- **F6 — Dynamic Smart Alerts:**
  - **Daily Savings Target:** Calculates remaining rupees needed and days left until the target date (e.g., *"Save ₹55 a day to reach your goal in 20 days"*).
  - **Top Spending Category Share:** Automatically identifies the highest expense category and its share of total spending (e.g., *"Snacks are 45% of your spending"*).

### Bonus Features
- **Monthly Spend Limit & Guardrail Alerts:** Set a monthly spending limit and receive warnings when spending reaches 80% or exceeds 100% of the monthly budget.
- **Savings Milestones:** Unlocks 25%, 50%, 75%, and 100% milestone badges as savings grow toward the goal.
- **One-Click Sample Data:** Pre-loads fictional student transactions for quick testing without personal data.

---

## Tech Stack & Tools Used

Per IAIB 2026 guidelines, all libraries, tools, and AI assistants used to build this project are listed below:

- **Core Technologies:** HTML5, JavaScript (ES6+), JSX
- **UI Framework:** React 18 (UMD via unpkg CDN)
- **Styling:** Tailwind CSS (Play CDN)
- **In-Browser JSX Compiler:** Babel Standalone (via unpkg CDN)
- **Storage:** Browser `localStorage` API (no backend, database, or external APIs)
- **Hosting / Deployment:** GitHub & Vercel
- **AI Tools Used:** Google Gemini (used for code generation, validation logic design, and documentation drafting)

---

## How to Run Locally

1. Download or clone this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Safari, or Firefox). No installation, Node.js setup, or build step is required.

---

## Privacy & Data Notice

All sample records included in the app are strictly fictional. No real personal or financial data is collected, transmitted, or stored on any server—all entries stay locally inside the user's browser.
