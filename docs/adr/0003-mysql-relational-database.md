# ADR-0003: MySQL relational database

**Status:** Accepted  
**Date:** 2026-11-18  
**Author:** Fidele Hakizimana

## Context

Orders have lines. Routes have stops. Stock belongs to a warehouse. Those are tables with keys.

## Decision

Store data in MySQL. Settings come from `DB_HOST`, `DB_USER`, `DB_PW`, `DB_NAME`. Driver: mysql2.

## Consequences

### Positive

- Matches the class stack.
- Foreign keys fit order lines and route stops.

### Negative

- MySQL must be running for the API.

## Alternatives considered

| Option | Why not |
|--------|---------|
| SQLite only | Not the class database |
| No SQL store | Orders and stock need tables |

## Related

- Data model sections in the feature files
