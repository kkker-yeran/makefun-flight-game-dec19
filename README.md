# ✈ Sunset Valley — Ring Run & Landing

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/kkker-yeran/makefun-flight-game-dec19/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/kkker-yeran/makefun-flight-game-dec19/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

An original, complete flight game in one self-contained `game/index.html`
(canvas pseudo-3D, zero dependencies, no network — open it offline in any
desktop browser). Chase view over a recognisable river valley: gradient sky
and sun, snow-capped mountain ridges, patchwork fields, a winding river,
dirt road, pine trees and farmhouses — with a detailed red-and-white prop
plane in frame, banking and pitching as you fly.

**The run:** thread 14 chequered rings (bullseye = 500 pts), mind the stall
and low-altitude warnings, then drop the gear and land gently on the
runway (threshold stripes, centreline, edge + PAPI lights) for a graded
S/A/B/C landing bonus. Touch down hard, gear-up, or off-runway and you crash.

## How to play

| Input | Action |
|---|---|
| ← → / A D | bank left / right |
| ↑ ↓ / W S | climb / dive |
| Shift / Ctrl | throttle up / down |
| Mouse | steer (move to bank & pitch) |
| C | toggle cockpit view (panel gauges, yoke, canopy frame) |
| G | landing gear |
| M | sound on/off (WebAudio engine hum + ring chimes) |
| R / Space | restart / take off |

HUD: compass strip with heading, score, rings, timer, gear state, throttle
bar, next-ring distance + guide arrow, and round gauges for altitude,
airspeed and attitude (RPM in cockpit view).

## Run

Open `game/index.html` in a browser — that's it. Staged demo scenes for
screenshots live at `#shot1` (title), `#shot2` (rings), `#shot3` (cockpit),
`#shot4` (landing). `main.ts` (Node 22, standard library only) hands the
entry in: it copies `game/` + `screenshots/` to `/output` and writes
`dossier.json` with the vendored make.fun library.
