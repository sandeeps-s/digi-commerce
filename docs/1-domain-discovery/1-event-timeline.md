# 1) Clean event timeline (commands, events, policies)

## 1.1 Happy path timeline (business facts)

**Customer / System facts (events)** in order:

1. `CartCreated`
2. `ItemAddedToCart` *(repeatable)*
3. `OrderPlaced`
4. `InventoryReserved`
5. `PaymentSucceeded`
6. `ShipmentCreated`
7. `ShipmentDispatched`
8. `ShipmentDelivered`

## 1.2 Commands → Events (by bounded context)

### Cart

* `CreateCart` → `CartCreated`
* `AddItemToCart` → `ItemAddedToCart`
* `RemoveItemFromCart` → `ItemRemovedFromCart` *(optional)*
* `UpdateItemQuantity` → `ItemQuantityUpdated` *(optional, but very practical)*

### Ordering

* `PlaceOrder` → `OrderPlaced`
* `CancelOrder` → `OrderCancelled`

### Inventory

* `ReserveInventory` → `InventoryReserved` | `InventoryReservationFailed`
* `ReleaseInventory` → `InventoryReleased`
* *(time-based)* `ExpireReservation` → `InventoryReservationExpired`

### Payments

* `CapturePayment` → `PaymentSucceeded` | `PaymentFailed`
* *(optional hardening)* `RefundPayment` → `RefundCompleted`

### Shipping

* `CreateShipment` → `ShipmentCreated`
* `DispatchShipment` → `ShipmentDispatched`
* `ConfirmDelivery` → `ShipmentDelivered`

## 1.3 Policies / Saga (automation rules)

These are the orchestration links (“When X then Y”):

### Forward flow

1. **When `OrderPlaced` → `ReserveInventory`**
2. **When `InventoryReserved` → `CapturePayment`**
3. **When `PaymentSucceeded` → `CreateShipment`**

### Compensations / failures

4. **When `InventoryReservationFailed` → `CancelOrder`**
5. **When `PaymentFailed` → `ReleaseInventory` + `CancelOrder`**
6. **When `InventoryReservationExpired` → `CancelOrder`** *(TTL = 15 min)*

### Optional hardening (keep as hotspot if not implementing in MVP)

7. If `CreateShipment` fails after `PaymentSucceeded` → `RefundPayment` + `ReleaseInventory` + `CancelOrder`
