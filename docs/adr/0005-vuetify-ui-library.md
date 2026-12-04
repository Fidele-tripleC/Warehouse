# ADR-0005: Vuetify UI library

**Status:** Accepted  
**Date:** 2026-11-18  
**Author:** Fidele Hakizimana

## Context

The warehouse UI needs lists, forms, and buttons that look the same.

## Decision

Use Vuetify 4 and @mdi/font for components and icons.

## Consequences

### Positive

- Forms and tables do not need extra CSS from scratch.

### Negative

- The look is Vuetify's default look.

## Alternatives considered

| Option | Why not |
|--------|---------|
| No UI library | Too much CSS for class time |
| Bootstrap Vue | Not the class library |

## Related

- [docs/ui/](../ui/)
