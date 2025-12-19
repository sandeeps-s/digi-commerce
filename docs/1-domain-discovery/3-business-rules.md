# 4) Business rules (explicit, MVP)

## 4.1 Checkout + order rules

1. **Login required** to place an order.
2. An order can be placed only if cart has at least one item.
3. `PlaceOrder` must be **idempotent** (same idempotency key returns same result).
4. Shipping address must include minimum required fields (name, phone, street, city, state, postal code).

## 4.2 Inventory rules

5. Inventory must be **reserved before payment** (Reserve → Pay → Ship).
6. Reservation TTL is **15 minutes** (`expiresAt = reservedAt + 15m`).
7. If reservation fails, the order is cancelled (`InventoryReservationFailed → OrderCancelled`).
8. If reservation expires, the order is cancelled (`InventoryReservationExpired → OrderCancelled`).
9. If payment fails, inventory is released (`PaymentFailed → InventoryReleased`).

## 4.3 Payment rules

10. Payment is attempted **once** per order in MVP (**retry = 0**).
11. Payment can be attempted only after inventory is reserved.
12. If payment fails, order is cancelled.

## 4.4 Shipping rules

13. Shipment can be created only after payment success.
14. Order can be cancelled only **before** `ShipmentDispatched` (otherwise cancellation is out of scope for MVP).
