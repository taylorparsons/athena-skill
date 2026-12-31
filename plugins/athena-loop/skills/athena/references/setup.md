# ATHENA Setup

## New or adopted repo — create the audit files

Create any that are missing before other work:
- `docs/requests.md` — start from `templates/requests.md`
- `docs/decisions.md` — start from `templates/decisions.md`
- `docs/PRD.md` — keep minimal and factual; do not invent requirements
- `docs/TRACEABILITY.md` — copy `templates/traceability.md`
- `docs/athena-index.md` — a list of features under two headings, Active and Archived, each with status, spec path, and a one-line summary
- `docs/specs/<FEATURE_ID>/spec.md` and `tasks.md` — copy `templates/spec.md` and `templates/tasks.md`

Create `docs/specs/<FEATURE_ID>/notes.md` from `templates/notes.md` when you first have something to record.

## Adopted repo with existing Git history

Write a derived "before ATHENA" summary of the Git history to `docs/audit/git-history.md`, label it as derived, and point to it from `docs/TRACEABILITY.md`. Never fabricate customer requests: Git history is not verbatim customer input. Verbatim requests start from the current session forward.
