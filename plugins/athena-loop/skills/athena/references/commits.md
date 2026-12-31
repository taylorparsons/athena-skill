# Traceable Commits

Goal: every commit links back to the ATHENA artifacts (CR, D, FEATURE_ID, task).

Hard rules:
- Never push or open a PR unless the user explicitly asks.
- Do not commit secrets. If found, remove them and record the incident in the feature's notes.

## Staging

- Stage only the files that belong to the task. For a docs-only commit, stage only the traceability docs.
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

After committing, record the commit ID in the feature's notes so the audit trail links to Git history.
