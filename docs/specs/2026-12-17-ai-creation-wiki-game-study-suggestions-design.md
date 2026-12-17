# AI-made games study and suggestions: 2026-12-17

Date: 2026-12-17
Status: suggestions, not yet a design; pick one to take through /brainstorming
Source: [MyNewWish/ai-creation-wiki](https://github.com/MyNewWish/ai-creation-wiki), changes made on 2026-12-17
Authors: combined from two studies of the same changes: Claude (Claude Code session) and Muse (PDF "ai-creation-wiki study", 2026-12-17)
Target repo: none yet. Any game that comes out of this gets its own repo.

Numbers come from the wiki's sources, mostly WeChat articles. The wiki marks
many of them as unverified estimates.

## What came in today

The wiki got 11 commits since midnight Pacific (10 not counting merges). They
changed 51 files and added about 2,950 lines, including a new
`game-design-cases` topic.

- **Game cases:** Dirt Town, Defilade, a retention essay (羊了个羊, Gossip
  Harbor, Royal Match), Century Games' hit rate.
- **AI-made games:** six viral web games, Roblox Build, Unity Spark contest
  winners.
- **Workflows and tools:** Kidult Games' six-agent Unity setup, an update to
  Claude Code Game Studios, Water Sort Puzzle (open source), Papercraft, Code
  Any Shape, Sac's Little Prince workflow.
- **Video and voice, outside this study:** OpenTV, 连镜 (video-canvas),
  MotionHarness, VoiceStudio, Papermorph.

## Popular games and why people like them

| Game | What it is | Why it works |
|---|---|---|
| Dirt Town (solo, Steam) | Earthmoving and mining sandbox | **One system done extremely well:** soil piles, spills and clings to the bucket; roads rut and flood. Tasks create the next task: a mine needs roads, roads need gravel, gravel shapes the mine. About 223k copies and $3.6M in about 10 days (VGI estimate), 27k peak players, 12.5 h average playtime on two maps. No AI. Released a demo first, then shipped a site editor and Steam Workshop at launch. |
| Defilade (solo, Steam) | Modern-warfare RTS with base building | It kept the base building that big studios cut. Soldiers rescue each other on their own, which explains the game in one short clip. #1 on Steam global top sellers on launch day, 16k peak players, 200k wishlists with zero ad spend. AI only for peripheral work (text, translation, some buildings); 99% of animation is motion capture. |
| 羊了个羊 (Sheep a Sheep) | Tap-to-match puzzle | A daily challenge gives a standing appointment, and failing is something to share. |
| Gossip Harbor | Merge puzzle | One simple action feeds goals at rising time scales: orders (minutes), decor (days), story (ongoing), collection (weeks). Dozens of LiveOps events a month, recombined from existing mechanics. |
| Royal Match | Match-3 | Polish on every move, difficulty that alternates hard and easy levels, and every clear also advances other goals. |
| Viral web games | Instant-play browser links | Aftershock (150k players in 3 days), Saltline (one prompt, 8 h of model time, about $550, a single 1.4MB HTML file with all assets generated in code), Swingverse (110k players in 24 h), 1 in 8 billion (Claude, 4 h, 80k peak concurrent players), Streamer Brawl (2,237 versions in two weeks). The biggest is hand-coded: **Baper Rasta**, with 5.3M monthly visits and no ad spend. The roundup cites no sources. |

The counterweights:

- **Roblox Build:** about 1M games were created in one day. Game creation rose 512% while players rose 8%, and most games were never played. Making a game is cheap now; getting it played is not.
- **Century Games:** even a top publisher lands a hit on only about 3–5% of greenlit projects. AI cuts the cost of each attempt, not the odds.
- **The retention essay's thesis:** AI solved game development, not game design. 1,000 AI levels can be one level repeated 1,000 times.

## How they were developed, and the tools

- **Claude Code Game Studios** (`Donchitos/Claude-Code-Game-Studios`, MIT, about 42.8k stars):
  - **`/prototype`:** a light path that goes from a few questions to a one-page brief, then a browser game, then checks in a headless browser.
  - **Its own blind test:** the minimal build, with one document, beat the 30-document build on fun.
  - **Studio mode:** 49 agents and 75 commands, but it generates no art or audio. `/asset-spec` only writes prompts for you to paste into an image tool.
- **Kidult Games' six-agent workflow** (Claude Code + Unity 6 via Unity MCP):
  - **Roles:** a Haiku leader only routes work; two Opus designers (game and technical); a Sonnet programmer, UI designer and reviewer.
  - **Two human locks:** `SPEC_READY` before any code, `REVIEW_READY` for a playtest after. The reviewer can't edit code.
  - **Fixes for quota overruns and agent drift:** fixed task IDs, plus two ledgers, one of existing classes and one of art assets.
  - **Results:** shipped Monster Bonk on Google Play. Nook went from an empty project to a Play submission in 30 days.
- **Sac's Little Prince 3D:**
  - **Pipeline:** an LLM writes the PRD, an image model makes references, Tripo makes the 3D models, Blender, Auto-Rig Pro and Mixamo handle rigging, and coding agents build it in Unity through the official Unity CLI and MCP mode.
  - **Method:** build a small slice with cubes first, give every asset an ID and a size budget, and review screenshots from three fixed cameras.
- **Unity Spark:** chat to game. About 10 minutes to a playable core, then 10–12 hours of polish. Still in closed beta, and projects can't be moved into the Unity Editor yet.
- **Saltline:** a single prompt to Fable 5.2. Models, textures and 57 sound effects are all generated in code at runtime.

## What can be reused

- **Water Sort Puzzle** (`Evgeny-/water-sort`, MIT, TypeScript + Three.js). A solver checks every level and makes it harder until it hits a target difficulty curve. Difficulty is measured as how much searching a solver needs. This pipeline can be reused for any puzzle game. The game has no daily challenge or meta layer yet.
- **Papercraft** (`npx skills add xikhar/papercraft`, MIT agent skill). It turns a pop-up paper look into numeric rules (card thickness, shadow tint, lens field of view) and builds real three.js geometry from them. The result is a distinctive look with no art budget, and captures that come out the same every run.
- **Code Any Shape** (Apache-2.0). It turns one image into an editable, parametric Blender script at about $0.0027 per run. It needs a 16GB NVIDIA GPU, or you can use the Hugging Face demo.
- **The Kidult harness pattern:** role split, human locks and ledgers, copied into your own `CLAUDE.md`.
- **Design moves:**
  - a demo before launch, and an editor or player-made content at launch (Dirt Town);
  - one standout feature that shows in a short clip (Defilade);
  - a daily challenge plus a shareable result (羊了个羊; Baper Rasta's "newspaper" of the damage);
  - the retention pyramid — how each action feels, then daily goals, then events and collections, then long-term things the player owns — designed in from day one.

## Suggestions: what is worth trying

1. **This weekend: one browser game.** One quirky mechanic, an instant-play link and a shareable end screen. Build it with `/prototype` or plain Claude Code in a few hours, and optionally use Papercraft for the look. Measure one thing: does anyone play a second time, or share it without being asked?
2. **A one-weekend fork: Water Sort plus a daily challenge and shareable results.** Use the solver to pick a daily level near a target difficulty. This tests the 羊了个羊 lesson directly on a game that already works.
3. **If Android is the direction:** a Kidult-style harness in Unity or Godot, with one casual mechanic, a daily challenge and a visible meta layer from the start. Measure retention on day 1 and day 7 before adding content or ads. First get 100 people to keep playing, then think about a million.
4. **Test several ideas cheaply.** Build 3–5 tiny prototypes, drop the weak ones fast based on whether players come back, and keep the one that holds. AI makes attempts cheap; the testing process is what's worth keeping.
5. **Before building content, A/B one rule** (Unity Spark lesson). Test one reward rule with placeholder art, and only scale up levels and art once players respond to it.

**Don't:**
- add to the flood of prompt-made games;
- generate 1,000 levels;
- add ads or payments before players are coming back;
- pick a heavy genre without one deep system you will polish yourself.

Next step: pick one suggestion and run /brainstorming on it to get a real
design doc with a target repo.

## How the two studies differed

Both studies read the same changes and reached the same main conclusions:
- making a game is cheap, getting it played is not;
- one deep system beats lots of content;
- a daily challenge plus a shareable result, an instant-play link, and test before scaling.

| | Claude (Claude Code session) | Muse |
|---|---|---|
| Method | Cloned the repo, listed today's commits and files, and read the wiki pages themselves. It did not open the raw source articles. | Gave repo-level statistics (commits, files, lines added) and summarised the same pages. |
| "Today" | Counted 12 commits by UTC date (it included the merge from the previous evening). Corrected here to Muse's count. | 11 commits, 51 files, about 2,950 lines, counted from midnight Pacific. Checked against git: correct. |
| Extra details | Sac's Little Prince pipeline (Tripo → Blender → Unity CLI/MCP); Saltline's code-generated assets; Code Any Shape's hardware needs; Roblox's 512%-vs-8% gap; the Unity Spark A/B rule; the concrete "Water Sort + daily challenge" fork. | Claude Code Game Studios details (`/prototype` path, the 1-doc-vs-30-doc blind test, 49 agents and no art generation); Nook's 30-day timeline; the "Don't" list; tying the Android route to the user's newly set-up Play console. |
| Framing | A neutral survey of tools and patterns, ending with a ranked list from one evening to one weekend to bigger projects. | Personal and opinionated: one metric per experiment ("does anyone play twice?"), and test-several-ideas as a strategy. |
| Caveats | Flagged unverified numbers and that the video and voice tools were out of scope. Kept the output in chat until asked. | Flagged the viral-games roundup as unsourced. Delivered a finished PDF. |
