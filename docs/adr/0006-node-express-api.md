# ADR-0006: Node and Express API

**Status:** Accepted  
**Date:** 2026-11-18  
**Author:** Fidele Hakizimana

## Context

The Vue app needs a server that can read and write warehouse data.

## Decision

Run a Node.js Express API. Default port 3200. Routes hang under `/api`. CORS allows the Vue origin. HTTP logs go through Morgan into Winston.

## Consequences

### Positive

- One process for all feature APIs.
- Matches the class kit.

### Negative

- One server, not microservices.

## Alternatives considered

| Option | Why not |
|--------|---------|
| PHP or Java API | Not the class stack |
| API inside Vue only | Data would not be shared |

## Related

- ADR-0001, ADR-0007
