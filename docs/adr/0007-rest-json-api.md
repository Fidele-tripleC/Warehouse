# ADR-0007: REST JSON API

**Status:** Accepted  
**Date:** 2026-11-18  
**Author:** Fidele Hakizimana

## Context

The browser and the server must agree on how to send company, orders, and stock.

## Decision

Use REST over HTTP. Bodies and errors are JSON. Errors use `{ "message": "..." }`. Protected routes expect a Bearer token.

## Consequences

### Positive

- Feature API tables can map to HTTP methods.
- Easy to test with HTTP tools.

### Negative

- Not GraphQL. Each resource has its own routes.

## Alternatives considered

| Option | Why not |
|--------|---------|
| GraphQL | Extra layer, not in the kit |
| XML | Specs already show JSON |

## Related

- API sections in `docs/features/`
