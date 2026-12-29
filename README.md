# ShipGuard AI — Security Vulnerability Finder (Frontend Prototype)

An end-to-end, frontend-only SaaS prototype for **ShipGuard AI**, built to validate a code security vulnerability scanning workflow right in the browser with no backend server required.

Built with **HTML5**, **Tailwind CSS**, and **Vanilla JavaScript** in a single self-contained file (`index.html`).

---

## Features

- **Interactive Vulnerability Scanner**
  - Paste custom code or load built-in presets to test detection.
  - Client-side regex and pattern-based scanning with animated scan steps.
  - Displays detected issues with suggested **AI-style fix diffs**.
- **Pricing & Prototype Checkout (`Add to Pay`)**
  - Clean pricing tiers designed for SaaS idea validation.
  - Clicking **Add to Pay** opens a checkout modal that sends a prototype payment/intent notification straight to your configured email address.
- **Email-Connected User Feedback Form**
  - Star-rating feedback form allowing testers to submit reviews and suggestions.
  - Submissions route directly to your configured email address.
- **Configurable Email Notifications (No Backend)**
  - Click **Configure Email** in the navbar to set your destination email address.
  - Stored locally via `localStorage`.
  - Uses **FormSubmit AJAX** for direct email delivery, with automatic `mailto:` and clipboard copy fallbacks if needed.
- **Activity Log Drawer**
  - Keeps track of recent prototype actions (scans, feedback submissions, and payment clicks) inside the browser for easy testing.
- **Modern Dark SaaS UI**
  - Responsive navbar, clear value proposition, **How It Works** section, pricing cards, feedback section, and footer.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Markup** | HTML5 |
| **Styling** | Tailwind CSS |
| **Interactivity** | Vanilla JavaScript (ES6+) |
| **State / Persistence** | Browser `localStorage` |
| **Email Delivery** | FormSubmit AJAX (with `mailto:` & clipboard fallbacks) |
| **Hosting** | GitHub Pages / Static Hosting |

---

## Project Structure

```text
shipguard-ai-prototype/
├── index.html     # Complete single-file ShipGuard AI frontend prototype
└── README.md      # Project documentation
```
