---
id: api-routes
paths:
  - 'pages/api/**'
---

Validate input server-side with zod (util/formSchema.ts) and use util/formApiHandler.ts for form routes.

Routes under pages/api/admin must call requireAdmin (util/requireAdmin.ts); the client AdminGate is not a security boundary. Never return other users' PII to non-admins, and keep sensitive responses uncacheable.
