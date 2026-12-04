# ADR-0004: Vue 3 frontend

**Status:** Accepted  
**Date:** 2026-11-18  
**Author:** Fidele Hakizimana

## Context

Staff use the system in a browser: login, lists, add and edit forms.

## Decision

Build the UI with Vue 3, Vite, vue-router, and Axios. Dev URL is `http://localhost:8082`.

## Consequences

### Positive

- One app for all roles.
- Screens in `docs/ui/` can be built as Vue views later.

### Negative

- Not a phone app.

## Alternatives considered

| Option | Why not |
|--------|---------|
| Plain HTML only | Harder to keep login and lists in sync |
| React | Class stack is Vue |

## Related

- [docs/ui/](../ui/)
