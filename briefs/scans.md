# Brief: triage of the scans

```
Triage the scanner output for <subject>. Work only from local files. Do not edit existing files.

Raw output: <workspace>/reviews/<subject>/evidence/ (see COMMANDS.md there for what produced each file).
Code: <path to the clean export>, commit <hash>.

Write exactly one file: <workspace>/reviews/<subject>/scans.md.

For every hit, or every group of the same rule:
- Tool, rule, count, the files
- Verdict: Valid / False positive / Not applicable, with the reason read in the code
- For a vulnerable package: is the vulnerable function reachable here? Is it a production or a development
  dependency? The fixed version.
- For a secret: file and line only, never the value. Is it a real credential, a placeholder, an identifier?
- Which pass it belongs to (1 to 6)

Also report: which tools produced nothing and whether that is believable (did the tool parse the files at all?), and
the project's own build, lint and test scripts: which ran, which ran nothing.

Your final message: counts per tool and verdict, then every Valid hit above Low in one line each.
```
