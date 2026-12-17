# Pass 3: application logic

Prefix: AL. Goal: do the endpoints and business rules do what the product promises, under error and under load.

For a large subject this pass runs once per module group: <modules for this run>.

Questions
- For each entry point: who may call it, what does it validate, what does it change, what does it return?
- Business rules: where does each live, and can a different route reach the same change without it?
- State machines and lifecycles: which transitions are possible that should not be?
- Errors: what is swallowed, what is answered as success, what leaks detail to the caller?
- Concurrency: two callers at once, retries, idempotency, queues and background jobs.
- Limits: unbounded lists, payload sizes, timeouts, memory use on large input.
- What is written to logs: tokens, passwords, personal data.
- Dead code and leftovers of removed features that still answer.

Where to look: controllers or handlers, services, commands and queries, background workers, message handlers,
synchronisation code.

Use: scan hits in these modules; the list of routes when one was generated.
