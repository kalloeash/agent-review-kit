# Tools

Every scanner runs from its container image at a pinned version, so the only things to install are Docker and Node.js
(for jscpd, which runs through `npx`). Raw output goes to `reviews/<subject>/evidence/`; each command that was run is
copied into `evidence/COMMANDS.md` with the date.

Status of each command is in the last column, last checked on 05-12-2026 with the versions shown:

| Status | Meaning |
|---|---|
| Ran | The command was run as written and produced its output file |
| Starts | Only the image and its version or help were checked; the command itself is not yet verified |
| Not run | Not yet verified; check it on a disposable instance before relying on it |

Check a command again when a version changes.

## Set up

```bash
REPO=<path to the clone>                       # read only
COMMIT=<full commit hash from scope.md>
SRC=<scratch folder>/src                       # clean export, outside the workspace
OUT=<workspace>/reviews/<subject>/evidence
mkdir -p "$SRC" "$OUT"/{secrets,sast-sca,iac,containers,quality,dast}
git -C "$REPO" archive "$COMMIT" | tar -x -C "$SRC"
```

## Any project

| Purpose | Tool and version | Command | Status |
|---|---|---|---|
| Secrets in history | gitleaks 8.30.1 | `docker run --rm -v "$REPO:/repo:ro" -v "$OUT/secrets:/out" ghcr.io/gitleaks/gitleaks:v8.30.1 git /repo --report-format json --report-path /out/gitleaks-history.json --redact --exit-code 0` | Ran |
| Secrets in the tree | gitleaks 8.30.1 | `docker run --rm -v "$SRC:/src:ro" -v "$OUT/secrets:/out" ghcr.io/gitleaks/gitleaks:v8.30.1 dir /src --report-format json --report-path /out/gitleaks-tree.json --redact --exit-code 0` | Ran |
| Dependencies, secrets, misconfiguration | Trivy 0.73.0 | `docker run --rm -v "$SRC:/src:ro" -v "$OUT/sast-sca:/out" -v trivy-cache:/root/.cache aquasec/trivy:0.73.0 fs --scanners vuln,secret,misconfig --format json --output /out/trivy-fs.json --quiet /src` | Ran |
| Bill of materials | Trivy 0.73.0 | Same as above with `fs --format cyclonedx --output /out/sbom.cdx.json --quiet /src` | Ran |
| Dependencies, second source | OSV-Scanner 2.7.0 | `docker run --rm -v "$SRC:/src:ro" -v "$OUT/sast-sca:/out" ghcr.io/google/osv-scanner:v2.7.0 scan source -r /src --format json --output /out/osv.json` | Ran |
| Static analysis | Semgrep 1.185.0 | `docker run --rm -v "$SRC:/src:ro" -v "$OUT/sast-sca:/out" semgrep/semgrep:1.185.0 semgrep scan --config p/default --config p/secrets --config p/owasp-top-ten --metrics off --json --output /out/semgrep.json --quiet /src` | Ran |
| Infrastructure code, pipelines, Dockerfiles | Checkov 3.3.10 | `docker run --rm -v "$SRC:/src:ro" -v "$OUT/iac:/out" bridgecrew/checkov:3.3.10 -d /src --output json --output-file-path /out --soft-fail --quiet > /dev/null` | Ran |
| Dockerfile rules | hadolint 2.15.1 | `docker run --rm -i hadolint/hadolint:v2.15.1 < "$SRC/<path>/Dockerfile" > "$OUT/containers/hadolint-<name>.txt"` | Ran |
| Built images | Trivy 0.73.0 | `docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$OUT/containers:/out" -v trivy-cache:/root/.cache aquasec/trivy:0.73.0 image --format json --output /out/trivy-image-<name>.json <image>` | Starts |
| Duplication | jscpd 5.4.3 | `npx --yes jscpd@5.4.3 "$SRC" --reporters json --output "$OUT/quality/jscpd" --silent` | Ran |

Notes:

- Semgrep fetches its rule packs from the registry; `--metrics off` keeps it from sending anything about the code.
  Add the pack of the language and framework in use (for example `p/csharp`, `p/typescript`, `p/python`,
  `p/dockerfile`). Rules written for the project during the review go in `reviews/<subject>/tests/semgrep/`.
- `--redact` keeps secret values out of the gitleaks report. Never switch it off.
- Trivy and OSV overlap on purpose: a package both report is solid, a package one reports is checked by hand.

