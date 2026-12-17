# Commands behind the evidence of <subject>

One row per file in this folder. Raw output is never edited; a refresh is a new file with a new date.

| File | Date | Command or steps | Notes |
|---|---|---|---|
| `secrets/gitleaks-history.json` | <dd-mm-yyyy> | <the exact command> | <version; values redacted> |

Clean export: `git -C <clone> archive <hash> | tar -x -C <scratch>/src`.

No secret values in this folder. Reports of secret scanners are written with redaction on.
