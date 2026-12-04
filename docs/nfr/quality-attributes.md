# Quality attributes

How good this warehouse system should be.

| Status | Meaning |
|--------|---------|
| Accepted | We keep this |
| Accepted (minimal) | Thin bar only |
| Deferred | Written down for later |
| Out of scope | We are not building this |

| Attribute | Target | Approach | How we verify | Status | Links |
|-----------|--------|----------|---------------|--------|-------|
| **Security** | Protected `/api` routes need a Bearer token. Only System Administrator, Warehouse Manager, and Employee Manager log in. | bcrypt password hash; JWT + Session | Unauthorized cases in N20 and other features | Accepted | [ADR-0002](../adr/0002-security-architecture.md) |
| **Reliability** | Happy path writes in the Gherkin tests succeed | Feature specs | `npm test` when the app is built | Deferred | |
| **Availability** | One lab or demo host | One Express process | | Out of scope | |
| **Performance** | Fine for a class demo on localhost | No cache layer | | Deferred | |
| **Observability** | Errors logged | Winston + Morgan | Log files under `backend/logs/` | Accepted (minimal) | [ADR-0006](../adr/0006-node-express-api.md) |
| **Usability** | Login, then warehouse work from the role menu | Vue + Vuetify screens | Pictures in `docs/ui/` | Deferred | [ADR-0004](../adr/0004-vue-frontend-framework.md) |
| **Accessibility** | Readable labels on the main forms | Vuetify defaults | | Deferred | |
| **Internationalization** | English only | | | Out of scope | |
| **Maintainability** | Gherkin mapped to FRs | Feature files in `docs/features/` | Review the spec set | Accepted | |