## Per stack

Run with the project's own toolchain, at the versions the project pins.

| Stack | Purpose | Command |
|---|---|---|
| JavaScript, TypeScript | Advisories | `pnpm audit --json` or `npm audit --json`, once for all and once for production only |
| | Types and lint | `tsc --noEmit`; ESLint with type-aware rules |
| | Unused code | knip |
| | Module boundaries | dependency-cruiser |
| .NET | Advisories | `dotnet list package --vulnerable --include-transitive --format json` |
| | Outdated | `dotnet list package --outdated --format json` |
| | Analyzers and format | `dotnet build -warnaserror` with the built-in analyzers; `dotnet format --verify-no-changes` |
| Python | Advisories | `pip-audit` |
| Go | Advisories | `govulncheck ./...` |
| Java, Kotlin | Advisories | OWASP Dependency-Check, or the build tool's own audit |
| Any other | | Add its package audit, its linter, an unused-code tool and an architecture check here before the review starts |

Commands that need restored packages (such as the .NET ones) run on a build copy of the export, not on the clean
export.

Always also run the project's own scripts: build, type check, lint, every test suite. A script that passes because it
runs nothing is a finding.

## Infrastructure code, per platform

| Platform | Tool | Use |
|---|---|---|
| Terraform, OpenTofu | `terraform validate`, tflint | Does it compile; linter warnings |
| Azure, Bicep | Bicep CLI: `az bicep build --file <main>`; PSRule for Azure | Does it compile; security baseline per environment |
| AWS CloudFormation | cfn-lint; cfn-guard | Does it compile; security baseline per environment |
| Kubernetes, Helm | `helm lint`, kubeconform | Do the manifests validate against the schema |
| Other | The platform's own validator and policy tool | Same two questions: does it compile, does it meet the baseline |

Checkov in the "any project" table also covers most of these formats.

## Dynamic tests

Only against a disposable instance built from the reviewed commit (`rules/review.md`, rule 24).

| Purpose | Tool and version | Command | Status |
|---|---|---|---|
| Passive scan of a web front or API | OWASP ZAP 2.17.0 | `docker run --rm -v "$OUT/dast:/zap/wrk" ghcr.io/zaproxy/zaproxy:2.17.0 zap-baseline.py -t <url> -J zap-baseline.json -r zap-baseline.html -I` | Not run |
| Active scan of an API from its description | OWASP ZAP 2.17.0 | Same image with `zap-api-scan.py -t <openapi url or file> -f openapi -J zap-api.json` | Not run |
| Fuzzing from an OpenAPI document | Schemathesis 4.35.0 | `docker run --rm -v "$OUT/dast:/out" schemathesis/schemathesis:4.35.0 run <openapi url> --url <base url> -H "<auth header>" --report junit --report-dir /out` | Starts |
| Load | k6 2.4.0 | `docker run --rm -i -v "$OUT/dast:/out" grafana/k6:2.4.0 run --summary-export /out/k6-summary.json - < tests/load/<script>.js` | Starts |
| Authorisation matrix, abuse cases | Scripts written for the subject | In `reviews/<subject>/tests/`; one script per test case, named after it | |
| Database checks as the runtime role | The database's own client | Queries in `reviews/<subject>/tests/sql/` | |
| Browser proof, accessibility | Playwright, axe | Only when a finding needs a browser to show it | |

On a host that is not Linux, a container reaches the instance on the host through `host.docker.internal`.

## Live platform and records, read only

Passes 5 and 7 read the live side when access exists. The commands depend on the platform and belong in the
workspace (for example `platform.md` beside `reviews/`), not in the kit. What to fetch, whatever the platform:

| What | For |
|---|---|
| Resource inventory with network exposure, public endpoints, firewall rules | Pass 5 |
| Identities, role assignments, secrets with their end dates (never values) | Passes 1 and 5 |
| Change log of the platform for the review window | Pass 5 |
| Request logs: counts per route and status, never bodies or tokens | Passes 1 and 3, to test whether a weakness was used |
| Branch policies with their revision history | Pass 7 |
| Pull requests with votes, comments, policy evaluations and bypasses | Pass 7 |
| Pipeline definitions, runs, approvals and who gave them | Passes 5 and 7 |
| Audit log of the code host: permission changes, policy changes | Pass 7 |
| Tickets with comments and field history | Pass 7 |
