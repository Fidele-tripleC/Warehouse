# C4 Level 2 - Containers

Stack: Vue 3 + Vuetify, Express, Sequelize, MySQL.

```mermaid
C4Container
title Warehouse Management System — containers

Person(sa, "System Administrator")
Person(wm, "Warehouse Manager")
Person(em, "Employee Manager")

System_Boundary(wms, "Warehouse Management System") {
    Container(web, "Web app", "Vue 3, Vuetify 4, Axios, Vite", "Screens in the browser. Calls /api. Stores the Bearer token after login.")
    Container(api, "API", "Node, Express, Sequelize", "REST JSON. Authorization: Bearer. Errors: { message }. Routes under /api.")
    ContainerDb(db, "Database", "MySQL", "Users, company, warehouse, orders, stock, routes.")
}

System_Ext(email, "Email", "Forgot-password codes")

Rel(sa, web, "HTTPS")
Rel(wm, web, "HTTPS")
Rel(em, web, "HTTPS")
Rel(web, api, "JSON /api")
Rel(api, db, "SQL")
Rel(api, email, "Send reset code")
```

Dev ports: frontend **8082**, API **3200**.
