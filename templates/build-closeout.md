# Build closeout

Fill from real execution. For handed-on numbers, metrics, and status, cite command + commit + observation time, or `file:line` + commit. Without evidence, mark UNVERIFIED.

## Owner decisions (first)
1. Decision needed, recommendation, alternative — or "None".
- Deviations from the contract and why — or "None".

## Verdict
- Release verdict: RELEASE VERIFIED / HOLD / PARTIAL (exact tip; required tests, review, and applicable live checks):
- Closeout status: COMPLETE / CLOSEOUT PENDING (housekeeping and inventory only):
- User-visible result:
- Exact commit and artifact identity:
- Built / tested / reviewed / deployed / live-verified (each separately):
- Acceptance IDs: passed / failed / not exercised (list every ID):
- Unresolved release boundaries and next exact action:

## Verification
| Gate | Command + cwd | Candidate | Exit + time + evidence | Result / coverage |
|---|---|---|---|---|

- Focused and full suites; collected candidate count >= base count under the same conditions:
- Base and candidate test identities, deletions or new skips, and approved waivers (unwaived changes fail):
- Independent gate runner identity:
- Real end-to-end or UI proof:
- Security and dependency scan results and freshness:
- Pass 1 — Basics: reviewer, exact target, happy path, flags, packaging, defaults, copy, simplicity, verdict:
- Pass 2 — Security and edge cases (after Basics pass): reviewer, exact target, threat model, verdict, independence limits:
- Fix rounds used (two autonomous rounds max); accepted MEDIUM-or-higher findings, regressions, and residuals:
- Frozen LOW backlog (does not waive any gate):
- External readback (if writes were authorized):
- Gates NOT exercised and why (never implied PASS):

## Cleanup receipt
| Temporary path | Owner | REMOVED / RETAINED / BLOCKED | Evidence or reason |
|---|---|---|---|

- If nothing temporary was created, write NONE and why.
- Remove only what this task created. Preserve logs, review verdicts, rollback material.
- Remove git worktrees with `git worktree remove`, not recursive delete.
- Remaining housekeeping or inventory updates:

## Efficiency receipt
- Elapsed per phase; blocked time by cause:
- When the first real end-to-end proof happened:
- Worker lanes, retries, timeouts:
- Review cycles and defects by root cause:
- Owner scope changes vs preventable rework:
- No speedup claims without a baseline.

## Stop or hand off
- RELEASE VERIFIED: stop release work. Record any pending closeout separately; improvements go to backlog.
- HOLD / PARTIAL: preserved paths, pending gate, next command, rollback. If the review cap is reached, escalate one owner design question rather than reopening autonomous review.
