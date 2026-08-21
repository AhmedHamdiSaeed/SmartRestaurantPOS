# 📐 Interactive POS Wireframes

This document provides visual ASCII wireframe mockups to define layout alignments, button locations, and touch targets.

---

## 1. POS / Order Workspace Layout

This split-panel layout keeps the active receipt (Order Panel) pinned on the right, while allowing cashiers to browse menu categories and products on the left.

```text
+-----------------------------------------------------------------------------------------------------------------+
|  [☰] Sahm POS            [ LIVE ONLINE 📶 ]      Kitchen Load: [ 45% (Normal) ]        Cashier: Ahmed Al-Rashidi |
+-----------------------------------------------------------------------------------------------------------------+
|  CATEGORY CHIPS (Scrollable horizontally)                                                                       |
|  [🍽️ All]  [🍔 Burgers]  [🍕 Pizza]  [🍝 Pasta]  [🥗 Salads]  [🍟 Sides]  [🍰 Desserts]  [🥤 Drinks]            |
+-------------------------------------------------------------------+---------------------------------------------+
|  MENU ITEMS GRID                                                  |  ORDER RECEIPT PANEL                        |
|                                                                   |  Order: #ORD-3401          Table: 14        |
|  +------------------+  +------------------+  +------------------+ |                                             |
|  | Smash Burger     |  | Cheese Pizza     |  | Caesar Salad     | |  1x Smash Burger (Medium)          SAR 24.00|
|  | [🍔]             |  | [🍕]             |  | [🥗]             | |     + Extra Bacon (+SAR 3.00)                 |
|  |                  |  |                  |  |                  | |  1x Caesar Salad                  SAR 18.00|
|  | SAR 24.00        |  | SAR 35.00        |  | SAR 18.00        | |     - No Dressing                             |
|  | [ Add ]          |  | [ Add ]          |  | [ Add ]          | |  1x Iced Latte                    SAR 12.00|
|  +------------------+  +------------------+  +------------------+ |                                             |
|  +------------------+  +------------------+  +------------------+ |---------------------------------------------|
|  | French Fries     |  | Soft Drink       |  | Pasta Bolognese  | |  Subtotal:                          SAR 57.00|
|  | [🍟]             |  | [🥤]             |  | [🍝]             | |  Tax (15%):                          SAR 8.55|
|  |                  |  |                  |  |                  | |  Service Charge (5%):                SAR 2.85|
|  | SAR 8.00         |  | SAR 6.00         |  | SAR 28.00        | |  Discount Code: [ SAVEMORE5 ]       (-SAR 5.00)|
|  | [ Add ]          |  | [ Add ]          |  | [ Add ]          | |  Total:                           SAR 63.40|
|  +------------------+  +------------------+  +------------------+ |---------------------------------------------|
|                                                                   |  ORDER CONTROLS                             |
|                                                                   |  [ ✖ Cancel ] [ ⏳ Hold ] [ 🍽️ KDS Send ]   |
|                                                                   |  +---------------------------------------+  |
|                                                                   |  |             💳 PAY NOW                |  |
|                                                                   |  +---------------------------------------+  |
+-------------------------------------------------------------------+---------------------------------------------+
```

---

## 2. Table / Floor Plan Management Layout

Designed for waiters to monitor tables. Touch targets are large blocks with clear occupancy timers.

```text
+-----------------------------------------------------------------------------------------------------------------+
|  [☰] Sahm POS            [ LIVE ONLINE 📶 ]      Kitchen Load: [ 60% (Medium) ]                Waiter: Omar N. |
+-----------------------------------------------------------------------------------------------------------------+
|  SECTION TABS:   [ Main Dining Room ]   [ Terrace / Patio ]   [ VIP Lounges ]                                   |
+-----------------------------------------------------------------------------------------------------------------+
|  FLOOR MAP GRID                                                                                                 |
|                                                                                                                 |
|  +---------------------+   +---------------------+   +---------------------+   +---------------------+          |
|  | Table 1 (2 Seats)   |   | Table 2 (4 Seats)   |   | Table 3 (4 Seats)   |   | Table 4 (6 Seats)   |          |
|  | [ AVAILABLE ]       |   | [ OCCUPIED ]        |   | [ WAIT FOR CLEAN ]  |   | [ PAYMENT PENDING ] |          |
|  |                     |   | Bill: SAR 120.00    |   |                     |   | Bill: SAR 340.00    |          |
|  | Empty               |   | Occupied: 45m       |   | Empty               |   | Occupied: 1h 15m    |          |
|  |                     |   | Waiter: Fatima      |   |                     |   | Waiter: Ahmed       |          |
|  +---------------------+   +---------------------+   +---------------------+   +---------------------+          |
|                                                                                                                 |
|  +---------------------+   +---------------------+   +---------------------+   +---------------------+          |
|  | Table 5 (2 Seats)   |   | Table 6 (8 Seats)   |   | Table 7 (4 Seats)   |   | Table 8 (4 Seats)   |          |
|  | [ RESERVED ]        |   | [ OCCUPIED ]        |   | [ AVAILABLE ]       |   | [ OCCUPIED ]        |          |
|  | Time: 20:00         |   | Bill: SAR 245.00    |   |                     |   | Bill: SAR 85.00     |          |
|  | Name: Khalid H.     |   | Occupied: 12m       |   | Empty               |   | Occupied: 30m       |          |
|  +---------------------+   +---------------------+   +---------------------+   +---------------------+          |
|                                                                                                                 |
+-----------------------------------------------------------------------------------------------------------------+
```

---

## 3. Kitchen Display System (KDS) Board

Chef-facing screen. Items are highlighted in red if prep time exceeds 15 minutes.

```text
+-----------------------------------------------------------------------------------------------------------------+
|  KITCHEN MONITOR -- OVERALL LOAD: [ 78% (HIGH 🔥) ]                                             Stations: All  |
+-----------------------------------------------------------------------------------------------------------------+
|  RECEIVED (📥 2)        |  PREPARING (👨‍🍳 3)       |  READY (✅ 1)            |  COMPLETED (🎉 12)       |
+--------------------------+--------------------------+--------------------------+--------------------------+
|  Order #ORD-3410         |  Order #ORD-3405         |  Order #ORD-3401         |  Order #ORD-3398         |
|  Table: 4      Type: Dine|  Table: 12     Type: Del |  Table: 8      Type: Dine|  Table: 2      Type: Take|
|  Time: 3m ago            |  Time: 12m ago           |  Time: 22m ago           |  Time: 45m ago           |
|                          |                          |                          |                          |
|  - 2x Crispy Fries       |  - 1x Cheese Pizza       |  - 1x Spaghetti Bolognese|  - 1x Soft Drink         |
|  - 1x Mango Smoothie     |     + Extra Olives       |  - 2x Classic Burger     |  - 1x French Fries       |
|                          |  - 1x Chocolate Cake     |                          |                          |
|  [ Claim Ticket ]        |  [ Mark Ready ]          |  [ Complete Order ]      |  [ Archive ]             |
|--------------------------+--------------------------+--------------------------+--------------------------|
|                          |  Order #ORD-3402 [⚠️ DELAY]                          |                          |
|                          |  Table: 5      Type: Dine|                          |                          |
|                          |  Time: 18m ago           |                          |                          |
|                          |                          |                          |                          |
|                          |  - 1x Smash Burger       |                          |                          |
|                          |     *Well Done*          |                          |                          |
|                          |  - 1x Cola               |                          |                          |
|                          |                          |                          |                          |
|                          |  [ Mark Ready ]          |                          |                          |
+--------------------------+--------------------------+--------------------------+--------------------------+
```
