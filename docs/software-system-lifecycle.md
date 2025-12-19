## 0) Product discovery

**Goal:** Know what you’re building, for whom, and what “success” means.

**Do**

* Pick a single persona + job-to-be-done (e.g., “busy shopper buys 1–3 items, wants fast checkout”).
* Define MVP scope with *hard exclusions* (no returns, no promos, no marketplace, etc.).
* Define success metrics (conversion, checkout completion, p95 latency, error rate).

**Deliverables**

* 1-page **PRD-lite**: problem, user stories, non-goals, metrics
* **MVP scope cut** (in/out list)
* **Risk list** (payments, inventory, shipping integration, fraud)

---

## 1) Domain discovery (Event storming + rules)

**Goal:** Shared understanding of the business flow and rules.

**Do**

* Event storm the “Order to Delivery” journey (you started this).
* Pull out business rules (“can’t ship to PO box”, “reserve stock for 15 min”, “payment retry 2 times”, etc.).
* Identify bounded contexts: Cart, Ordering, Inventory, Payments, Shipping.

**Deliverables**

* Clean **event timeline** (commands, events, policies)
* **Bounded context map**
* **Glossary** (what “OrderPlaced” means, etc.)
* **Open questions / hotspots** list

---

## 2) Solution design

**Goal:** Choose architecture that fits MVP speed *and* future evolution.

**Recommended MVP shape**

* Start with a **modular monolith** (single deploy) but with **clear modules**: `cart`, `ordering`, `inventory`, `payments`, `shipping`.
* Use an **outbox pattern** internally so you can later split into services without rewriting the domain.

**Design decisions to make (explicitly)**

* Source of truth for inventory (simple stock table? reservation table?)
* Payment model (authorize+capture as one step for MVP)
* Shipping provider integration (mock first, then real)
* Consistency rules (what happens when payment fails after reservation)

**Deliverables**

* High-level **architecture diagram**
* **Domain model** (entities/aggregates + invariants)
* 2–3 key **sequence diagrams** (Place order, Payment fail, Delivery update)
* **Event catalogue** (event names, meaning, producer, consumers, required fields)
* **State machines** (Order/Payment/Shipment/Reservation)

---

## 3) Build (implementation)

**Goal:** Working system with production-ish engineering hygiene.

**Do**

* Implement the shipping-only canonical saga:
  `OrderPlaced → InventoryReserved → PaymentSucceeded → ShipmentCreated → ShipmentDispatched → ShipmentDelivered`
* Build “thin slices” end-to-end (UI → API → DB → events → worker).

**Engineering practices to include**

* Idempotency keys on PlaceOrder + Payment + Shipment creation
* Structured logging + correlationId everywhere
* Contract tests for events (schema + compatibility rules)

**Deliverables**

* Running app + DB schema
* Event publisher/consumer + outbox worker
* Minimal UI flows (browse → cart → checkout → order status)

---

## 4) Deploy (release pipeline + infrastructure)

**Goal:** Push-button deploy with safe rollouts.

**Do**

* Containerize, setup CI (build/test), CD (deploy).
* Create environments: dev/stage/prod (even if prod is “demo prod”).
* Add database migrations, secrets management, config.

**Deliverables**

* CI/CD pipeline (build, unit tests, integration tests, deploy)
* IaC for infra (even minimal)
* Release checklist + rollback strategy

---

## 5) Operate (observability + incident readiness)

**Goal:** Know when it breaks, why, and how to recover.

**Do**

* Define 3–5 SLIs:

    * Checkout success rate
    * Payment success rate
    * Order placement latency p95
    * “Orders stuck in Placed” count
* Create dashboards + alerting.
* Add runbooks for top failures (payment failure spike, shipping webhook lag).

**Deliverables**

* Dashboards + alerts
* Runbooks (1 pager each)
* Incident template (what happened, impact, fix, prevention)

---

## 6) Evolve (change safely)

**Goal:** Add features without breaking existing users/integrations.

**Do**

* Add one new capability that forces evolution:

    * promo codes OR partial shipment OR cancellation before dispatch
* Practice **schema evolution**:

    * add fields without breaking consumers
    * version event contracts when needed
* Practice **data migration**:

    * backfill a new column
    * handle old records

**Deliverables**

* Migration plan + executed migration
* Updated event catalogue + compatibility notes
* Post-change metrics comparison

---

## 7) Retirement (end of life done right)

**Goal:** Shut down without data loss, cost leaks, or surprises.

**Do**

* Define data retention policy (orders kept for X, logs Y).
* Export/archival plan.
* Deprecation notice strategy (even if it’s a demo).

**Deliverables**

* Retirement checklist
* Data export script + archive storage
* Service shutdown plan (disable writes → drain queues → final backup → decommission)

---

## The “capstone” exercise (what makes this lifecycle real)

If you do just these 5, you’ll truly feel the lifecycle:

1. **Event storming → event catalogue**
2. **State machines** for Order/Payment/Shipment
3. **Outbox + idempotency**
4. **CI/CD + staged environments**
5. **SLIs/SLOs + runbooks + one incident drill**
