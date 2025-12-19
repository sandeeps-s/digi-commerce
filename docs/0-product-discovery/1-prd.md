## PRD-lite: Travel Products E-commerce MVP (Shipping Only)

### 1) Problem statement

Busy buyers lose time visiting physical stores to purchase items. The MVP enables them to purchase travel-related products online and get them delivered.

### 2) Target user + scenario

* **Persona:** Busy IT executive
* **Scenario:** Preparing for an upcoming business trip; wants to quickly buy essential travel products in one session and track delivery.

### 3) MVP user stories

**Shopper**

1. Browse travel products to find what I need.
2. Add selected products to a cart to prepare an order.
3. Enter shipping address and contact details so the order can be delivered.
4. Pay using a credit card to complete the purchase.
5. Track order delivery status.

*(Optional ops/admin story for MVP completeness: “As ops, I can mark an order shipped/delivered” — you can keep this manual initially.)*

### 4) Non-goals

* No complex search filtering (facets, multi-attribute filtering, advanced sorting rules, etc.).

### 5) Assumptions / constraints (shipping-only)

* Single country / single currency (keep simple)
* Card payments only (no COD, no wallets)
* Inventory is basic (simple stock count + reservation TTL)
* Shipping tracking can start as **mocked** (generated tracking number + simulated status changes)
