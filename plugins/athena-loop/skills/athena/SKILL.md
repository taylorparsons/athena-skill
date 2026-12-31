---
name: athena
description: PRD-driven delivery loop with a token-lean audit trail (requests → decisions → specs → tasks → commits). Use for any feature, bug fix, or change in a repo using ATHENA docs/.
---

# ATHENA Loop

The audit trail lives in `docs/`. Keep reading **narrow**, so old history never fills the context:
- `docs/requests.md` and `docs/decisions.md` — never read in full. Search for the ID or heading, then read only that entry. Add new entries at the end.
- `docs/PRD.md` — search for the section or requirement ID, then read only those lines.
- The active feature's `spec.md`, `tasks.md`, `notes.md` under `docs/specs/<FEATURE_ID>/` — read directly.
- Features marked Done in `docs/athena-index.md` — open only when the user asks.

## 1) Open the session

- Read `docs/athena-index.md` and find the Active feature. Then read its `tasks.md`.
- No `docs/` audit files yet? See `references/setup.md`.
- Summarize the session goal in one sentence before changing anything.

## 2) Capture input first

No PRD or code changes until the session's customer request is added to `docs/requests.md`, verbatim, with secrets redacted. Use the format in `templates/requests.md`; the ID is `CR-YYYYMMDD-HHMM`. No explicit request this session? Ask the user for one.

Whenever you interpret ambiguity, choose tradeoffs, or change scope, add an entry to `docs/decisions.md` using `templates/decisions.md`: the decision, rationale, and rejected alternatives, linked to its CR. The ID is `D-YYYYMMDD-HHMM`.

## 3) Reflect in PRD and spec

- If the newest CR is not reflected in `docs/PRD.md`, update the PRD first. Tag every added or changed requirement `(Sources: CR-...; D-...)` — at least one CR, plus a D whenever interpretation was needed.
- Establish a FEATURE_ID (`YYYYMMDD-short-name`; ask if unclear). Ensure `docs/specs/<FEATURE_ID>/spec.md` and `tasks.md` exist (copy from `templates/`), and list the feature in `docs/athena-index.md`.
- Traceability is mandatory: FRs have stable IDs and `Sources:`; acceptance scenarios have `Verifies: FR-...`; tasks have `Implements: FR-...`. Fix broken links before writing code.

## 4) Execute one small task

- Take the next task from the active `tasks.md`; move it under IN PROGRESS (keep IN PROGRESS to one at most).
- Make the smallest change that satisfies the PRD. No invented requirements, no drive-by refactors, no deletions unless the task requires them (record deletions in notes).
- PRD unclear? Don't guess — record the question in the feature's `notes.md`, then pick the smallest unambiguous task or stop and ask.
- Run the repo's own checks (tests, lint, typecheck, build). If they can't run, record why in notes.

## 5) Close the loop

- Update `tasks.md`: completed tasks to DONE with timestamp; newly discovered follow-ups into NEXT.
- Add session notes to the feature's `notes.md` using `templates/notes.md`: checks run and their results, decisions, risks, open questions.
- Before finalizing a task and after any merge: spec `Status:` matches reality; PRD backlog updated (shipped items cite their CR and one concrete evidence path); merge commit recorded in notes, or `pending merge`.
- In a Git repo, commit when a task reaches DONE. See `references/commits.md`. **Never push or open PRs unless the user explicitly asks.**

A feature is **done** when `tasks.md` has nothing under NEXT or IN PROGRESS, `spec.md` says `Status: Done`, and the PRD shows it shipped. Then mark it Done in `docs/athena-index.md`.

## References (load only when needed)

- `references/setup.md` — creating `docs/` in a new or adopted repo
- `references/commits.md` — what to stage, commit message format
- `references/recovery.md` — restoring context after a reset
