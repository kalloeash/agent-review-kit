# Briefs

One prompt per task. Fill the blanks marked `<...>` and send the common frame plus the brief of the pass. A brief is
the only context the agent has: give it paths, not folders to explore, and the scan results that belong to its pass.

| File | Task |
|---|---|
| `pass-common.md` | The frame every pass gets: rules, finding format, what to hand back |
| `01-identity-and-access.md` to `07-process-and-governance.md` | The seven passes |
| `scans.md` | Triage of the scanner output |
| `dynamic-tests.md` | Tests against the running instance |
| `refute.md` | The independent check of the draft report |

Model: the cheapest that does the task well. Passes and triage run well on a mid-size model; the lead check and the
report stay with the lead.
