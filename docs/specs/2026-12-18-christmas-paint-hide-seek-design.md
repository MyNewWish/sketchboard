# Christmas paint-and-hide: design

Date: 2026-12-18
Status: draft, awaiting approval
Working name: Snowbox (placeholder; final name open)
Target repo: a new repo (not yet created)
Related: [Christmas family game ideas](2026-12-18-christmas-family-game-ideas-design.md)

## Intent and why

A hide-and-seek game for the family to play together on Christmas 2026.

- **Hiders:** each one places a plain white box somewhere along a fence in a
  randomly generated 3D Christmas yard. They then paint it to blend into the
  scene.
- **Seeker:** stands about 10 meters from the fence and has 3 minutes to find
  the boxes.
- **Winning:** any box not found when time runs out wins.

The skill is camouflage painting and picking a spot, not fast reflexes. So a
5-year-old and a 75-year-old can compete as equals, and the reveal at the end
of each round is the shared laugh. The idea is the user's; the plan merges
Claude's "seeker stands still" option with Muse's detailed plan.

**Success:** the family plays it on Christmas, everyone takes a turn seeking,
and they want another round.

## Players and setting

- **Players:** 6 family members, ages 5 to 75. The 5-year-old may not read.
- **Hardware:** one laptop connected to a TV. One mouse or trackpad is the
  only input. Phones aren't used.
- **Platform:** a web page, with no server, accounts or install. It must work
  offline once loaded.
- **Deadline:** playable by 25 Dec 2026, a week away.

## Goals

- Every player can hide, paint and seek without reading, using icons, colors
  and big buttons.
- Painting skill and choice of spot decide most rounds.
- Every round gets a fresh yard, and a yard can be replayed from its link.
- A full game of 6 rounds, in which everyone seeks once, takes about an hour
  and can be stopped after any round.

## Non-goals

- Online multiplayer, phones as controllers, or any server.
- Accounts, saved progress across sessions, or leaderboards beyond tonight's
  scoreboard.
- A walking seeker. Seeing boxes from many angles (option B) is a possible
  later hard mode, not part of this version.
- Mobile-first design. A laptop and TV is the target. Touch can work if it
  comes cheaply.

## Anti-goals (failure even if it works)

- **The 5-year-old can't play without an adult doing it for them.**
- **Nothing ever gets found,** or everything always gets found, so the round
  is boring.
- **One trick always wins,** for example filling the box with the fence color.
- **The seeker can win by clicking everything.**
- **Waiting turns drag,** so people drift off.
- **It copies Meccha Chameleon's** name, characters, art or look. The mechanic
  of hiding by painting is shared; everything else must be its own.

## Existing alternatives

