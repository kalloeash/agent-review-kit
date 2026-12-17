# Rules for a review

These come on top of any working rules of the agent or the workspace. Where they differ, the stricter one holds.

## The object

1. A review is of a fixed state: one commit per repository, named in the scope file. Line numbers refer to it.
2. The review lives outside the code it reviews. Nothing is written into a reviewed repository, not even an untracked
   file.
3. Every system is read only: list, show, get, query. No create, update, delete, comment, run or role change.
4. Scans run on a clean export of the commit, not on a working copy with local changes.

## Proof

5. Every finding carries two values.
   - Verification: how it was established. "Confirmed against a running instance", "Confirmed by tool or platform
     check", "Established by reading", or "Not reproduced".
   - Proof: who saw the record. "Checked" when the lead read the record or ran the test; "Sub-agent" when it rests
     on a pass report that was not reread.
6. Evidence is saved at the moment of the claim: the output file and the command in `evidence/COMMANDS.md`. A claim
   whose evidence was only seen on screen is not proven.
7. A number comes with its definition: what was counted, from which file, with which filter. Two numbers for the same
   thing in two places is a defect in the report.
8. A scanner hit is not a finding. It becomes one after triage: is it reachable, is there a compensating control.
9. What could not be checked is listed with the reason. It is not left out and not presented as a risk.

## Rating

10. Priority is the action and is the primary rating.

| Priority | Meaning |
|---|---|
| Must fix | Exploitable weakness, a control the organisation relies on that does not work, or a defect that prevents safe build, deployment or operation |
| Should fix | Real risk or defect with preconditions or limited impact, or a gap against the project's own rules |
| Nice to have | Hardening or maintainability gain with low direct risk |
| Nitpick | Style, wording, a choice recorded for awareness |

11. Severity is the risk.

| Severity | Meaning |
|---|---|
| Critical | Exploitable by an outsider or an ordinary user for data of others, more rights, bypass of sign-in or code execution |
| High | Large impact with modest preconditions, or a key control missing. For engineering: blocks safe ownership |
| Medium | Gap in defence in depth, or impact limited by other controls |
| Low | Hardening |
| Info | Observation |

12. Where priority and severity differ, the finding says why.
13. Effort: Small (under half a day), Medium (half a day to two days), Large (more). Re-testing is not included.

## Fairness

14. Before something is called a breach, check what the rules in force allowed, and who set them and when.
15. Before something is called new, check how it was before. A pattern needs its baseline.
16. Apply the same standard to every party, including whoever commissioned the review.
17. Look for the compensating control before reporting, and for the recorded reason before judging a decision.
18. Record what is done well, with the same proof as what is wrong.
19. Findings are about the work and the controls. A person is named only where the record itself is the evidence.

## Sub-agents and the refuter

20. A pass report is information, not a conclusion. Its findings enter the report after the lead check.
21. An agent that is handed a hypothesis tends to return it confirmed. A pass gets questions, not suspicions.
22. The refuter gets the report and the evidence and the instruction to break it. It does not get the reasoning.
23. Corrections are made in place, and listed once in the report under "What did not hold up".

## Safety

24. Dynamic tests run only against a disposable instance built from the reviewed commit, with made-up data.
25. Scripts that try to crash or flood are marked as such and are never run against a shared environment.
26. Secrets found are never copied: name the file and the line, and compare values by hash.
27. Session files and tokens made during tests are deleted when the test is done.

## People

28. No question goes to a person when the code, the platform or the records can answer it.
29. Open points for the user are decisions only, short, each with advice.
