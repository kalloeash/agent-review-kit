# Method

Eight steps. A step is done when its exit condition holds, not when its work feels finished. Rules that apply to all of
them: `rules/review.md`.

| # | Step | What happens | Exit condition |
|---|---|---|---|
| 1 | Scope | Fill `formats/scope.md` per subject from the user's own words: repositories, the commit of each, components, what is out, which perspectives matter most, who reads the report | `reviews/<subject>/scope.md` exists and the user has accepted it |
| 2 | Access and collection | Reach every system read only. Make a clean export of each commit. Record size: lines, components, endpoints, tables, pipelines | Every system in scope answers a read; what cannot be reached is in the scope file under "Limitations" |
| 3 | Scans | Run the tools of `tools.md` on the clean export and on the built images. Triage every hit | `scans.md` lists every hit as valid, false positive or not applicable, with the reason; raw output is in `evidence/` |
| 4 | Passes | Run the seven passes from `briefs/`, at most two at a time, each with the scan results that belong to it | Seven pass files, each with findings in the fixed format, what is done well, and what was not covered |
| 5 | Running system | Build and start the subject from the same commit on a disposable instance. Test what the passes claim: every Must fix and every High that can be reached | `dynamic-tests.md` lists each test case with result; scripts are in `tests/`; findings are raised, lowered or dropped on the result |
| 6 | Lead check | The lead rereads or reproduces every Must fix and every High, and a sample of the rest. Duplicates are merged, IDs are final | Every finding has a proof value and a verification value; nothing rests on a sub-agent's word alone above Should fix |
| 7 | Refute | A fresh agent gets the draft report and the evidence, not the conclusions, and tries to break it (`briefs/refute.md`) | `verification.md` exists; every "wrong", "overstated" and "missing" row is applied or answered; the report lists what did not hold |
| 8 | Report | Write `report.md` from `formats/report.md`, one file per finding, the register, the order of work | A reader who opens only `report.md` knows the verdict, what to fix first and what was not checked |

## Order and parallel work

- Steps 1 to 3 are done by the lead. Scans can run while the scope is discussed.
- Step 4: two passes at a time. Start with 1 and 2 (they find what the others lean on), then 3 and 4, then 5 and 6.
  Pass 7 needs the platform exports and can run beside any of them.
- A large subject: split pass 3 by module group, one run per group, same brief.
- Step 5 starts as soon as the instance runs; it does not wait for all passes.
- Steps 6 and 7 are never skipped and never merged. The lead check is by the one who wrote the report; the refuter is
  someone who did not.

## More than one subject

Each subject gets its own folder and its own eight steps. Scans and passes of small subjects can share one agent run,
as long as each finding names its subject. When all subjects are done, `reviews/README.md` gets the overall verdict
and the findings that return across subjects.

## After the review

Findings are closed by re-running the test or the scan that showed them. A fix without a re-run stays open. The
scripts in `tests/` are meant to become permanent checks in the project's own pipeline.
