# 5) Open questions / hotspots list

These are the “decisions we must either make now or consciously defer.”

## 5.1 Pricing + totals

1. **Price snapshot timing:** snapshot at add-to-cart time vs at order time.
2. Taxes/shipping fees: included in totals or ignored in MVP?

## 5.2 Inventory correctness

3. What is the **source of truth** for stock (single table, external system, periodic sync)?
4. Reconciliation: do we need a job to detect “orders placed but no reservation/payment”?

## 5.3 Payment integration hardening

5. Idempotency with payment provider: how do we prevent duplicate charges if the client retries?
6. Handling “unknown payment outcome” (timeout): cancel immediately vs delayed confirmation?

## 5.4 Shipping integration

7. Shipment status updates: manual ops tool vs carrier webhook vs simulated scheduler in MVP.
8. How to handle duplicate/out-of-order tracking updates (idempotent status transitions).

## 5.5 Order lifecycle boundaries

9. Do we mark `OrderCompleted` on `ShipmentDelivered` (optional event/status)?
10. Do we need partial delivery or split shipments? (explicitly **no** for MVP, but note for later)
