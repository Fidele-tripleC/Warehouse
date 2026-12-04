# C4 Level 3 - API components

Inside the Express API. Groups follow feature build order.

```mermaid
C4Component
title Warehouse Management System — API components

Container_Boundary(api, "API (Express)") {
    Component(auth, "Auth", "N20", "Login, logout, forgot password, add user. Bearer tokens. Role checks.")
    Component(setup, "Setup", "N01–N07", "Company, warehouse, employee, supplier, items, inventory, customer.")
    Component(inbound, "Inbound", "N08, N11, N12", "Supplier order → receive → put away.")
    Component(outbound, "Outbound", "N09, N13, N10, N14, N15", "Store order → pick → route → ship → deliver.")
    Component(reports, "Reports", "N16–N19", "Out of stock, supplier did not ship, delivery mismatch, monthly shipping.")
}

ContainerDb(db, "MySQL")
Container(web, "Web app")

Rel(web, auth, "POST /api login")
Rel(web, setup, "CRUD setup")
Rel(web, inbound, "supplier-orders, receives, put-aways")
Rel(web, outbound, "customer-orders, picks, routes, ships, deliveries")
Rel(web, reports, "GET reports")
Rel(auth, db, "Users")
Rel(setup, db, "Setup tables")
Rel(inbound, db, "Inbound + inventory")
Rel(outbound, db, "Outbound + inventory")
Rel(reports, db, "Read stock and orders")
```

```mermaid
flowchart LR
  subgraph inbound [Inbound]
    SO[Supplier order N08]
    R[Receive N11]
    PA[Put away N12]
    SO --> R --> PA
  end
  subgraph outbound [Outbound]
    CO[Record store order N09]
    PK[Pick N13]
    RT[Route N10]
    SH[Ship N14]
    DL[Deliver N15]
    CO --> PK --> RT --> SH --> DL
  end
  PA -->|stock up| INV[Inventory N05]
  PK -->|stock down| INV
```
