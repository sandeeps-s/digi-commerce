## Top risks / early decisions

1. **Duplicate actions** (double-click Place Order / retry payment) → idempotency keys
2. **Oversell** → inventory reservation with TTL + release on payment failure
3. **Auth model** (login required) → session/JWT, and which services trust it
4. **Shipping updates** → start mocked, but model events + status machine correctly
5. **Data ownership** → Order vs Payment vs Shipment boundaries (avoid “Order owns everything”)
