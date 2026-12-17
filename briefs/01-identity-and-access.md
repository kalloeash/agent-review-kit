# Pass 1: identity and access

Prefix: IA. Goal: can someone get in who should not, or do more than their role allows.

Questions
- Which routes, sockets, jobs and admin paths answer without sign-in? Is that on purpose for each?
- How are sessions and tokens made, stored, refreshed, revoked and logged? What is their lifetime?
- Is every permission checked on the server, per object, and not only per role or only in the client?
- Can a user act on another user's or another tenant's object by changing an identifier?
- Can a user raise their own rights, or approve their own request where two people are required?
- How do machines, devices and services authenticate? Are keys shared, compared safely, bound to the caller?
- Lockout, rate limits, password and PIN storage, recovery flows, single sign-on configuration.
- Are test, debug or example routes and accounts reachable in a release build?

Where to look: authentication middleware and filters, controllers and their attributes, token services, role and
permission tables, the client's route guards (to compare with the server), configuration of the identity provider.

Use: scan hits on authentication and secrets; request-log counts per route when a platform export is given.
