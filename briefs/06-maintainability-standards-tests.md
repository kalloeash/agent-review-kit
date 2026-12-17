# Pass 6: maintainability, standards and tests

Prefix: MT. Goal: can a team that did not write this own it and change it safely.

Questions
- Structure: are the module boundaries real? Which dependencies cross them?
- Size and complexity: the largest files and functions, and whether size follows from the problem.
- Duplication: what is copied, and which copy has drifted?
- Standards: the project's own written rules, and where the code does not follow them. Typing, lint, formatting.
- Tests: what is tested, at which level, against what (real services or stand-ins)? What runs in the pipeline? Which
  tests can never fail?
- The riskiest code with the least test cover.
- Documentation: does it describe what is there, or what was planned? Statements that claim a control that does not
  exist.
- Leftovers: dead code, unused dependencies, commented-out blocks, TODOs that mark a known defect.

Where to look: the whole tree by size and by churn, test projects, the pipeline's test steps, README and design
documents compared with the code.

Use: duplication, unused-code, lint and architecture tool output; test run summaries.
