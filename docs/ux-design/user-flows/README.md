# 🔄 POS Core User Flows

This document details the step-by-step user journeys and system logic for the primary POS operational workflows.

---

## Flow 1 — Create Restaurant Order (Dine-in Cashier Flow)

Designed to handle walk-in customers placing orders at a fixed cashier counter.

```mermaid
sequenceDiagram
    autonumber
    actor Cashier
    participant UI as POS Interface
    participant DB as System State
    participant Kitchen as Kitchen Monitor
    
    Cashier->>UI: Selects "Dine-in" mode & Table Number
    UI->>DB: Fetch category & menu data
    DB-->>UI: Populate Product Grid
    Cashier->>UI: Selects Menu Items (e.g. Smash Burger)
    alt Has modifiers
        UI->>UI: Render Modifier Touch Dialog
        Cashier->>UI: Select size/extras (e.g. Large, Extra Cheese)
        UI->>UI: Update individual item price & modifier list
    end
    Cashier->>UI: Clicks "Send to Kitchen"
    UI->>Kitchen: Dispatch order ticket (received)
    UI->>UI: Keep checkout screen open for quick payment
    Cashier->>UI: Select Payment Method (Cash/Card)
    UI->>DB: Record completed sale, print transaction receipt
```

---

## Flow 2 — Takeaway Order

Optimized for quick counter checkout with zero table selection overhead.

```mermaid
graph TD
    A[Start: Click POS Tab] --> B[Default to 'Takeaway' Channel]
    B --> C[Search / Tap Items]
    C --> D[Review Summary List in Right Order Panel]
    D --> E[Click 'Pay Now']
    E --> F[Select Cash/Card Option]
    F --> G[Print Receipt & Ticket with Takeaway Label]
    G --> H[KDS displays item on packing station board]
```

---

## Flow 3 — Table Order (Waiter Handheld Flow)

Enables waiters at customer tables to take, update, or split orders interactively.

```mermaid
sequenceDiagram
    autonumber
    actor Waiter
    participant Handheld as Mobile/Tablet POS
    participant KDS as Kitchen Monitor
    
    Waiter->>Handheld: Selects occupied Table (e.g. Table 12)
    Handheld-->>Waiter: Show existing items & order value
    Waiter->>Handheld: Add items (e.g. Drinks, Dessert)
    Waiter->>Handheld: Clicks "Send to Kitchen"
    Handheld->>KDS: Emits 'new_items' event to respective KDS stations
    Note over Handheld, KDS: Table order remains open for continued dining
    Waiter->>Handheld: Click "Print Bill request" when customer asks
    Waiter->>Handheld: Process split check / select payment
    Handheld->>KDS: Close Table state to 'Cleaning'
```

---

## Flow 4 — Kitchen Order Progress (KDS Flow)

Minimalistic touch-friendly interface for chefs to coordinate preparation.

```mermaid
stateDiagram-v2
    [*] --> RECEIVED: New order ticket enters queue (audible ping)
    RECEIVED --> PREPARING: Chef taps card to claim / start prep
    PREPARING --> READY: Chef taps "Complete Prep" (moved to packing list)
    READY --> DELIVERED: Runner picks up order (cashier clears check)
    DELIVERED --> [*]
    
    state PREPARING {
        [*] --> CheckIngredients
        CheckIngredients --> Grill_Assembly
    }
```

---

## Flow 5 — Manager Sales Report Flow

```mermaid
graph LR
    A[Dashboard Nav] --> B[Click Reports]
    B --> C[Select Range: Today, Yesterday, custom]
    C --> D[Apply Filters: Channel, Category, Payment Type]
    D --> E[Generate Graph & KPI metrics]
    E --> F[Click Export to CSV/PDF]
```

---

## Flow 6 — Add Menu Product (Manager Menu Management Flow)

Ensures that new recipes or seasonal items can be created instantly with dynamic options:
1. Manager navigates to **Menu Management**.
2. Clicks **➕ Add Product**.
3. Enters basic details (Name, Price, Category, Tax Code).
4. Configures **Modifiers & Choice Groups** (e.g., Size, Extra toppings, Cooking preferences).
5. Toggles availability status and uploads product image.
6. Clicks **Save & Sync** (changes propagate instantly to all cashier POS stations).

---

## Flow 7 — Inventory Level Adjustments

Critical path to maintain correct product stock warnings:
1. System flags item in red as **LOW STOCK** (e.g., Tomatoes < 10kg).
2. Manager clicks on warning or opens **Inventory Manager**.
3. Selects item to view historical stock movements.
4. Inputs adjustments (e.g., received stock delivery, wastage loss).
5. Click **Save** to reset low stock threshold alert state.
