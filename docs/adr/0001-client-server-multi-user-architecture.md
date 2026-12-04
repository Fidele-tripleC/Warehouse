# ADR-0001: Client-server, multi-user

**Status:** Accepted  
**Date:** 2026-11-18  
**Author:** Fidele Hakizimana

## Context

Warehouse staff share company, stock, orders, and routes. The browser cannot be the only copy of the data.

## Decision

Use a browser client and a server API. Several users can log in. MySQL on the server holds the real data.

- Client: Vue 3, Vite, Vuetify, Axios  
- Server: Node, Express, Sequelize  
- API path: `/api`  
- Frontend port 8082, API port 3200  

## Consequences

### Positive

- One set of stock and order numbers for the warehouse.
- Login can be checked on the server.

### Negative

- The app needs a running API and database, not only HTML files.

## Alternatives considered

| Option | Why not |
|--------|---------|
| All data in the browser | Two users would not see the same stock |
| Separate program per role | One app with roles is enough |

## Related

- [N20 Authentication](../features/feature_20_authentication.md)
- [C4 context picture](../arch_diagrams/warehouse-c4-context.png)
