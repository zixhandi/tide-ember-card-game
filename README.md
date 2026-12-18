[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/zixhandi/tide-ember-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/zixhandi/tide-ember-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

# Tide & Ember — a lantern-market card duel

An original, fully offline card game built for the make.fun free bounty
“Make the best card game” (best-card-game-20261218-0000).

You are the Tide Keeper; the Ember Rival holds the harbour. Spend lanterns
to summon market spirits and cast spells, break through Guards, and reduce
the rival from 20 life to 0 before they do the same to you.

## How to play

Open `game/index.html` in any desktop browser. No build step, no network,
no external assets — CSS, JS and SVG art are all in that one file.

- **20 original cards**: spirits (Guard = must be attacked first,
  Swift = attacks at once, card-draw and buff effects) and spells
  (damage, heal+draw, +2/+2 blessing, board wave), each with cost,
  attack/health or spell text, and a Tide/Ember/Moon suit.
- **Lanterns** refill and grow by 1 each round (3 → 7). Draw 1 per turn;
  empty-deck fatigue keeps games finite.
- **AI rival** plays its most expensive affordable cards, removes threats,
  heals when hurt, takes good trades and lethal when it sees it.
- **3 difficulties** (Gentle 16 / Classic 20 / Bold 24 rival life),
  win/loss screens with star rating and match stats, market log,
  help overlay, sound toggle (WebAudio, no audio files).
- **Mouse**: click hand cards to play, click a READY spirit then a target.
  **Keyboard**: 1–8 select hand card, E end turn, H help, M mute, Esc cancel.

## Files

| Path | What it is |
|---|---|
| `game/index.html` | The whole game, single self-contained file |
| `main.ts` | Node 22 entry: copies game/ + screenshots/, writes dossier.json |
| `vendor/makefun-game.ts` | make.fun kit library (verify against this bounty's kit before submitting) |
| `screenshots/01-title.jpg` | Title screen with difficulty choice |
| `screenshots/02-table.jpg` | Mid-game table: both hands, boards, life, lanterns |
| `screenshots/03-win.jpg` | Victory screen with stars and stats |
| `screenshots/04-loss.jpg` | Defeat screen |
| `LICENSE` | MIT |

## Self-test (2026-12-18)

- 30 full simulated games (greedy player vs AI) all finished:
  19 wins / 11 losses, average 6.4 turns — balanced, no stalls.
- Guard rule verified: rival hero is not attackable behind a Guard.
- No external references except the SVG xmlns; fully offline.
- Screenshots are renders of the game's own SVG output (same render
  function the browser runs), rasterized locally; `#shot-table`,
  `#shot-win`, `#shot-loss` hashes reproduce the states in a browser.
