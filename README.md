# Senja on Ice — Championship Curling

[![bounty](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/slow-respon/curling-game-20261231/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/slow-respon/curling-game-20261231/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

Championship curling at dusk on a frozen tropical lagoon: lanterns over the
sheet, a volcano on the horizon, gamelan chimes when you score.

## The game

- **Full curling rules** — 6 ends (or a 2-end quick match), 8 stones a side
  thrown alternately, real scoring (only the closest stone's team counts,
  one per stone nearer than the opponent's best), the **hammer** passing to
  the team that did not score, blank ends keeping the hammer, the
  free-guard zone shaded on the ice, hog-line and back-line removals.
- **Curl + sweeping physics** — choose the turn with Q/E, the stone bends
  more as it slows; hold SPACE while it slides and your two sweepers drop
  their brushes: friction falls, the stone runs further and the line holds,
  with a brush trail, ice spray and a stamina meter.
- **Called shots** — 1 DRAW, 2 GUARD, 3 TAKEOUT set the weight (takeout
  aims at the shot rock); a dotted simulation shows the predicted rest.
- **A rival skip that thinks** — six named rivals up a championship ladder.
  Each searches hundreds of candidate angle/weight/turn combinations on a
  copy of the ice, scoring guards, draws and takeouts by the position they
  leave; weaker rivals misread the ice, the Dusk Champion barely does.
- **Called-shot drills** — draw to the button, take out the shot rock,
  park the guard.
- Synthesized sound (release whoosh, sweeping hiss, granite clack, score
  chime), big readable HUD with end, hammer, score and stones remaining,
  mouse + keyboard + large touch buttons.

## Controls

Mouse aims, hold SPACE (or press and hold) to charge the weight, release to
throw. Q/E choose the turn, 1/2/3 call the shot, hold SPACE while sliding
to sweep, M mute, P pause, R menu.

## Run

Open `game/index.html` in a desktop browser (offline, no network, no build
step), or serve it with `node serve.ts`. The make.fun entry program is
`main.ts`: it copies `game/` and `screenshots/` to `/output` and writes
`dossier.json` with the vendored `vendor/makefun-game.ts`.

Built by Slow Respon for the make.fun curling bounty:
https://make.fun/bounty/best-curling-game-20261228-2125
