# C4 Level 1 - System context

Picture: [warehouse-c4-context.png](./warehouse-c4-context.png)

Who talks to the warehouse system. People who do not get a login are outside the system.

```mermaid
C4Context
title Warehouse Management System — system context

Person(sa, "System Administrator", "Manages company records and adds users (N01, N20)")
Person(wm, "Warehouse Manager", "Runs stock, inbound, store orders, pick, route, ship, deliver, reports")
Person(em, "Employee Manager", "Maintains employee records (N06)")

System(wms, "Warehouse Management System", "Vue + Express + MySQL. Bearer token.")

System_Ext(email, "Email", "Forgot-password codes (N20)")
System_Ext(retailer, "Retailer store", "Does not log in. Warehouse records the store order (N09).")
System_Ext(supplier, "Supplier", "Does not log in. Warehouse records supplier order and receive (N08, N11).")

Rel(sa, wms, "Logs in")
Rel(wm, wms, "Logs in")
Rel(em, wms, "Logs in")
Rel(wms, email, "Sends reset code")
Rel(retailer, wms, "Store order recorded by warehouse")
Rel(supplier, wms, "Goods recorded by warehouse")
```
