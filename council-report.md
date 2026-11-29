# IRS Repository Council Assessment Report

## Target identity
- Repository: Jonathan-Harris1975/IRS (public)
- Default branch: main
- Exact evaluated SHA: c1ab6dfe944803b982597f1f3ae6493aa9e367ce
- Worktree HEAD: c1ab6dfe944803b982597f1f3ae6493aa9e367ce (matches origin/main; exact-head admission confirmed)
- Assessed by: repository-council dispatch via Kilo (kind: repository-council)
- Source Council run: id 46274095755, attempt 1 (Repository Council, conclusion success, event workflow_dispatch, head_sha c1ab6dfe944803b982597f1f3ae6493aa9e367ce)
- This assessment: evidence assessment only. No source_pr, carrier_pr, source_sha or failed_sha applies. No repair PR created, no code altered, no merge or deployment performed.

## Disposition
READY_FOR_COUNCIL_ACCEPTANCE

## CI (deterministic repository CI + ci-gate) — PASS
Workflow: Production verification (ci.yml), run 46219134223, attempt 1, event push, head_sha c1ab6dfe944803b982597f1f3ae6493aa9e367ce, conclusion success.
- Deterministic repository verification: success
- Live redirect target audit: success
- Release gate (exact SHA): success (asserts checked-out commit == GITHUB_SHA and writes release attestation)
- ci-gate: success (aggregate gate enforcing release_gate success)
- Autonomous repair marker gate: skipped (push event; no .autonomy/repair-request-*.md markers introduced)
- Local cross-check at this tree: `npm run verify` (scan:secrets, lint, check, node --test) green — 79/79 tests pass.

## Security — PASS
Workflow: CodeQL (codeql.yml), run 46219134246, attempt 1, event push, head_sha c1ab6dfe944803b982597f1f3ae6493aa9e367ce, conclusion success.
- Analyze (actions): success
- Analyze (javascript-typescript): success
- Analyze (python): success
- CodeQL security alert gate: success (classifies open CodeQL findings against default branch)

Workflow: Security and repository quality (security.yml), run 46219134166, attempt 1, event push, head_sha c1ab6dfe944803b982597f1f3ae6493aa9e367ce, conclusion success.
- Trivy, Gitleaks and actionlint: success (Trivy fs vuln+misconfig HIGH/CRITICAL, ignore-unfixed, exit-code 1; Gitleaks full-history secret scan with exact-fingerprint ignore contract; actionlint incl. seeded-defect rejection proof)
- Lychee link integrity: success
- OpenSSF Scorecard: success
- No security findings dismissed or suppressed; no allowlists broadened.

## Dependency automation — PASS
- socket.yml checked in: triggerPaths limited to package.json, package-lock.json, renovate.json, .github/dependabot.yml; githubApp enabled with dependencyOverviewEnabled and comments/check runs not disabled; issueRules.unresolvedRequire true (no suppression of unresolved imports/dependencies). Behaviour consistent with the checked-in socket.yml.
- autofix.ci (autofix.yml): bound to pull requests only, runs repo-native `npm run lint` first, submits worktree fixes via autofix-ci/action with fail-fast: false — mutates code only when the repository exposes a safe native fixer. No open PRs at this SHA, so no autofix mutation pending.
- renovate.json present; dependency updates flow through repository dependency-management policy; no version choices outside that policy.

## Repair ledger — PASS
- No `.autonomy/` directory and no `.autonomy/repair-requests/` directory or `repair-request-*.md` markers at this SHA.
- No open pull requests at all (gh pr list state open returned empty): no stale repair carrier, no duplicate repair PR, no `autonomy:human-hold` PR, no unresolved `autonomy:repair` PR.
- Kilo not invoked for any lint/format/provider/deployment plumbing failure; this invocation is the classified repository-council assessment only.

## Merge evidence — PASS
- Active ruleset "Native branch PR safety" (id 25557756, enforcement active) on main: blocks deletion and non-fast-forward; required_status_checks (strict) contexts: ci-gate, CodeQL security alert gate, Trivy Gitleaks actionlint, Lychee link integrity, Autonomous repair marker gate, Analyze (actions), Analyze (javascript-typescript), Analyze (python), Trusted autonomy admission.
- Trusted automation and native auto-merge workflow successful at this SHA (multiple runs, e.g. 46235805259 / 46247786081 / 46253564542 success); native_auto_merge.py controller is the sole routine merge authority after exact-head admission; rulesets and required checks remain authoritative.

## Deployment / readiness evidence — PASS
Workflow: IRS Cloudflare Pages deployment watch (pages-deployment-watch.yml), run 46219209908, attempt 1, event workflow_run triggered by successful Production verification push at head_sha c1ab6dfe944803b982597f1f3ae6493aa9e367ce, conclusion success.
- watch job: success — production Pages deployment watched to completion for the exact SHA.
- npm run audit:targets (authorised live redirect target audit) ran as part of the watch.
- Exact-SHA Pages deployment attestation recorded (reports/deployment-attestation.json pattern: repository, sha, workflow_run, service IRS, status production-deployment-and-target-audit-green).

## DAST state — DAST_DISABLED (not executed at this SHA)
- dast.yml (OWASP ZAP full active scan) is workflow_dispatch only; environment Koyeb. No DAST run exists at head_sha c1ab6dfe944803b982597f1f3ae6493aa9e367ce.
- `vars.DAST_ENABLED` could not be independently read (GitHub API 403: Resource not accessible by integration), so DAST_ENABLED=true could not be confirmed.
- Per the council contract: DAST is reported as DAST_DISABLED rather than inventing a pass. No ZAP evidence exists to cite as a pass.

## Remaining risks
1. DAST not executed at this exact SHA and DAST_ENABLED could not be independently verified (403 on repository/environment variables). If the authorised owner intends DAST_ENABLED=true, dispatch the DAST workflow against the authorised HTTPS target and cite the ZAP result here.
2. This assessment token cannot read repository variables/secrets; R2, CF and Koyeb environment configuration was not independently readable. Deployment evidence above relies on the completed Pages deployment watch run.
3. Ruleset "Native branch PR safety" allows admins to bypass (can_admins_bypass: true) and has no required approvals; routine merges still route through native auto-merge with required status checks.

## Conclusion
All verifiable evidence at Jonathan-Harris1975/IRS@main@c1ab6dfe944803b982597f1f3ae6493aa9e367ce is green: CI/ci-gate, CodeQL, Trivy/Gitleaks/actionlint, dependency automation, repair ledger (empty), merge authority/rulesets, and exact-SHA Pages deployment. DAST is DAST_DISABLED/not executed per contract. No repair, PR, merge, or deployment action was taken by this assessment.

Disposition: READY_FOR_COUNCIL_ACCEPTANCE.