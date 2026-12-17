# Pass 2: data

Prefix: DA. Goal: is the data kept apart, kept whole and kept no longer than needed.

Questions
- How is one tenant, entity or customer kept from another's data: separate stores, row rules, filters in code? Where
  can that be bypassed?
- Migrations: can each run twice, run on a large table, and be rolled back? What is dropped, and was it checked?
- Database roles and grants: what can the runtime role do that it does not need?
- Personal data: which tables and columns, who can read them, where do they leave the system (logs, exports, mail)?
- Secrets and credentials in tables, connection strings, seed data.
- Integrity: constraints, transactions around multi-step changes, concurrent writers, money and time handling.
- Audit trail: what is recorded, can the actor change it?
- Backups, retention, deletion on request.

Where to look: migrations in order, schema, data access layer, raw queries, seed and import scripts, stored
procedures and functions that run with elevated rights, logging configuration.

Use: scan hits on SQL built from strings and on secrets.
