---
id: admin-access-gates
name: Admin access gates
paths:
  - 'pages/api/admin/**'
mode: warning
report: coderabbit
---

Every route handler under pages/api/admin/ that this pull request adds or changes must call `requireAdmin()` from util/requireAdmin.ts and return if it yields null, before it reads or writes data. The client-side AdminGate does not count as a gate.

Fail if a handler is ungated or ignores a null result, and name the file. Otherwise pass.