| Name | Format | Free? | How it does the part that matters |
|---|---|---|---|
| [Meccha Chameleon](https://en.wikipedia.org/wiki/Meccha_Chameleon) | Paid online PC game | No | Players paint their own white bodies to blend into the stage. It proves the core idea: the developer reports 20M copies sold in about two months ([Game Developer](https://www.gamedeveloper.com/business/meccha-chameleon-tops-20m-sales-in-two-months)), while third-party estimates for Steam alone are 2–13M copies |
| [Prop Hunt](https://wiki.facepunch.com/gmod/gamemodes:PropHunt) | Mod for Garry's Mod, online | Needs Garry's Mod | Hiders disguise themselves as objects. Hunters lose health for hitting objects that aren't players, so careless clicking costs them |

**What this adds:** one shared screen, free in a browser, built around a
family with young kids and grandparents, and themed for Christmas. Neither
alternative works for six people on one TV.

**Decision:** build it. It's for this family's Christmas, which no existing
game serves.

## Approaches considered

- **A. The seeker stands still (chosen).** The seeker stands at one spot
  about 10 m from the fence, can turn their view and zoom, but can't move.
  Hiders paint against exactly the view the seeker will have. Painting skill
  decides rounds, a child's scribble can win, and it's buildable in about a
  week.
- **B. The seeker walks along a path 10 m from the fence.** Camouflage must
  work from many angles, so where you hide matters more than how you paint.
  It's harder for the 5-year-old, takes two weeks or more to build, and
  isn't ready for Christmas. Kept as a possible later hard mode.
- **Muse's plan** (also a fixed seeker) supplied the decoy boxes, the
  fairness rule, box sizes, the tools ordered by age, the stamps, the round
  code in the link, kid-and-grandparent pairs, the hint and the reveal tour.
  Claude changed three things:
  - painting on the seeker's view instead of on the box's flattened faces;
  - 60 s per hider instead of 35 s;
  - a slight sway in the seeker's view plus shading on the box, so a flat
    fill doesn't always win.

The user approved merging these as described here.

## How it plays

### Before the first round

- **Enter players.** Up to 6 names, each with a color. Names appear in that
  color everywhere.
- **Optional pairs.** Two players, such as a kid and a grandparent, can be
  joined to share one box and one turn. A pair also **seeks together** as one
  turn, so the 5-year-old never seeks alone. The number of rounds equals the
  number of scoreboard entries: 6 with no pairs, 5 with one pair. *(Claude's
  call.)*
- **Settings,** with the defaults shown:

  | Setting | Default | Options |
  |---|---|---|
  | Seek time | 3:00 | 2, 3 or 4 min |
  | Hide time per hider | 60 s | 30–120 s |
  | Wrong-tag penalty | −15 s | |
  | Number of decoys | about 12 | |
  | Hints per round | 1 | 0–3 |

### One round, about 9 minutes

1. **New yard.** The game makes a yard from a new round code, unless the
   link carries one. The code shows on screen and in the page link.
2. **Seeker leaves.** The game picks the next seeker in turn and shows "🙈
   [name], leave the room!" with a button the hiders press once the seeker is
   gone. The other players are hiders. They watch each other hide, and must
   stay quiet during the search.
3. **Hide phase.** Each hider in turn, with their own countdown:
   - **Place:** click a spot in the hiding strip (see The yard) to put the
     white box there, choose a size (small, medium or large) and rotate it in
     90° steps. The box must pass the fairness rule below. If it doesn't, it
     shows red and can't be confirmed.
   - **Paint** in the paint panel (see Painting).
   - **Done,** or the timer runs out. Whatever is painted stays.
   - **Earlier boxes stay visible to later hiders.** Hiders are one team and
     watch each other, so boxes placed earlier this round stay in the yard
     during later turns. They block placement, count as cover for the
     fairness rule, and their colors can be sampled. A later hider may hide
     right next to one. *(Claude's call.)*
   - **Cover screen.** After the last hider presses Done, the screen shows
     only "Call [seeker] back" with a Start button, and no yard, until the
     seeker presses Start.
4. **Seek phase.** The seeker returns and presses Start.
   - **Looking:** the seeker drags to turn the view and scrolls or pinches to
     zoom.
   - **Tagging:** clicking a box tags it. A hider's box pops open with that
     hider's name, color and a short confetti burst. A decoy shows a
     "nope" and takes 15 s off the clock.
   - **Hint:** shows a warm/cold glow on the screen edge toward the nearest
     unfound box for 2 seconds.
   - **End:** the phase ends when every hider box is found or time runs out.
5. **Reveal.** The camera moves from one unfound box to the next, a few
   seconds each. Each box flashes in its hider's color with their name, and
   the painted box is shown next to a plain white one.
6. **Score,** then the scoreboard, then the next round. Players can also
   stop here.

### Scoring

| Who | Points |
|---|---|
| Hider, box not found | small box 1, medium 2, large 3 |
| Seeker, per box found | 1 |
| Seeker, finds every box | +1 for each full 30 s left |

A pair scores as one player, and both names share the points. The scoreboard
shows totals after each round. After the final round it shows the winner and
a "best hider" award for the box that survived the most times. There is only
one box per hider per round, so this is the hider who survived most often.

## The yard

- **Made from the round code.** The code is a short word plus number, such as
  `SNOW-42`. The same code always gives the same yard on any computer.
- **Layout:**
  - a flat-ish snowy area about 40 m wide;
  - a wooden fence about 30 m long across the middle, about 10 m in front of
    the seeker's spot;
  - some yard space behind the fence;
  - props along and near the fence: pine trees, snowmen, gift piles, a house
    wall, haystacks, sleds, a lamp post, and string lights on some fence
    posts.
- **Palette:** mostly snow white, pine green, wood brown and gift red. A
  painted box can blend in, but an unpainted white box still stands out
  against the brown fence.
- **The hiding strip:** boxes go on the ground in a strip from the fence's
  front face out to about 3 m in front of it, along the fence's full length.
  They can sit against the fence or against props in the strip, but not
  behind the fence and not on top of props. This keeps every box between 7
  and 10 m from the seeker and keeps the visibility check simple.
  *(Claude's call.)*
- **Decoys:** about 12 boxes in the same three sizes, already placed near the
  fence and props. Some are plain white and some are painted, from obvious to
  good. They must look like they could be hider boxes.
- **Lighting:** fixed per yard, a soft winter daylight. A box is lit like
  everything else, so a flat fill reads slightly flat (see Balance).

### The fairness rule

A box (hider or decoy) may only be placed where at least about 30% of it can
be seen from the seeker's spot within the allowed view and zoom range. No box
can be fully behind a tree or wall. It may be partly behind one.

## The seeker's view

- **Position:** fixed, about 10 m back from the middle of the fence, at about
  adult eye height.
- **Turning:** drag to look left and right within about 120°, and up and
  down a little. The whole fence fits in that range.
- **Zoom:** 1× to 3×.
- **Sway:** the view drifts very slightly, like breathing. A box's edges then
  shift a little against the background, so a perfect copy can still be
  spotted by a careful seeker. The sway is the main difficulty setting.

## Painting

The paint panel shows the box **as the seeker will see it from their spot**,
framed close, with the yard behind it. The hider paints straight onto that
view. Paint lands on whichever faces of the box are visible from the seeker's
spot, matching where it was drawn on screen. The panel always shows the box
from the seeker's spot.

```
┌───────── Paint: Mia's box ── 0:42 ─┐
│  ─┼──┼──┼──┼──┼──   ░▲░  pine      │
│      fence   ┌──┐                  │
│   ▒▒snow▒▒▒▒ │▓▓│ ▒▒▒▒▒▒▒▒▒        │
│              └──┘ ← your box       │
│ [💧picker] [🪣fill] [🖌big] [❄][🌲][🪵] [↶] │
└────────────────────────────────────┘
```

Tools, all as big icon buttons with no text:

- **Color picker:** click anywhere in the view to take that color.
- **Fill:** fill the visible box with the current color.
- **Fat brush,** and a thin brush.
- **Stamps:** snow dots, wood-grain stripes, pine branch, gift ribbon and a
  string-light dot.
- **Undo,** many steps.

## Minimum for Christmas Day

Agreed with the user on 2026-12-20. Build these first, in roughly this
order, so there is a playable game at every step:

1. The random yard with decoys.
2. Placing a box, with the fairness check.
3. Painting on the seeker's view: color picker, fill, fat brush, undo.
4. The 3-minute search with the wrong-tag penalty.
5. The reveal tour.
6. The scoreboard, with names, colors and seeker turns.

If time runs short, cut from the end of this list first:

1. Settings screen (use the defaults)
2. Stamps and the thin brush
3. Hint
4. Pairs
5. Best-hider award
6. Replay from a link

With about a week of building and five days left on 2026-12-20, the
minimum must be playable by 23 Dec, leaving time for one family playtest
before Christmas.

## Balance and the first playtest

These are constants to tune after one family playtest, not decisions now:

- box sizes relative to the 10 m distance;
- number of decoys and how well they're painted;
- 60 s per hider;
- how much the view sways;
- how strongly the box is shaded;
- the wrong-tag penalty;
- hint strength.

The biggest risk is that fill plus the color picker makes boxes nearly
invisible. Box shading and sway are the answer. If that's not enough, add
small speckles in the snow and wood textures so a flat fill reads as flat.

## Constraints

- One HTML file, or a small set of static files, that opens from disk or any
  static host.
- Runs smoothly on an ordinary laptop's integrated graphics at TV resolution.
- No network calls during play.
- The seeker must never see the yard between the hide phase and pressing
  Start. That covers the cover screen above and the start of a new round.

## Left to the builder

- The 3D library and rendering approach. Claude's suggestion is Three.js.
- How yards are generated from the code, as long as it's deterministic.
- How painting maps onto the box's faces.
- The art style of the props and boxes, within the palette and the "its own
  look" anti-goal.
- Sounds and music.
- Exact timings of the reveal tour and confetti.
- How the page link stores the round code.
