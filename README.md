# sketchboard

A scratch board for rough ideas and products we might build. Ideas start here
as loose notes, and the good ones get written up as design docs.

There is no code here. Each idea gets built in its own repo; this one only
holds the design docs.

## Workflow

Run **`/brainstorming`** in [Claude Code](https://claude.com/claude-code)
with your idea. Claude asks questions one at a time, compares approaches, and
writes an approved design doc to `docs/specs/`. That doc is the end product.

## Layout

- `.claude/skills/brainstorming/` is a Claude-only copy of the
  `brainstorming` skill from [obra/superpowers](https://github.com/obra/superpowers)
  (MIT, see its `LICENSE`). It's adapted to end at a design doc in `docs/specs/`.
- `docs/specs/` holds the approved design docs.
- `.brainstorm/` holds the browser mockup files. Git ignores it.
