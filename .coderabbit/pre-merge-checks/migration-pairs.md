---
id: migration-pairs
name: Migration pairs
paths:
  - 'db/schema/**'
  - 'db/.drizzle/**'
  - 'netlify/database/migrations/**'
mode: warning
report: coderabbit
---

Review path filters hide db/schema/auth.ts and the files in db/.drizzle/, so list the changed files with git against the pull request base.

Fail if any of these holds, and name the file:

- A file in db/schema/ changes the database shape (a table, column, enum, index, constraint or default) without both a new db/.drizzle/ folder holding migration.sql and snapshot.json, and a new netlify/database/migrations/ folder holding migration.sql. Type-only, comment and relation-helper edits do not change the shape.
- A migration.sql or snapshot.json that exists on the base is edited, renamed or deleted.

Otherwise pass.
