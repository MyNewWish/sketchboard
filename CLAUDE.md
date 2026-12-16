# sketchboard

A scratch board for rough ideas and products we might build. Flow: `/brainstorming` → `/to-spec` → `/to-tickets`.

## No code here

This repo holds ideas, design docs and GitHub issues. It has no product code. The work is built in other repos, so don't implement anything here:

- Don't run the code skills: `/implement`, `/implement-spec`, `/tdd`, `/prototype`, `/diagnosing-bugs`, `/code-review`, `/codebase-design`, `/improve-codebase-architecture`. Don't write product code, scaffold projects or install dependencies, even as a spike.
- Where a skill says to explore the codebase or sketch test seams (`/to-spec`, `/to-tickets`), skip it. Nothing here would answer it. If the target repo is known, name it in the spec or ticket.
- What this repo produces: design docs in `docs/specs/`, plus spec and ticket issues for whoever builds it in the target repo.

## Agent skills

### Issue tracker

Issues and specs live in GitHub Issues for MyNewWish/sketchboard, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root, created only when first needed. See `docs/agents/domain.md`.
