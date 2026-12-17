---
name: review-verify
description: Verify a review before it is reported - the lead check of every Must fix and High finding, then an independent refuter that tries to break the report, then applying the corrections. Use when a review or audit report is drafted, or when asked to verify, double-check or find gaps in one.
---

# Verifying a review

Covers steps 6 and 7 of `review-kit/method.md`. Both are needed; neither replaces the other.

## Lead check

1. For every Must fix and every High finding: open the file at the stated line, or re-run the test. Set
   Verification and Proof in the finding (`review-kit/rules/review.md`, rule 5).
2. Sample the rest: at least one in five.
3. Save the evidence now, with its command. A check that left no file did not happen.
4. For every number: write down what was counted. Search the report for the same number elsewhere.
5. Run the fairness checks, rules 14 to 19: what did the rules allow and who set them, what was the baseline, what
   is the part of whoever commissioned the review, what is the compensating control, what is done well.
6. Merge duplicates and give final IDs.

## Refuter

1. Start a fresh agent with `review-kit/briefs/refute.md`. Give it the report and the evidence, not your reasoning.
2. When it returns, test each of its rows against the record before applying it.
3. Apply corrections in place. Add each to "What did not hold up" in the report.
4. Fill the "Applied" column of `verification.md`.
5. Fill a gap that can be filled with a read-only check now; list the rest under "Not verified" with what would
   settle it.
