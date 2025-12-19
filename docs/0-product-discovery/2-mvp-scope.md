## MVP scope cut
### In scope (MVP)

**Shopper journey**

* User **sign up / log in**
* Browse product list (simple categories ok)
* View product details
* Add/remove items in cart, update quantity
* Checkout:

    * Shipping address + contact details
    * One shipping option (no choice/rate shopping)
    * Pay by credit card
* Order confirmation page
* Order tracking page (status + tracking number; statuses can be simulated in MVP)

**Ops (minimum to make tracking real)**

* A simple way to move shipment statuses: Created → Dispatched → Delivered
  *(can be an admin screen or even a protected endpoint/tool script)*

### Out of scope (explicit non-goals)

* Complex search filtering/facets
* Promotions/coupons/gift cards
* Returns/exchanges (except automatic refund for payment/capture failure, if needed)
* Multi-warehouse / split shipments
* Multi-currency / international shipping
* Reviews, wishlists, recommendations
