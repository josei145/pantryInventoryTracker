# L.O.V.E. Pantry Inventory Tracker

An accessible, trilingual (**English / Español / Français**) multi-portal web application built for the **Laurel Organization for Volunteer & Resource Equity (L.O.V.E.)** to streamline food pantry inventory tracking, client meal planning, volunteer shift coordination, and coordinator operations.

**Live Demo:** [https://josei145.github.io/pantryInventoryTracker/](https://josei145.github.io/pantryInventoryTracker/)

> **Video Walkthroughs:** Short captioned video tours of the **Client Portal** and **Volunteer / Admin Portals** are embedded directly on the home page (`index.html`) so visitors and reviewers can see all key features in action.

---

## Demo Credentials

All three system portals are active in this prototype. Click any portal button on the home page and use the built-in **"Fill Demo ... Email"** button or sign in with:

* **Volunteer Portal (`volunteerPortal.html`):** `volunteer@lovepantry.org` or `testing@umd.edu`
* **Admin Portal (`adminPortal.html`):** `admin@lovepantry.org`

> *Note: Demo inventory, hygiene toggles, and shift notes save locally in your browser (`localStorage` / `sessionStorage`) and sync across portals.*

---

## Key Features

### 1. Client Portal (`clientPortal.html` & `recipes.html`)
* **Pantry Catalog (212 Food Items + Hygiene Products):** Displays stock status across **171 available ingredients**, **41 out-of-stock items** (with estimated restock timelines), and **6 essential Hygiene Products** (`In Stock` / `Out of Stock` without unit counts, aligned with pantry coordinator workflow feedback).
* **Once-Daily Closing Sync Transparency:** Site-wide daily sync banner clarifies that inventory reflects an evening closing estimate for next-day visitors rather than live minute-by-minute stock.
* **Dietary & Kitchen-Equipment Filtering (`recipes.html`):** Filter 82 recipes and pantry items by cooking setup (**No-Cook / Shelter Friendly**, **Microwave-Only**, **Full Kitchen Required**), available kitchen tools, prep time, and dietary tags, plus instant search and A–Z directory jumps.
* **Support Ticketing (`support.html`):** Accessible help request form with instant reference ID receipts (`#LOVE-XXXX`).

### 2. Volunteer Portal (`volunteerPortal.html`)
* **Tired-Volunteer Inventory Ergonomics:** High-contrast `✓ In Stock` / `✕ Out of Stock` status badges, `44px × 44px` `-` / `+` quantity steppers, and direct numeric inputs that sync live to the Client and Admin portals.
* **Smart Donation Logging:** `<datalist>` autocomplete suggests existing pantry items as you type and automatically merges donated quantities into matching stock rather than creating duplicates.
* **Shift Continuity & Handoff Messenger:** Features a 10-person shift roster (`On Floor Now` vs. `Later / Earlier Today`), timestamped **Recent Shift Updates** audit log, an auto-naming **Personal Shift Scratchpad**, and a **Handoff Messenger** (`General` / `Urgent` priority via `Email`, `Text / SMS`, or `Both`) with structured receipts (`#NOTE-XXXX`).
* **Informed-Consent Privacy Settings:** Granular visibility selectors (`Current Shift Only`, `Today's Volunteers`, `Admin Only`) for volunteer email addresses and phone numbers.

### 3. Admin Portal (`adminPortal.html`)
* **Stock & Hygiene Snapshot:** Live count of in-stock food items (`171`), out-of-stock alerts (`41`), last closing sync timestamp, and one-click `In Stock` / `Out of Stock` toggles for **Hygiene Products** that sync directly to the Client Portal.
* **DMV Food Bank Delivery Schedule & Auto-Expiring Site Alerts:** Structured scheduler with regional DMV food bank partners, delivery categories, 30-minute time slots, inline `Edit` / `Delete` entry management, and an optional trilingual (`EN | ES | FR`) site-wide alert banner with configurable expiration (`Indefinite`, `Hours`, or `Days`).
* **Volunteer Shift & Hours Verification:** Active shift coverage overview with one-click community service hours verification.

### 4. WCAG Accessibility, Sticky Scrollspy & Trilingual Engine (`site.js` & `style.css`)
* **Full `EN | ES | FR` Localization:** Instant English, Spanish, and French switching across all pages, drawers, 212 food items, 82 recipes, Hygiene items, 24-hour/12-hour time formatting, and live site-wide delivery alerts.
* **6 Visual Themes & Dynamic Typography:** Default, Dark, Soft, Sepia, Colorblind-Safe, and High Contrast themes persisted without page-load flicker, paired with live text scaling (`XS` through `XL`).
* **Web Speech API Read-Aloud & Sticky Scrollspy Sidebar:** Built-in bilingual/trilingual text-to-speech playback controls and a responsive desktop **On This Page** navigation sidebar.

---

## Tech Stack
* **Frontend:** Semantic HTML5, CSS3 (Custom Properties, Responsive Grid/Flexbox), Vanilla JavaScript (ES6+)
* **APIs & Storage:** Web Speech API (`speechSynthesis`), `localStorage` & `sessionStorage` cross-portal state sync
* **Hosting:** GitHub Pages

---

## Future Roadmap (V2)
* **Built-In Volunteer Messaging:** In-platform shift chat allowing volunteers to coordinate handoffs without sharing personal phone numbers or email addresses after hours.
* **Live Backend Database & Role Authentication:** Cloud persistence (e.g., Supabase/Firebase) with staff authentication and automated daily closing-sync reminders.

---

## Author
**Jessica Osei** | B.S. Information Science (Minor: Technology Entrepreneurship & Corporate Innovation), University of Maryland | A.S. Computer Science, Prince George's Community College  
*Recipient of the Most Audacious Award, UMD Terrapin Innovation Leadership Program (Dec 2026)*
