---
name: review-start
description: Set up a comprehensive review of a software project with the review kit - ask the scope questions, subject folder, scope at a fixed commit, clean export, scanner runs and triage. Use when asked to review, assess or audit a repository or a set of repositories.
---

# Starting a review

The kit is in `review-kit/` in this workspace. Read `review-kit/method.md` once; this skill covers steps 1 to 3.

1. Ask the user what the code and the request do not already answer, in one round, each question with a suggested
   answer:
   - Which repositories, at which branch or commit? Which belong together as one subject?
   - What is the review for, and who reads the report?
   - What is out of scope? Which of the seven passes matter most?
   - Which live systems may be read, read only: cloud, code host, tracker? Or none.
   - May a disposable instance be built and tested? Confirm that the user owns the system or has written permission
     to test it. Without that, step 5 is skipped and the scope says so.
2. Per subject, make `reviews/<subject>/` with `passes/`, `findings/`, `evidence/`, `tests/`. Add the subject to
   `reviews/README.md` with status "scope".
3. Copy `review-kit/formats/scope.md` to `reviews/<subject>/scope.md` and fill it: the commit of every repository
   (`git rev-parse`), the size, the components, the user's request in their own words. Show it to the user. Nothing
   runs before the user accepts the scope.
4. Make the clean export in a scratch folder outside the workspace: `git archive <hash> | tar -x`.
5. Run the commands of `review-kit/tools.md`: the "any project" table, then the rows of the stack in use, then the
   project's own build, lint and test scripts. Copy each command into `evidence/COMMANDS.md` as it is run
   (`review-kit/formats/evidence-commands.md`).
6. Triage with `review-kit/briefs/scans.md`. The result is `scans.md`.
7. Start the passes from `review-kit/briefs/`, two at a time, each with `pass-common.md` in front.

Rules that are easy to break here: nothing is written into the reviewed repository; secrets are never copied; every
remote system is read only (`review-kit/rules/review.md`).
