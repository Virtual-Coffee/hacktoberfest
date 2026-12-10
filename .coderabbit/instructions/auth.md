---
id: auth
paths:
  - 'lib/auth.ts'
---

Security-critical. `role` and `orgRoleSyncedAt` must stay `input: false`. Do not introduce BETTER_AUTH_URL; the base URL comes from the allowedHosts allowlist. Never hard-code secrets or expose them through `NEXT_PUBLIC_*` variables.
