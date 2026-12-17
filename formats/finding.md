# <ID>: <title that states the defect>

| Attribute | Value |
|---|---|
| Pass | <1 to 7, with its name> |
| Priority | Must fix / Should fix / Nice to have / Nitpick |
| Severity | Critical / High / Medium / Low / Info |
| CVSS | <version, score and vector (3.1 or 4.0); only for exploitable application weaknesses> |
| Weakness | <CWE; only for security findings> |
| Affected component | <service, module, route, resource> |
| Location | `<file>:<lines>` at commit `<short hash>` |
| Verification | Confirmed against a running instance / Confirmed by tool or platform check / Established by reading / Not reproduced |
| Proof | Checked / Sub-agent |
| Effort | Small / Medium / Large |
| Related findings | <IDs> |
| Status | Open |

## Summary

<Two or three sentences: who can do what, or what does not work.>

## Description

<What the code or the configuration does, with the lines that show it.>

## Consequence

<Preconditions, the path step by step, the result. For engineering findings: what it costs the team.>

## Compensating controls

<What was looked for, what was found, and why it does or does not cover this.>

## Evidence

<The test case or the evidence file, and the command.>

## Recommendation

<The smallest change that closes it. Then, if useful, the better change.>

## How to check the fix

<The test or scan that goes from fail to pass.>
