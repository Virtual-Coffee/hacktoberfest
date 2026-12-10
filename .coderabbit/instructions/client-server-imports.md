---
id: client-server-imports
paths:
  - 'util/requireAdmin.ts'
  - 'util/admin.ts'
  - 'util/data.ts'
  - 'util/formApiHandler.ts'
  - 'util/globals.ts'
  - 'util/adminForms.ts'
  - 'util/adminYear.ts'
  - 'util/adminFields.ts'
  - 'pages/**/*.tsx'
  - 'components/**'
---

util/requireAdmin, admin, data and formApiHandler are server-only: they import `@/db` or lib/auth.

Code that reaches the browser may only `import type` from them, `@/db` or lib/auth, or the database driver lands in the client bundle. That covers components, page render code, and the client-safe util/globals, adminForms, adminYear and adminFields.

Value imports are fine in other server-only code: each other, pages/api routes, and code used solely by getServerSideProps.
