# <Subject>: review

| Attribute | Value |
|---|---|
| Subject | <one line> |
| Repositories and commits | <repository `hash`> |
| Review period | <dates> |
| Report version | <n.n> |
| Verified | <date>, `verification.md` |

## 1. Verdict

<Five to eight sentences: the state of the subject, what is sound, where the weaknesses sit, whether it is ready for
what it is meant for. Then the counts: findings per priority.>

## 2. Scope and method

<What was in and out; the passes run; the scans; the dynamic tests; what "Checked" and "Sub-agent" mean. Point to
`scope.md` for detail.>

## 3. Must fix

| ID | Finding | Severity | Verification | Effort |
|---|---|---|---|---|

## 4. Should fix

<Same table.>

## 5. Per pass

<For each of the seven: three to six lines on what was found and what is done well, with the IDs. The detail is in
`passes/` and `findings/`.>

## 6. Done well

| What | Evidence | Proof |
|---|---|---|

## 7. Order of work

<Work packages in order: what first, what can wait, what belongs together. Decisions that are the owner's to make,
each with advice.>

## 8. What did not hold up

<Claims from the draft, from a pass or from the subject's own documents that checking changed. One row each: the
claim, where it stood, what the check showed.>

## 9. Not verified, and why

- <what, and what would settle it>

## 10. Reading guide

| Reader | Read |
|---|---|
| Owner, management | Sections 1, 3 and 7 |
| Lead planning the work | Section 7, `findings-register.csv` |
| Engineer fixing a finding | `findings/<ID>.md` |
| Security or audit | `scope.md`, `scans.md`, `dynamic-tests.md`, `verification.md` |
