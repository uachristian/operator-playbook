# 05 — Memory, skills, and vault

Four core stores, four jobs. Putting information in the wrong store causes stale advice, bloated prompts, or leaked data.

| Store | Holds | Lifespan | Example |
|---|---|---|---|
| Memory | Durable owner preferences, stable environment facts, recurring corrections | Months | "Owner wants replies under 5 lines." |
| Skills | Reusable procedures, pitfalls, API quirks, workflows | Until superseded | "How to reconcile <accounting> payouts." |
| Vault (knowledge base) | Business facts, SOPs, vendor and system notes, decisions | Long-term, curated | "Return policy as of 2026-03." |
| Task handoff | Progress on one mission | Until the mission closes | Current commit, open gates, next command |
| System catalog (optional) | What exists across profiles and its observed health | While maintained | Service, owner role, last verified check |

## Acting-path rule

Every enforceable MUST or NEVER needs one binding home where the executor acts. For repo work, point from the repo's `AGENTS.md` to `docs/OWNER-DECISIONS.md`. Record the owner's words verbatim, the scope, and a link to a real test or script that enforces the rule on the acting path. A wiki or chat history can explain a rule, but must not be its only home. Start with [the owner decisions template](../templates/OWNER-DECISIONS.md).

## Memory

Save when it will reduce future steering:

- preferences the owner stated or corrected more than once;
- stable facts: time zone, approval rules, off-limits list, system names.

Do not save:

- task progress, ticket numbers, commit hashes, completed-work logs;
- anything likely stale within a week;
- secrets or customer data;
- system inventories (those belong in a catalog or vault note).

Review memory monthly. Remove what is stale.

## Skills

- When you discover a non-trivial procedure, pitfall, or corrected workflow, write or update a skill during the task.
- A skill states when to use it, the steps, and the pitfalls. Write lessons as rules with the reason, not as incident logs.
- If a skill you used was wrong or incomplete, fix it before finishing.
- Read third-party skills fully before installing. A skill is executable guidance.
- Keep business specifics out of generic skills; reference the vault instead.

## Vault (optional knowledge base)

A folder of Markdown files the agent reads before answering on documented topics and writes to when durable facts surface.

**Layout** (matches `vault-skeleton/` in the `vault-memory` sibling repo):

```
00-INDEX.md        hub
AGENTS.md          who may read/write which lanes
SCHEMA.md          frontmatter, naming, tags
log.md             append-only change log
00-SYSTEM/         vault conventions and system notes
10-RAW/inbox/      captures (new files only, never edited)
20-WIKI/           curated knowledge
  concepts/
  workflows/
  projects/
30-OUTPUT/         generated reports and deliverables
90-LAB/            experiments and scratch work
99-ARCHIVE/        retired material (owner-only)
private/           sealed restricted lane; explicit per-profile grants only
```

### Note metadata and freshness

Every note declares `author` (last writer), `source` (content origin), `created`, `updated`, `status`, and `tags`. Use ISO 8601 timestamps with offsets for `created` and `updated`. `status` is the editing workflow; `status: published` locks the note. Keep it separate from what the note means:

| Field | Values or meaning |
|---|---|
| `type` | `hub`, `record`, `decision`, `incident`, `research`, `howto` |
| `state` | `current`, `historical`, `superseded`, `rejected` (`archived` belongs in `status`) |
| `valid-as-of` | Date a current claim was last verified; omit if unknown |
| `review-by` | Date after which a verified current claim is stale |

Use stable kebab-case filenames; do not put `pending`, `done`, or `live` in filenames. Put state in frontmatter. A dated filename is not evidence of freshness. Missing `valid-as-of` means freshness UNKNOWN; a verified claim past `review-by` is STALE. Never refresh a verification date just for a metadata or link edit. Historical records and newer plans never override verified current-state hubs.

### Writes and permissions

1. One writer per file. Write atomically (temporary file, then rename). Never rewrite log entries or raw captures.
2. Published notes are locked. If authorized, propose a hub update as a structured `_drafts/` note: target hub and section, exact proposed change, evidence and its date, and any decision or note it supersedes. The owner reviews and promotes it; the draft is not current state.
3. No secrets anywhere in the vault. Keep private content in its own lane.
4. Authority is the intersection of task scope, vault path rules, and profile grants. Specialist profiles are read-only on explicitly allowed lanes and have no access by default elsewhere. Fail closed if the grant or resolved path cannot be verified. `_drafts/` never bypasses restrictions; hand a proposal to an authorized writer if you cannot draft in the vault.
5. After meaningful writes, append one line to `log.md` and link new notes from the relevant hub. Capture durable facts during the task.
6. Before answering about a documented workflow or system, read the relevant notes and check freshness. Recheck live state when needed.

## Task handoff

- Use `templates/mission-handoff.md` in the task directory.
- Update at milestones and before context rollover.
- On resume, read current source and the handoff before old transcripts.

## System catalog (observer, not controller)

In a multi-profile setup, keep an optional inventory of what exists, who owns it, and when its health was last observed. The catalog does not deploy, restart, or repair anything. It may emit read-only generated views in `00-SYSTEM/generated/` if configured. Treat those views as evidence, not as control inputs or permission grants.
