# Common frame for a pass

Send this first, then the brief of the pass.

```
You are doing one pass of a review of <subject>. Work only from local files. Do not call any remote system, do not
fetch or pull, and do not edit any existing file.

Code: <path to the clean export>, commit <hash>. Line numbers refer to this commit.
Scan results for your pass: <paths in evidence/>.
Platform exports for your pass, if any: <paths>.
Files that belong to other passes and are not yours: <paths>.

Write exactly one file: <workspace>/reviews/<subject>/passes/<nn>-<name>.md. Do not commit.

How to work
- Trace each concern end to end, from the entry point to where the data rests, before you report it.
- Before reporting, look for the compensating control: a check elsewhere, a platform setting, a test.
- A scanner hit is a lead, not a finding. Say whether it is reachable.
- Record what is done well with the same precision as what is wrong.
- If you meet a secret, do not copy it. Give file and line.
- No question for a person when the code can answer it.

Each finding, in this shape
- Working ID: <prefix>-W<nn>
- Title: one line that states the defect, not the topic
- Priority: Must fix / Should fix / Nice to have / Nitpick
- Severity: Critical / High / Medium / Low / Info
- Location: file:line, one or more
- Description: what the code does, with the lines that show it
- Consequence: who can do what, under which preconditions
- Compensating controls: what you looked for and what you found
- Recommendation: the smallest change that closes it
- Confidence: Read in code / Shown by a scan / Likely, with the check that would settle it
- Effort: Small / Medium / Large

File layout
1. Summary: five lines at most
2. Findings, highest priority first
3. Done well
4. Not covered, and why

Your final message: the summary, then one line per Must fix and per High finding, then the counts of the rest. Under
400 words.
```
