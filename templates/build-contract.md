# Build contract and milestone handoff

Fill before implementation. Placeholders are not commands. Keep the filled copy with the task, not in long-term memory. No secrets or real customer data.

## Outcome and authority
- User-visible outcome / smallest viable solution:
- Non-goals:
- Approval reference and exact authorized actions:
- Prohibited actions, data, credentials, production surfaces:
- Risk tier (routine / elevated / high) and extra gates:
- Repo root, base commit, existing dirty/untracked files and their owners:
- Rollback artifact and exact recovery steps:
- Completion budget; time reserved for integration, review, release:

## Discovered project commands
Copy from project docs, manifests, task runners, CI. Read side effects before running.

| Gate | Purpose | Source of command | Exact command + cwd + env | Side effects | Required evidence |
|---|---|---|---|---|---|
| P1 | Read-only preflight | TO DISCOVER | NOT RUNNABLE | none | runtime, deps, status, baseline failures |
| F1 | Fast affected checks | TO DISCOVER | NOT RUNNABLE | local only | exit code, log, test count |
| R1 | Full release checks | TO DISCOVER | NOT RUNNABLE | per risk | full suite, integration, security scan |

- Baseline failures that existed before this work:
- Base collected count, test inventory, and collection conditions:
- Candidate collected count must be >= base; fail on unwaived test deletions or new skips:
- Independent gate runner owner (not the builder):
- Missing prerequisites and approved resolution:
- Security scan surfaces; known vulnerabilities (target: zero):

## Acceptance
| ID | Observable result | Test or probe | Evidence + exit | Status |
|---|---|---|---|---|
| A1 | TO DEFINE | NOT RUNNABLE | none | NOT VERIFIED |

## Shared interfaces
- Interface version and fixture owner:
- Synthetic fixture paths:
- Cases covered: healthy, rejected/denied, missing, null/empty, boundary, stale:
- Exact field types and representations (e.g. epoch number vs ISO string):
- First real end-to-end slice and expected result:
- UI checkpoint, if any; simulated boundaries labeled as simulated:

## Parallel lanes
| Lane | Depends on | Worktree / branch / base | Write paths | Deliverable + check | Status |
|---|---|---|---|---|---|

- Worker cap actually available:
- Parent-owned shared files and long-running processes:
- Contract change protocol: pause dependent lanes, revise contract and tests, reissue; independent lanes continue.

## Review and release plan

- Threat model: assets, trust boundaries, assumed access, out-of-scope cases:
- Pass 1 — Basics: real happy path, flags, packaging, defaults, copy, and needless complexity:
- Pass 2 — Security and edge cases: start only after Pass 1 passes; list required review and probes:
- At most two autonomous fix rounds for realistic MEDIUM-or-higher findings; freeze LOWs in backlog. After the cap, ship only if required gates pass and residuals are documented and acceptable; otherwise hold and escalate one owner design question.
- Handoff and review facts (numbers, metrics, status): command + commit + observation time, or `file:line` + commit; otherwise mark UNVERIFIED.
- Exact-tip release verification gates (tests, review, required live checks):
- Separate closeout items (housekeeping and inventory, not release gates):

## Milestone handoff (update when state changes)
- Current commit / artifact identity:
- Dirty paths and owners:
- Acceptance IDs passed, with evidence:
- Open failures and accepted review findings:
- Required reviews pending:
- Remaining approvals, rollback, next exact command:
- Time used / blocked / remaining:
