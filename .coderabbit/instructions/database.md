---
id: database
paths:
  - 'netlify/database/migrations/**'
  - 'db/schema/app.ts'
---

Netlify applies the migrations in netlify/database/migrations on deploy; drizzle-kit only authors the SQL. Never suggest running drizzle-kit migrate or push.

Schema changes in db/schema/app.ts need a matching new migration (README "Changing the database schema"). Never edit an existing migration, only add new numbered ones.

Flag destructive or locking changes (DROP, NOT NULL without a default, non-concurrent index) and any mismatch between a migration and db/schema/app.ts.
