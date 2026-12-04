# ADR-0002: Security architecture

**Status:** Accepted  
**Date:** 2026-11-18  
**Author:** Fidele Hakizimana

## Context

Company, warehouse, stock, and orders must not be open to anyone on the network. Retailers and suppliers send work outside the app.

## Decision

- Log in with email and password (see N20).
- Roles: System Administrator, Warehouse Manager, Employee Manager.
- Passwords hashed with bcryptjs.
- API uses `Authorization: Bearer` with a JWT and a Session row (24 hours).
- Retailers and suppliers do not get a login. The warehouse records store orders (N09) and receive (N11).
- This is one warehouse company. `company_id` is on company, warehouse, and user. Orders store `warehouse_id`. Route stops store the store (`customer_id`) and the order.

## Consequences

### Positive

- Screens after login can be limited by role.
- Password hashes are not returned on login.

### Negative

- A store cannot look up its own order in this app.

## Alternatives considered

| Option | Why not |
|--------|---------|
| No login | Anyone could change stock |
| Retailer portal | Out of scope |

## Related

- [N20 Authentication](../features/feature_20_authentication.md)
