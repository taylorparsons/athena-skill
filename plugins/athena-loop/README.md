# Athena Loop

A Claude Code plugin for ATHENA, a PRD-driven delivery loop with a token-lean audit trail: requests, decisions, specs, tasks, and commits.

It adds the `athena` skill and the Owl of Athena archive helper. The skill walks Claude through capturing each request verbatim, recording decisions, keeping a feature spec and task list, and linking commits back to them.

## Who it is for

Developers who use Claude Code and want every change tied to a written request, decision, requirement, and task.

## Compatibility

Works with Claude Code 2.1.275 or later.

## What it includes

Markdown only: the skill, its references and templates, and the Owl helper. It includes no scripts or programs. Claude reads and edits the files in your project's `docs/` folder directly, searching by ID so that it reads only the entries it needs.

## Usage

Ask Claude to start work on a feature in a project that uses ATHENA docs, for example: "Use ATHENA to add input validation to the signup form." Claude follows the loop in `skills/athena/SKILL.md`.

## Privacy

Athena Loop collects and transmits nothing. It has no network calls, no telemetry, and no connectors. Anything it writes goes to your own project's `docs/` folder.

## License

MIT. See LICENSE. Contact: taylor.parsons@gmail.com
