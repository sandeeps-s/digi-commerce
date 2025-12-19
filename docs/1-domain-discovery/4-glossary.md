# 3) Glossary (shared meanings)

## 3.1 Core nouns

* **Cart:** a temporary container of intended purchases for a logged-in user; editable until checkout.
* **Order:** a committed purchase intent containing a snapshot of items, quantities, totals, and shipping address.
* **Inventory (Available to sell):** the stock that can be reserved/sold.
* **Reservation:** a time-bound hold on inventory for a specific order (TTL = 15 min).
* **Payment:** the attempt/result of charging the customer’s card for the order total.
* **Shipment:** the shipping entity that carries goods to the customer; has dispatch and delivery milestones.

## 3.2 Key events (definitions)

* **`OrderPlaced`:** customer committed to buy; system created an Order with line items, totals, and shipping address. Payment is not yet confirmed.
* **`InventoryReserved`:** all required quantities were successfully held for the order until `expiresAt` (15 min from reservation time).
* **`InventoryReservationFailed`:** reservation could not be created for one or more items (insufficient stock or inventory error).
* **`InventoryReservationExpired`:** reservation TTL elapsed before successful payment; the hold is no longer valid.
* **`InventoryReleased`:** reservation was explicitly released (e.g., payment failed or order cancelled).
* **`PaymentSucceeded`:** card was charged successfully (treat as capture for MVP); safe to ship.
* **`PaymentFailed`:** card charge failed; no retries in MVP (retry = 0).
* **`ShipmentCreated`:** shipment record exists for the order; tracking may be assigned (can be mocked initially).
* **`ShipmentDispatched`:** shipment handed over to carrier/left warehouse; tracking becomes meaningful.
* **`ShipmentDelivered`:** carrier confirmed delivery to the customer.

## 3.3 Key commands (definitions)

* **`PlaceOrder`:** request to commit the cart into an order (must be idempotent).
* **`ReserveInventory`:** request to hold stock for a placed order.
* **`CapturePayment`:** request to charge the card once for the order total.
* **`CreateShipment`:** request to create a shipment for a paid order.
