# ADR-0008: Sequelize ORM

**Status:** Accepted  
**Date:** 2026-11-18  
**Author:** Fidele Hakizimana

## Context

Tables (company, warehouse, order lines, route stops) need a mapping from Node to MySQL.

## Decision

Use Sequelize with mysql2. Models live under `backend/app/models` when features are implemented.

## Consequences

### Positive

- Associations match the feature data models.
- Less raw SQL for class work.

### Negative

- Must register each model as a feature is built.

## Alternatives considered

| Option | Why not |
|--------|---------|
| Raw SQL only | More typing |
| Prisma | Not in the class kit |

## Related

- ADR-0003 MySQL
- Feature data model sections
