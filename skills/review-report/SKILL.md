---
name: review-report
description: Assemble the deliverables of a review from the pass files - findings register, one file per finding, the report with verdict, order of work and what was not verified. Use when the passes and tests of a review are done and the report has to be written or updated.
---

# Writing the review report

Covers step 8 of `review-kit/method.md`. Formats are in `review-kit/formats/`.

1. Collect the findings of the seven pass files, `scans.md` and `dynamic-tests.md`. A scan or test result joins the
   finding of the pass it belongs to; it does not become a second finding.
2. Give final IDs: the prefix of the pass and a number, highest priority first (`IA-01`). Keep a map from working ID
   to final ID in the register's `related` column until the passes are archived.
3. Write `findings-register.csv`: every finding, one row.
4. Write `findings/<ID>.md` for every Must fix and Should fix. Nice to have and Nitpick stay as rows in the register
   and as a list in the pass file.
5. Write `report.md` from the format. The verdict first. Every statement of fact points to a finding ID, an evidence
   file or a source ID.
6. The order of work groups findings into packages a team can pick up, and lists the decisions that are the owner's,
   each with advice.
7. The report is not done before `review-verify` has run and its corrections are in.
8. For more than one subject: update `reviews/README.md` with the verdict per subject and the findings that return
   across subjects.

Write for the reader named in the scope. No names of people in findings unless the record itself is the evidence.
