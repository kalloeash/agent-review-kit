# Pass 4: client and contracts

Prefix: CC. Goal: is the client safe to run in a browser or on a device, and do the parts agree on what they exchange.

Questions
- Input validation: what is validated only in the client? Do server and client share one schema or two that drift?
- Output handling: where does user content reach HTML, a template or a document without escaping?
- Content security policy, security headers, cookie flags, cross-origin settings, the web server configuration.
- What does the client store locally, and what does it put in a URL?
- Contracts between components: versioning, breaking changes, fields that one side sends and the other ignores.
- Third-party scripts and assets, how they are loaded and pinned.
- Accessibility basics where the product claims them.
- Error and loading states that hide a failure from the user.

Where to look: the client's API layer, forms, rich text and file handling, the web server configuration, shared
contract or schema packages, API descriptions.

Use: scan hits in client code and web server configuration.
