# 🖥️ POS Screen Specifications

This document outlines the detailed functional specifications, input behaviors, action lists, and responsive layouts for each screen in the POS system.

---

## 1. Authentication & PIN Login Screen

A low-friction, high-speed lock screen allowing staff to quickly lock and switch shifts.

* **UI Layout**: Pinned center card with a 4-digit keypad layout (numbers 0–9, Clear, Backspace).
* **Core Actions**:
  * Input 4-digit PIN (instantly validates on the 4th digit without clicking "Submit").
  * Switch User Session.
  * Recover forgotten credential (triggers support message alert).
* **Responsive Strategy**: On mobile viewports, the keypad expands to fill the entire height of the screen for fat-finger touch comfort.
* **UX States**:
  * *Error*: Keypad shakes with red accent color when incorrect PIN entered.

---

## 2. POS / Order Workspace Screen

The core transaction builder of the restaurant.

* **UI Layout**: Three-column responsive grid on desktop:
  * *Col 1*: Quick Category selection sidebar (Burgers, Pizza, Salads, Sides, Desserts, Drinks).
  * *Col 2*: Scrollable Product Grid (includes picture, price, tag, and availability badge).
  * *Col 3*: Sticky Order Cart (displays items, counts, tax calculations, discounts, and main checkout trigger).
* **Core Actions**:
  * Tap Category → Filters product grid instantly.
  * Search Input → Filters product grid on key press (debounced 300ms).
  * Tap Product → Adds item to cart or triggers **Modifier Dialog** if options exist.
  * Click checkout button (`Pay Now`) → Opens Checkout popover dialog.
  * Hold Order / Cancel Order → Saves state for later retrieval or clears cart.
* **Responsive Strategy**:
  * *Tablet*: Sidebar collapses. Cart panel collapses into a bottom drawer sheets layout.
  * *Mobile*: Menu scrollable horizontally. Category list shrinks to icon-only.

---

## 3. Product Modifiers Dialog

* **UI Layout**: Large center modal popup containing choice lists:
  * *Single Choice Group* (e.g. Size: Regular vs. Large) → Styled as large radio pills.
  * *Multiple Choice Group* (e.g. Extras: Add Cheese, Add Beef Bacon) → Styled as checkboxes.
  * *Special Text Notes* (e.g. "No onions") → Input area.
* **Core Actions**:
  * Select modifier option → Dynamically adjusts price label in modal footer.
  * Confirm Selection → Adds item with configured choices to the right order panel.

---

## 4. Table Floor Management Screen

Visual floor plan representing current occupancy states.

* **UI Layout**: Interactive grid layout of tables. Sections are tabbed (Dine-in Main Room, Garden, Terrace).
* **Table Card Badges & Indicators**:
  * Green: **Available** (indicates capacity, e.g. 4 Seats).
  * Blue: **Occupied** (displays active bill value, waiter name, and occupancy timer).
  * Yellow: **Payment Pending** (cashier preparing final check).
  * Grey: **Cleaning** (ready for busboy resetting).
* **Core Actions**:
  * Tap Table → Opens POS menu screen with table context preset.
  * Split Check / Transfer Table → Toggles selection mode to choose target table.

---

## 5. Kitchen Display System (KDS) Screen

* **UI Layout**: 4-column kanban board layout. Orders appear as tall cards.
* **Delayed Indicator**: If an order ticket's timestamp exceeds 15 minutes, the card gains a bright red flashing border and a warning tag `⚠️ OVERDUE`.
* **Core Actions**:
  * Tap `Claim` → Updates status from `Received` to `Preparing`.
  * Tap `Mark Ready` → Updates status to `Ready` and alerts runner.
  * Tap `Archive` → Removes ticket from board (cleared).

---

## 6. Checkout & Split Payment Dialog

Provides absolute clarity on transactions.

* **UI Layout**: Left panel lists split checks; right panel displays selected payment method details.
* **Cash calculator interface**:
  ```text
  +-------------------------------------------------+
  | Total: SAR 63.40                                |
  | Quick Cash Options:                             |
  | [ SAR 70 ]  [ SAR 80 ]  [ SAR 100 ]             |
  |                                                 |
  | Amount Tendered: [ SAR 100.00 ]                 |
  | Change Owed:     SAR 36.60                      |
  +-------------------------------------------------+
  ```
* **Core Actions**:
  * Tap payment type (Cash, Card, Apple Pay, Split).
  * Split Bill → Divide equally by guest count or item-by-item selection.
  * Confirm payment → Trigger print signal and dismisses ticket.

---

## 7. Reports & Sales Dashboard

Provides visual insights for managers.

* **KPI Highlights**: Total Revenue, Average Order Value (AOV), Table Occupancy Rate, Total Orders.
* **Charts Panel**:
  * Sales Trend (line chart).
  * Bestselling categories (pie chart).
* **Table List**: Product Sales Breakdown (Name, Category, Qty Sold, Revenue).
* **Filters**: Today, Yesterday, Last 7 Days, custom date picker.

---

## 8. Menu, Inventory & Staff Editors

Manage operational configurations.

* **Menu Editor**: Catalog list allowing managers to toggle a product's `isAvailable` state instantly or update menu prices.
* **Inventory Management**: Grid lists all raw ingredients (e.g. Burger Buns, Lettuce, Tomatoes). Shows stock warning badges (Red: `Low Stock`, Yellow: `Restock needed`).
* **Staff Manager**: Register shift timers, reset employee PIN codes, and configure access rights (Cashier, Waiter, Manager).
