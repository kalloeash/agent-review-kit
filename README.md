# Review kit

A method for running a comprehensive review of a software project with an AI coding agent: security first, then
maintainability, delivery and the way the team works. The kit gives the agent the steps, the prompts, the rules of
proof and the output formats; the model does the reading, the user decides the scope and accepts the result.

It works best with an agent that can read files, run shell commands and start sub-agents, such as Claude Code. The
skills in `skills/` follow the Claude Code skill format; any other agent can read the same files as plain instructions.

> **Use only with permission.** Scans and dynamic tests, including active scans, fuzzing and load tests, may only be
> run against systems you own or have written permission to test, and only against a disposable instance
> (`rules/review.md`, rules 24 and 25). The kit is provided as is, without warranty; see `LICENSE`.

## What it runs

Seven passes, each a scoped read of the whole project from one angle:

| # | Pass | Brief |
|---|---|---|
| 1 | Identity and access | `briefs/01-identity-and-access.md` |
| 2 | Data | `briefs/02-data.md` |
| 3 | Application logic | `briefs/03-application-logic.md` |
| 4 | Client and contracts | `briefs/04-client-and-contracts.md` |
| 5 | Infrastructure, delivery and supply chain | `briefs/05-infrastructure-delivery-supply-chain.md` |
| 6 | Maintainability, standards and tests | `briefs/06-maintainability-standards-tests.md` |
| 7 | Process and governance | `briefs/07-process-and-governance.md` |

Around the passes, three things that are not passes:

| What | Brief |
|---|---|
| Automated scans | `briefs/scans.md`, commands in `tools.md` |
| The running system and dynamic tests | `briefs/dynamic-tests.md` |
| The refuter: a fresh agent that tries to break the report | `briefs/refute.md` |

## Requirements

- An AI coding agent with file access and a shell.
- Git, Docker (every scanner runs from a pinned image) and Node.js (for `npx jscpd`).
- Read access to the repositories under review. Read-only access to the platform and records is optional; without it
  passes 5 and 7 cover only what the repository shows.

## Quick start

1. Make an empty workspace folder **outside** every repository under review. A review never writes into the code it
   reviews.
2. Copy this kit into it as `review-kit/`.
3. With Claude Code: copy `review-kit/skills/*` to `<workspace>/.claude/skills/`. Install them per workspace, not in
   the user-wide skills folder, where they would be offered in every project.
4. Start the agent in the workspace and give it the request in your own words, for example:

   ```
   Review <repository path or URL> with the review kit in review-kit/. Start with review-kit/skills/review-start/SKILL.md.
   ```

5. The agent asks the scope questions (`skills/review-start/SKILL.md`), writes `reviews/<subject>/scope.md` and waits
   until you accept it. Then it follows `method.md`, asking you only for decisions.

Outputs go to `reviews/<subject>/`, one folder per subject (a repository, or a group of repositories that ship
together). If you keep the workspace in git, keep it private: the evidence describes weaknesses of the reviewed system.

## Contents

| Path | Holds |
|---|---|
| `method.md` | The eight steps, each with its exit condition |
| `tools.md` | Every tool with its pinned version and exact command |
| `rules/review.md` | Proof, rating scales, counting, fairness, evidence, safety of tests |
| `briefs/` | One prompt per pass and per supporting task, with blanks to fill |
| `formats/` | The shape of every output: scope, finding, register, report, verification, commands |
| `skills/` | Three skills that load the method only when it is needed |

## Layout of the outputs

```
<workspace>/
  review-kit/                    this kit
  platform.md                    optional: how to reach live systems read only
  reviews/
    README.md                    index of the subjects, with status
    <subject>/
      scope.md                   what is reviewed, at which commit, what is out
      scans.md                   triage of every scanner hit
      passes/01-...md to 07-...md  one file per pass
      dynamic-tests.md           test cases, results, how to re-run
      findings/<ID>.md           one file per finding above Nice to have
      findings-register.csv      every finding, one row
      report.md                  the report for the reader
      verification.md            the refuter's result
      evidence/                  raw tool output, never edited; COMMANDS.md beside it
      tests/                     scripts written for the dynamic tests
```

## License

MIT, see `LICENSE`.
