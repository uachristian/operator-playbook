# 02 — Build standard

How an operator agent builds, fixes, and releases software. Scale the ceremony to the risk: a one-line reversible fix does not need a contract; a production integration does.

Priority order: safety, accuracy, verified execution, then elapsed time.

## 1. Freeze the outcome

Before editing, fill `templates/build-contract.md` (substantial work) or state in a few lines (small work):

- the user-visible outcome and smallest viable solution;
- non-goals;
- trust and data boundaries; what you may and may not touch;
- acceptance criteria with IDs and how each will be proven;
- rollback;
- a completion budget, with time reserved for integration, review, and release.

Build approval is not deployment approval, publication approval, or permission to touch real data.

## 2. Discover real commands

- Read project docs, manifests, task runners, and CI config. Use the commands you find.
- Never invent universal build commands. Never present a template placeholder as runnable.
- Read a command's side effects before running it. No automatic installs, lifecycle scripts, credential loading, or production access as a side effect of "checking."

## 3. Preflight

- Record the repo, base commit, and any uncommitted or untracked files and who owns them.
- Record runtime versions, dependency lock state, and the base test inventory and collected count.
- Run the existing tests once and record baseline failures, so new regressions are distinguishable from old ones.
- A missing prerequisite is BLOCKED, not PASS.

## 4. Shared contracts and fixtures

When two components exchange data:

- Define versioned synthetic fixtures used by the real producer and the real consumer.
- Cover healthy, rejected, missing, null/empty, boundary, and stale cases.
- Freeze exact field types and representations (epoch number vs ISO string, status key vs display label). Two hand-written mocks that agree only with themselves hide real breakage.
- Never use real customer data as fixtures. Anonymize reported examples without simplifying their structure.

## 5. Working vertical slice first

- Wire the thinnest real path from caller to output. Run it with the actual flags, defaults, and packaging before adding defensive edge-case layers or splitting out helper libraries. Keep required safety controls in place from the start.
- UI work needs a real interaction checkpoint. Syntax checks and source-string searches do not prove a UI works.
- Label simulated or disconnected boundaries honestly.

### Ground-truth calibration before UI polish

For pricing, estimation, or decision tools, hold out an authorized historical corpus with real outcomes. Keep the expected outputs out of the tool's inputs and the holdout out of tuning. Run blind, compare against actual or independently owner-verified outcomes, and measure error against agreed thresholds before polishing or rolling out the UI. Agent-authored drafts are never ground truth.

## 6. Reproduce, then fix

- For bugs: reproduce, find the root cause, write a failing test, observe it fail, then fix and observe it pass. Do not claim test-first without an observed failure.
- A new guard needs two tests: one proving it rejects bad input, one proving the healthy path still works.
- Run focused tests, type checks, and lint during iteration.

### Tiered testing

1. The builder runs focused checks for its changes.
2. The parent runs fast affected checks as each lane is integrated.
3. Run the full required suite once on the integrated merge candidate. Rerun required checks invalidated by later changes.
4. Reviewers inspect diffs and run targeted probes. Verify the full-suite receipt rather than repeating the suite.

### Gate independence and test integrity

Builders must not edit or weaken the gate runner that judges their work. Keep it under independent control. Collect base and candidate tests under the same conditions: the candidate count must meet or exceed the base count. Compare test identities and skip status too. Unwaived deletions or new skips fail even if new tests keep the count up. Record any approved waiver explicitly.

## 7. Full verification

- Freeze the integrated candidate (commit, dependencies, environment).
- Run every applicable required suite, build, integration check, and security/dependency scan.
- Any relevant change after a gate invalidates that gate; rerun it.
- Target zero known vulnerabilities in production-facing code, including dev tooling. A missing scan is not a clean scan.

## 8. Review proportionate to risk

- Routine reversible fix: focused tests and your own diff review.
- High risk (auth, permissions, secrets, migrations, payments, removing a validation guard): independently review a frozen candidate and verify the exact release candidate after remediation.
- A reviewer from a different model family is stronger evidence than the same model reviewing itself.
- If effort reaches roughly twice the estimate, stop and ask the owner about scope.

### Basics-first review order

1. **Pass 1 — Basics.** Exercise the real happy path with actual flags and packaging. Check defaults, user-facing copy, and output. Ask what can be simpler.
2. **Pass 2 — Security and edge cases.** Start only after Basics pass. Check trust boundaries, failure handling, recovery, and realistic edge cases.

### Bounded review loops and frozen backlog

State the threat model in the review brief: assets, trust boundaries, assumed access, and what is out of scope. Cap autonomous review and repair at two fix rounds for MEDIUM-or-higher findings with a realistic trigger and observable impact in normal operation or within that threat model. Freeze LOW findings in a backlog; severity never waives a required gate. After round two, ship only if required gates pass and documented residual risks are within approved tolerance. Otherwise hold and escalate one concrete owner design question. Do not start another autonomous round.

### Provenance on handed-on facts

Every number, metric, or status in a handoff, brief, or review needs the command, commit, and observation time, or a `file:line` reference and commit. Without that evidence, mark it UNVERIFIED.

## 9. Close out

- Fill `templates/build-closeout.md`.
- Report built, tested, reviewed, deployed, and live-verified separately.
- List every acceptance ID as passed, failed, or not exercised.
- Separate the exact-tip release verdict from pending housekeeping or inventory updates.
- Clean up only temporary artifacts you created; record each one.
- Stop when approved gates pass. Optional improvements go to a backlog, not another release cycle.

## Anti-patterns

- Green subset presented as full pass.
- Child agent's summary accepted without checking the diff and evidence.
- Mocked suite cited as proof of a real external integration.
- Testing a moving shared checkout as if it were a fixed candidate.
- Pipes or cleanup commands that mask a failing exit code.
