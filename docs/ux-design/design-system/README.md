# 🎨 Sahm POS Design System

This design system defines our theme variables, layout metrics, typography rules, component patterns, states, and accessibility standards.

---

## 1. Design Tokens (Aligns with `src/styles.css`)

### Color Scheme

We utilize a dark mode palette with amber/orange branding elements optimized for restaurant lighting environments:

| Token Name | Value | Purpose |
|---|---|---|
| `--brand-primary` | `#f59e0b` (Amber 500) | Primary branding, buttons, active elements |
| `--brand-secondary` | `#ef4444` (Red 500) | Delete buttons, alert states, badges |
| `--bg-base` | `#0b0d14` | Body background |
| `--bg-surface` | `#11141f` | Navigation bars, primary layout containers |
| `--bg-elevated` | `#181c2a` | Cards, product tiles, inputs |
| `--text-primary` | `#f1f5f9` | Primary headings, titles, active text |
| `--text-secondary` | `#94a3b8` | Subheadings, descriptions |
| `--text-muted` | `#94a3b8` | Placeholders, disabled states |
| `--text-success` | `#34d399` | Paid payments, ready order flags |

---

## 2. Typography Scale

Optimized for POS terminals to prevent reading strain:

* **Font Family**: Primary: `'Inter'`, system-ui. Code/Monospace: `'JetBrains Mono'`.
* **Scale**:
  * `--text-xs`: `15px` — Metadata, tags, annotations.
  * `--text-sm`: `17px` — Secondary labels, descriptions, minor stats.
  * `--text-base`: `18px` — Standard text, body copy.
  * `--text-md`: `20px` — Buttons, search inputs, list item names.
  * `--text-lg`: `22px` — Menu product names, card titles.
  * `--text-xl`: `26px` — Price indicators, table numbers.
  * `--text-2xl`: `30px` — Page headers, total order sum value.

---

## 3. Spacing Grid & Border Radii

A strict 4px grid system:

* Spacing:
  * `--space-xs`: `4px`
  * `--space-sm`: `8px`
  * `--space-md`: `12px`
  * `--space-lg`: `16px`
  * `--space-xl`: `24px`
* Border Radius:
  * `--radius-sm`: `6px` — Tags, small badges.
  * `--radius-md`: `10px` — Buttons, modifier radio boxes.
  * `--radius-lg`: `14px` — Cards, search panel popups.
  * `--radius-full`: `9999px` — Category chips, status dots.

---

## 4. UI Components Specification

### 4.1 Buttons

* **Primary Button**: Filled with `--brand-primary`. Text color dark `#0b0d14`. Focus ring: 2px solid primary, offset 2px.
* **Ghost Button**: Transparent with `--border-normal` border. Transitions to `--bg-hover` on hover.
* **Danger Button**: Light red background tint `rgba(239,68,68,0.15)` with red text `--text-danger`.

### 4.2 Status Indicators & Badges

Status is communicated through text + color badges to support accessibility:

* **Received**: Blue background badge.
* **Preparing**: Amber/Orange badge with spinning loading icon.
* **Ready**: Green background badge.
* **Delivered**: Purple background badge.

---

## 5. UI Component States

To prevent user confusion during network requests or empty lists, every feature component must implement four standard states:

```text
[ DEFAULT STATE ] ────► [ LOADING STATE (Skeletons) ]
       │
       ├──────────────► [ EMPTY STATE (Placeholder UI) ]
       │
       └──────────────► [ ERROR STATE (Reload actions) ]
```

### 5.1 Loading (Skeletons)
* Display linear gradient shimmers matching the exact card dimension of items being loaded.

### 5.2 Empty States
* Includes a large emoji/icon representation, clear title (e.g. "No products found"), secondary instructions, and a primary action trigger button ("Clear Search").

### 5.3 Error Indicators
* Provides a friendly error message, a detailed log collapse, and a retry call-to-action button.

### 5.4 Toast Confirmation
* Sliding pop-up overlay confirming asynchronous actions (e.g. `[ ✓ Added Cheeseburger to Order ]`).

---

## 6. Accessibility & Compliance (WCAG 2.1 AA)

* **Contrast Ratios**: All text must maintain a minimum contrast ratio of `4.5:1` against their respective backgrounds.
* **Keyboard Navigation**:
  * `↑` / `↓` arrows navigate menu items.
  * `Enter` selects active search suggestion.
  * `Escape` clears current workspace or closes detail panels.
* **Touch Targets**: All interactive elements (Category chips, modifier cards, Table layout boxes) have a minimum dimension of `48px x 48px` to ensure reliable finger tap control.
* **Color Usage**: Color is never used as the sole indicator of status (e.g., table occupancy uses label text "Occupied" alongside blue background color).
