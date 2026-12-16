# sketchboard

A scratch board for rough ideas and products we might build. Ideas start here
as loose notes. The good ones get polished into designs and become GitHub
issues someone can act on.

There is no code here. Each idea gets built in its own repo; this one only
holds the designs and the issues that track them.

## Workflow

This repo uses [Claude Code](https://claude.com/claude-code) skills, mostly
from [mattpocock-skills](https://github.com/mattpocock/skills):

1. **`/brainstorming`** turns a rough idea into an approved design. Claude
   asks questions one at a time, compares approaches, and writes a design
   doc to `docs/specs/`.
2. **`/to-spec`** turns that design into a spec issue with user stories.
3. **`/to-tickets`** breaks the spec into small issues, each with its
   blockers listed.

Other useful skills: `/grill-me` stress-tests an idea, `/triage` sorts
incoming issues, and `/wayfinder` maps out ideas too big for one session.

### One-time setup

Install the `mattpocock-skills` plugin. `.claude/settings.json` already
enables it for this repo. Then run `/setup-matt-pocock-skills` to connect
the GitHub issue tracker and labels.

## Layout

- `.claude/skills/brainstorming/` is a Claude-only copy of the
  `brainstorming` skill from [obra/superpowers](https://github.com/obra/superpowers)
  (MIT, see its `LICENSE`). It's adapted to hand off to `/to-spec`.
- `docs/specs/` holds the approved design docs.
- `.brainstorm/` holds the browser mockup files. Git ignores it.
