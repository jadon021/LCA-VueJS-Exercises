# Cooking Masterclass – Checkout Prototype

A Vue 3 single-page checkout prototype for **Cooking Masterclass**, allowing users to browse culinary courses, add available classes to a cart, adjust quantities, apply a discount code, and review live pricing totals without a backend or external libraries.

## Features

- **Course Catalogue:** Displays cooking classes with chef, level, duration, pricing, and clear **Sold Out** states (disabled add button).
- **Interactive Cart Panel:** Two-column responsive layout (stacks on mobile) with quantity controls (`+` / `-`), item removal, **Clear Cart**, and an empty-cart state.
- **Live Pricing Summary:** Computed line totals, subtotal, optional `SAVE10` coupon discount (10% off subtotal), 15% VAT, and grand total.
- **Persistence & Motion:** Cart items persist across refreshes via `localStorage`, paired with `<TransitionGroup>` add/remove animations.

## Tech Stack

- Vue 3 (Vite, Options API: `data()`, `computed`, `methods`, `props`, emits)
- Local catalogue data (`src/data/courses.js`) and `localStorage`
- Plain CSS (`src/style.css`) — no router, backend, or external packages

## Installation & Run Instructions

1. Clone the repository and switch to the Exercise 05 branch:
   ```bash
   git clone [https://github.com/](https://github.com/)<jadon021>/LCA-VueJS-Exercises.git
   cd LCA-VueJS-Exercises
   git checkout week9-vuejs-ex-05
   cd week9_ex05_vuejs_cooking_checkout
   ```
