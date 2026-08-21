# 🎨 Sahm Smart POS — UX/UI Design Documentation

Welcome to the central repository for the UX/UI Design System and Product Specifications of the **Sahm Smart POS (Point of Sale)** system.

This design system is specifically engineered to align with the existing **Angular codebase** and provides a roadmap for future UI enhancements, screen developments, and user-flow optimizations.

---

## 📖 Table of Contents
1. [Target Users & Role-Based UX](./README.md#user-roles)
2. [Existing vs. Proposed Features](./README.md#feature-matrix)
3. [Navigation & Information Architecture](./README.md#navigation--ia)
4. [User Flows & Workflows](./user-flows/README.md)
5. [Interface Wireframes](./wireframes/README.md)
6. [Screen Details & Functional Specifications](./screens/README.md)
7. [Design System & UI Tokens](./design-system/README.md)

---

## 👥 User Roles

A restaurant environment is fast-paced, noisy, and high-pressure. Our UX focuses on **high readability, large touch-targets, and role-based views** to minimize errors and training time.

| Role | Primary Environment | Core Responsibility | Key UX Constraints |
|---|---|---|---|
| **Cashier** | POS Terminal (Desktop/Tablet) | Creating orders, split-payments, printing receipts | Needs minimal-click order creation (< 3 clicks). |
| **Waiter** | Tablet / Handheld | Floor plan view, table selection, adding modifiers | Needs 100% touch-friendly controls and instant sync to KDS. |
| **Kitchen Staff** | Kitchen Display System (Large screen) | Preparing orders, ticking item statuses | High contrast, dark mode, large readable fonts from 5 feet away. |
| **Manager** | Laptop / Tablet | Inventory adjustments, menu editing, reports | Clean tables, interactive charts, and low-stock warnings. |
| **Admin** | Desktop PC | System settings, user PIN management, hardware setup | Structured forms with clear inline validation. |

---

## 📊 Feature Matrix

To maintain alignment with the current codebase, we classify our POS features as **Existing**, **UX Enhancements**, or **New Proposed**:

| Module | Status | Classification | Key UX Objective |
|---|---|---|---|
| **Live Order Board** | Existing | Enhancing UX | Added manual event triggers for simulation; improved mobile board column stacking. |
| **Product Search** | Existing | Enhancing UX | Replaced modal overlay close-on-click with non-blocking toast addition and scrollable category tags. |
| **Kitchen Monitor (KDS)** | Existing | Enhancing UX | Optimized station gauge alignment and loading state transitions. |
| **Offline Demo** | Existing | Enhancing UX | Clearer pending/sync queue state visual badges. |
| **Authentication & PIN Login** | Proposed | New Functionality | Fast 4-digit PIN interface for quick shift changes. |
| **Table Management** | Proposed | New Functionality | Interactive floor-plan mapping table states (Occupied, Reserved, Payment Pending). |
| **Checkout & Split Payments** | Proposed | New Functionality | Quick cash payment calculator with change indicators and tip inputs. |
| **Menu & Inventory Management** | Proposed | New Functionality | Simple form inputs for modifying ingredients and low-stock warning banners. |
| **Reports Dashboard** | Proposed | New Functionality | Daily sales charts, product sales performance tables, and exports. |

---

## 🗺️ Navigation & IA

The POS navigation adjusts dynamically based on the logged-in user's role. Unnecessary options are hidden to keep the interface simple.

```mermaid
graph TD
    User([User logs in]) --> PIN{Role Access}
    
    PIN -->|Cashier| POS[Order POS]
    PIN -->|Waiter| Tables[Table Floor Plan]
    PIN -->|Kitchen Staff| KDS[Kitchen Display System]
    PIN -->|Manager/Admin| Dash[Dashboard & Reports]
    
    subgraph Navigation Options
        POS --> Orders[Live Orders Board]
        Tables --> POS
        Dash --> Menu[Menu Manager]
        Dash --> Inv[Inventory Manager]
        Dash --> Staff[Staff Manager]
        Dash --> Settings[Settings Panel]
    end
```

### Navigation Architecture Details

* **Desktop Navigation Sidebar**: Collapses to icon-only on tablet viewports and transforms into a slide-out hamburger menu drawer on mobile phones.
* **Global Header Bar**: Displays connectivity status (Online/Offline with queue synchronization stats), live kitchen station load, and current session/role switches.
