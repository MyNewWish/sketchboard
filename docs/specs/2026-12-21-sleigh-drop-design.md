# Sleigh Drop: design

Date: 2026-12-21
Status: draft, awaiting approval
Working name: Sleigh Drop. "Santa's Sleigh Drop" already exists on itch.io,
so the final name is open.
Target repo: a new repo (not yet created)
Related: [Christmas family game ideas](2026-12-18-christmas-family-game-ideas-design.md)
(idea 7, Santa's Night Flight, is a cousin)

## Intent and why

A Christmas arcade game for two people competing side by side on one screen,
plus a one-player mode. Santa flies over a rooftop skyline, and each player
moves their sleigh and drops presents down chimneys, chasing good things and
jumping over bad ones. The game speeds up over
a 3-minute round, and players can send a snowball "bomb" to slow their
opponent or play a slow-down card on their own side.

It should be family friendly in a kids' cartoon style, so anyone in the
family can play, from young kids to grandparents. The user designed the
core: the two-player split, the layouts, the controls, the jump, coins,
rising speed, 3-minute rounds, swapping sides, the score summary, pause,
the bombs and the slow card.

**Success:** two family members play a match, laugh at the bombs, and want
a rematch. A younger player can beat an older one on fair terms.

## Goals

- **Two-player match on one screen,** each player with their own half,
  sleigh and score.
- **A one-player mode** with the same game.
- **No reading needed during play.** Icons, colors and sounds carry the
  meaning.
- **Mixed ages compete fairly,** through a level chosen per player.
- **Runs in a browser on a laptop keyboard.** Touch works on tablets as a
  bonus.

## Non-goals

- Online play, accounts or a server.
- Leaderboards beyond this device.
- Detailed illustrated art. The look is a clean flat cartoon drawn in code.
- 3D.

## Anti-goals (failure even if it works)

- **Anything scary or violent.** The "bomb" is a snowball splat that
  destroys nothing.
- **One side or one set of keys is clearly easier,** so swapping sides
  doesn't even it out.
- **The older player always wins** however the levels are set.
- **Keys that one keyboard can't register together,** so a player's press is
  lost while the other holds a key.
- **Copying an existing game's** name, characters or art.

## Existing alternatives

| Name | Format | Free? | How it does the chimney drop |
|---|---|---|---|
| [Google Santa Tracker: Present Drop](https://blog.google/technology/families/santas-village-is-back-firing-on-all-candy-canes/) | Website | Yes | Drop packages into chimneys; not confirmed in this year's Tracker |
| [olemb/giftrun](https://awesome.ecosyste.ms/projects/github.com%2Folemb%2Fgiftrun) | Open-source JavaScript game | Yes, but its licence is listed as "other" | Drop gifts in every chimney except smoking ones; arrows steer |
| [Drop the Gift](https://kotaku.com/games/drop-the-gift) | Browser game | Yes | Two taps, and you lead the moving village |
| [Let's do it Santa](https://www.gamepix.com/play/lets-do-it-santa) | Browser game | Yes | Lock onto a chimney, then release; points for timing |
| [Santa Chimney](https://irfan379.itch.io/santa-chimney/devlog/850812/behind-the-scenes-of-santa-chimney-) | itch.io game | Yes | One button, with snowball and drone obstacles |
| [Chimney Drop: Santa's Presents](https://www.hackingwithswift.com/forums/app-announcements/chimney-drop-santa-s-presents-a-free-one-tap-christmas-game/31367) | iPhone/iPad app | Yes | One tap from a gliding sleigh |
| [Santa's Sleigh Drop](https://leighhurley.itch.io/santas-sleigh-drop) | itch.io game | Free to see | Nearly the same name |

These are all solo games, judging from their own pages (I didn't play
them).

**What this adds:** two players competing on one screen, attacks and
defence through bombs and slow cards, a jump-for-coins choice, a level per
player so mixed ages can compete, and a choice of two layouts.

**Decision:** build it. The user wants the head-to-head family version,
which none of these offer.

## Approaches considered

- **A. Plain web page with cartoon art drawn in code (chosen by the user).**
  One HTML file on a canvas. Every character and object is drawn from
  simple rounded, outlined shapes with no image files, and sounds are
  generated in code. It works offline, needs no art licences and is quick
  to change, but the art stays simple and flat.
- **B. A 2D game library such as Phaser, with sprite art** from an AI image
  tool or a free asset pack. Richer art, but it needs an art pipeline, more
  files, licence checks and more time.
- **3D** was dropped: it costs more and nothing in the game needs depth.

## The screen

Each player has a lane: their half of the screen. The lanes play
identically. Each player has a color, red or green, chosen with their name,
and their lane shows that color, so a player's color follows them when they
switch sides.

```
 Left-right layout                     Up-down layout
┌───────────────┬───────────────┐      ┌───────────────────────────────┐
│ 🪙  🪙   ⏱2:14 │ ⏱2:14    🪙   │      │ 🪙  🪙   P1 ★340 x3 💣🐢 ⏱2:14 │
│ 🎅→           │        🎅→     │      │ 🎅→   🎁                       │
│   🎁          │        🎁      │      │  ▲    ▲▲    ▲   ▲▲   ▲        │
│ ▲  ▲▲  ▲  ▲   │  ▲▲  ▲   ▲ ▲   │      ├───────────────────────────────┤
│ P1 ★340 x3 💣 │ P2 ★280  🐢    │      │ 🪙   P2 ★280 🐢        ⏱2:14 │
└───────────────┴───────────────┘      │ 🎅→  🎁                        │
                                       │  ▲▲   ▲   ▲▲   ▲   ▲▲       │
                                       └───────────────────────────────┘
```

- **Layout:** chosen in the menu. It defaults to left-right on a wide
  screen and up-down on a tall one.
- **Each lane shows:** the score, the current streak multiplier, held
  items to send (up to 2), active effects and the round timer.
- **One-player mode** uses the full screen as a single lane.

## How it plays

### In a lane

- **Scrolling:** rooftops scroll from right to left under the sleigh. They
  get faster over the round.
- **Moving:** the player moves the sleigh left and right within their lane,
  to line up with chimneys ahead.
- **Dropping:** a present falls from the sleigh. **Only one present per lane
  can be in the air at a time.** Pressing drop again does nothing until it
  lands, so mashing the drop key doesn't beat aiming, and a young player who
  mashes still drops at a steady pace. *(Claude's call.)* Wind pushes it sideways,
  so players must allow for the wind.
- **Jumping:** the sleigh hops up and drifts back down in about a second.
  Coins float above the normal flight line, some in short arcs. A present
  dropped from the top of a jump falls further and is harder to aim, so
  each jump is a choice between coins and accuracy.
- **Landing results:**
  - **Perfect:** the middle of the chimney. A star burst, and +1 to the
    streak.
  - **Good:** the edge of the chimney. Points, and the streak continues.
  - **Miss:** the present lands on the roof as a lump of coal with a
    "clunk", and the streak resets to zero. There is no point penalty.

### Hazards

They arrive gradually as the speed rises:
- **Wind:** a gust indicator shows its direction and strength at the top of
  the lane. It gets stronger later in the round.
- **Chimney smoke:** puffs drift over some chimneys and partly hide them.
  Dropping into a smoking chimney still counts. The smoke only makes it
  harder to see. *(Claude's call.)*
- **Reindeer:** they fly across the lane below the sleigh. A present that
  hits one bounces off and counts as a miss. *(Claude's call.)*

### Pickups (good and bad things in the sky)

The user chose the full set below on 2026-12-21. Pickups replace the earlier
idea of earning a random bomb or slow card from coins and streaks. Coins are
now only points, and the streak only drives the multiplier.
*(Claude's call: one way to get items keeps it simple.)*

**How they move (the user's rules):**
- **Good things are hard to catch.** They flutter in the sky band in quick
  zig-zags and dodge a little when the sleigh comes near. You have to chase
  them. Each stays only 3–4 s before zooming off the top of the screen, so a
  player who doesn't move never gets one.
- **Bad things are skipped by jumping.** They fly straight at the sleigh's
  height from the front of the lane. Moving left or right doesn't really
  help; you jump over them.
- **Don't stand still.** Bad things aim at any sleigh that hasn't moved for
  2 s. *(Claude's call: this was option A of three; the snow-cover options B
  and C were not chosen.)*
- **Telling them apart without reading:** good things for you glow gold,
  things to send glow blue, and bad things have a spiky red outline and a
  warning wobble.

**Good things for you.** They take effect the moment you catch one.

| Item | Effect | Duration |
|---|---|---|
| 🎯 Big chimney | Your chimneys get wider | 8 s |
| 🎁 Small gift | Your present gets smaller, so it fits more easily | 8 s |
| 🧲 Magnet | Your present curves toward the nearest chimney | 5 s |
| 🌬️ Calm air | No wind on your side | 8 s |
| ✖️2 Double points | Every drop scores ×2 | 8 s |
| ⭐ Streak shield | Your next miss doesn't reset your streak | One miss |
| 🪙 Coin shower | A burst of coins for you to grab | Instant |
| 🐢 Slow card | Your side runs at half speed | 5 s |

**Things to send to your opponent.** You hold up to 2 and send the oldest
first with your send key.

| Item | Effect on them | Duration |
|---|---|---|
| 🔍 Tiny chimney | Their chimneys get narrower | 6 s |
| 📦 Big gift | Their present gets bigger and harder to fit | 6 s |
| 💣 Snowball splat | A cartoon snowball covers part of their view | 3 s |
| 🌪️ Gust | Strong wind on their side | 5 s |
| 🙃 Flip | Their left and right swap | 4 s |

**Bad things.** These hit you if you don't jump over them.

| Item | Effect | Duration |
|---|---|---|
| 🧊 Ice ball | Freeze: you can't move or drop | 2 s |
| 🎀 Gift thief | Your next present's points go to your opponent | One drop |
| 🪨 Coal lump | Your next drop is coal instead of a present | One drop |
| 🐌 Snail cloud | Your side speeds up | 4 s |
| 🌀 Dizzy star | Your left and right swap | 3 s |
| 💨 Smoke puff | Covers your view | 2 s |

**Rules:**
- **The same effect twice** restarts its timer rather than stacking.
  Opposite effects cancel: Small gift against Big gift, Big chimney against
  Tiny chimney. *(Claude's call.)*
- **Active effects** show as small icons with a shrinking ring around them
  in the lane's corner.
- **One-player mode:** things to send don't appear, and Gift thief just
  loses that present's points.
- **How often each item appears** is a tuning constant. Bad things become
  more frequent as the speed rises.

### Scoring

| Event | Points |
|---|---|
| Perfect drop | 100 × multiplier |
| Good drop | 50 × multiplier |
| Coin | 10 |
| Miss | 0, and the streak resets |

- **Multiplier:** ×1 from a streak of 0–2, ×2 from 3–5 and ×3 from 6 up.
- **All numbers** are constants to tune in playtests.

### Rounds and matches

- **A round lasts 3 minutes.** The speed rises steadily from the start of
  the round to the end.
- **Round summary:** after each round, each player's score, perfect drops,
  coal count, coins and best streak.
- **Swap:** the players then **change seats** for the second round. The
  left/top lane is always driven by `W/A/S/D/Q` and the right/bottom lane by
  the arrow keys, so changing seats swaps both the lane and the keys. That
  cancels any difference between the two key sets or sides. On a tablet,
  the players move to the other edge. The summary between rounds shows
  "Switch seats!" with an arrow animation.
- **A match is 2 rounds.** The final summary shows each player's total and
  the winner, with a cheerful animation for the winner and a "rematch"
  button.
- **One-player mode:** one 3-minute round. The best score on this device is
  saved and shown on the menu.

### Pause

Either player can pause at any time with `Esc`, or the on-screen pause
button. Both lanes freeze, timers included, and resume from exactly where
they stopped. A countdown of 3, 2, 1 runs before play resumes.

## Controls

| | Left | Right | Drop | Jump | Send item |
|---|---|---|---|---|---|
| Player 1 | `A` | `D` | `S` | `W` | `Q` |
| Player 2 | `←` | `→` | `↓` | `↑` | `Enter` |

- **One-player mode:** either set of keys works.
- **Keys belong to the lane, not the player.** The left/top lane always uses
  the left-hand keys, so players change seats between rounds (see Rounds and
  matches). This was said in the conversation, and the user didn't object.
- **Touch:** on a touchscreen each lane shows five big buttons (left, right,
  drop, jump, send). In the up-down layout, the top lane's buttons and
  text are flipped 180° so two players can face each other across a tablet
  lying flat.
- **Key combinations** must be checked on ordinary laptop keyboards, so that
  both players holding keys at once loses no presses (see Anti-goals).
  `Enter` replaces `Right Shift` because some laptops have no Right Shift or a
  tiny one. If a test shows ghosting, the builder may change the defaults.
  There is no key-remapping screen in this version. *(Claude's call.)*

## Levels per player

Each player picks a level before the match. It applies to their lane only.

| Level | Starting speed | Perfect zone | Coins |
|---|---|---|---|
| 🧝 Elf | Slow | Wide | More |
| 🎅 Santa | Normal | Normal | Normal |
| 🦌 Rudolph | Fast | Narrow | Normal |

The speed still rises over the round on every level.

**Keeping it fair:** chimneys and coins arrive **by time, not by distance**,
so every lane gets about the same number of chimneys and coins per round
whatever its speed. At a faster speed they're further apart and pass more
quickly. A level changes how hard each drop is, not how many chances there
are, so an Elf with good aim can outscore a Rudolph. *(Claude's call.)*

## Look and sound

- **Look:** a flat, friendly cartoon style, all drawn in code.
  - Round shapes with thick dark outlines and soft shading.
  - Characters: a chubby Santa, puffy smoke, bouncy coins, and presents
    with ribbons.
  - Squash and stretch on landings.
  - Snowy rooftops, warm window lights, and a night sky with a moon.
- **Sound:** cheerful sounds generated in code:
  - a ding for a perfect drop and a thud for coal;
  - a pling for each coin and a splat for a bomb;
  - a light jingle on the menu.
  - There's a mute button.

## Constraints

- One HTML file with no image or sound files, which opens offline from a
  double-click or any static host.
- Runs smoothly on an ordinary laptop with built-in graphics, at TV size
  too.
- Nothing during play depends on reading. The menu may have short words
  alongside icons.
- Saves only the one-player best score and settings, in the browser.

## Left to the builder

- The exact numbers: speed curve, wind strength, perfect-zone widths, jump
  height, hazard timing and scoring constants.
- How rooftops and chimneys are laid out. Random, but never with an
  impossible stretch.
- How the art and sounds are built in code.
- Menu screens and animations.
