# Pass 7: process and governance

Prefix: PG. Goal: can one person take a change to production alone, and would anyone notice.

This pass reads the records around the code. It needs the exports named in `tools.md` under "Live platform and
records". Without them it covers only what the repository shows, and says so.

Questions
- Branch policies per repository and branch: reviewers required, does the author's own vote count, build validation,
  who may bypass. Read the revision history: who set each rule and when.
- Pull requests: the percentage approved by someone other than the author, time from opening to merging, size, comments by
  people. Give the same numbers for a period before, as the baseline.
- Bypasses, direct pushes, policies switched off: how often, by whom, with what reason.
- Deployments: who starts and who approves; is a different approver required?
- Permissions: who can change policies, pipelines and service connections; changes people made for themselves.
- Ownership: things that work only while one named person is present (an approver, an owner of a hook or a rule).
- Decisions: where are they recorded, are they reversed without a record?
- Tickets: is the work traceable from ticket to change to release? Who writes, who answers?
- Use of AI in building: what the records state about it, and what checks stand between generated work and
  production.

Fairness, for this pass above all: `rules/review.md` rules 14 to 19. State what the rules in force allowed before
calling anything a breach, and count every party the same way.

Use: exports of policies with revisions, pull requests with threads and policy evaluations, the audit log, pipeline
runs and approvals, tickets with history.
