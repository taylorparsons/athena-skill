# Traceable Commits

Goal: every commit links back to the ATHENA artifacts (CR / D / FEATURE_ID / T-...).

Hard rules:
- Never push or open/submit PRs unless the user explicitly asks.
- Do not commit secrets. If found, remove them and record the incident via `owl add-note`.

## Staging

- Stage only the files that belong to the task. For a docs-only commit, stage only the traceability docs (spec, tasks, notes, PRD, TRACEABILITY, requests, decisions).
- Leave out temporary files, caches, large artifacts, and anything that looks like a secret.
- Review the staged changes before committing.

## Message format

- Subject: `T-001: <summary> (Feature: <FEATURE_ID>)`
- Body:
  - `Input: CR-...`
  - `Decisions: D-...`
  - `Spec: docs/specs/<FEATURE_ID>/spec.md`
  - `Tasks: docs/specs/<FEATURE_ID>/tasks.md`
  - `Notes: docs/specs/<FEATURE_ID>/notes.md`

After committing, record the hash via `owl add-note` so the audit trail links to Git history.
