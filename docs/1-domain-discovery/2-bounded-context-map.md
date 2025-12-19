# 2) Bounded context map (interactions + ownership)

## 2.1 Contexts and responsibilities

* **Catalog (read-only):** product data for browsing (no checkout decisions)
* **Cart:** temporary selection of items for a user
* **Ordering:** owns the order lifecycle and overall business transaction
* **Inventory:** owns “available to sell” and reservations
* **Payments:** owns charging a card and payment outcomes
* **Shipping:** owns shipment creation and shipment status progression

## 2.2 Interaction map (who triggers whom)

* **Cart → Ordering:** `PlaceOrder` converts cart snapshot into an `OrderPlaced` event
* **Ordering → Inventory:** on `OrderPlaced`, reserve stock
* **Inventory → Payments:** on `InventoryReserved`, capture payment
* **Payments → Shipping:** on `PaymentSucceeded`, create shipment
* **Shipping → Ordering:** on `ShipmentDelivered`, optionally mark order completed (MVP optional)

## 2.3 Event ownership (producer of record)

* **Cart publishes:** `CartCreated`, `ItemAddedToCart`, `ItemRemovedFromCart`, `ItemQuantityUpdated`
* **Ordering publishes:** `OrderPlaced`, `OrderCancelled` *(and optional `OrderCompleted`)*
* **Inventory publishes:** `InventoryReserved`, `InventoryReservationFailed`, `InventoryReleased`, `InventoryReservationExpired`
* **Payments publishes:** `PaymentSucceeded`, `PaymentFailed`, *(optional)* `RefundCompleted`
* **Shipping publishes:** `ShipmentCreated`, `ShipmentDispatched`, `ShipmentDelivered`
