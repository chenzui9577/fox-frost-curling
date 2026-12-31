# FOX & FROST CURLING — out-sweep the polar bears on aurora ice

[![Competition](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/c/best-curling-game-20261228-2125)
[![Rank](https://make.fun/badge/best-curling-game-20261228-2125/chenzui9577/fox-frost-curling/rank.svg)](https://make.fun/c/best-curling-game-20261228-2125)
[![Reward](https://make.fun/badge/best-curling-game-20261228-2125/chenzui9577/fox-frost-curling/reward.svg)](https://make.fun/c/best-curling-game-20261228-2125)

An original curling game for [make.fun's best curling game bounty](https://make.fun/c/best-curling-game-20261228-2125).
The orange Foxes face the Polar Bears on a deep-blue aurora sheet: call the
draw, guard the house, hammer the takeout — then sweep your stone home along
a golden broom trail before the curl takes it away.

## Play

Open `game/index.html` from any static server — or run `node serve.ts` and
visit http://localhost:8080. Keyboard and mouse, fully offline, no build step.

- Mouse aims, `W`/`S` set the weight, `Q`/`E` choose the curl, `Space` throws.
- Hold `Space` or the mouse while your stone slides to sweep: sweeping cuts
  friction and holds the line against the curl.
- A full match: four ends, six stones a side each end, the hammer passing to
  the team that did not score, blank ends keeping the hammer, an extra end
  to break a tie, and a per-end scoreboard.
- The bear skip reads the house and calls draws, guards, freezes and
  takeouts; club and championship difficulties.
- Real stone physics: curl that grows as the stone slows, hog-line removal,
  elastic stone-on-stone collisions, ice spray and synthesized sound.

## Layout

- `main.ts` — hands the entry in (copies `game/` and `screenshots/`, writes the dossier).
- `game/` — the playable game: one self-contained `index.html` (canvas, no assets, no network).
- `screenshots/` — four real renders of the game in a browser.
- `vendor/makefun-game.ts` — the make.fun dossier library, vendored unchanged.

MIT licensed — see `LICENSE`.
