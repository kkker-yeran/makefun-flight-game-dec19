# ✈ Sunset Valley — Ring Run & Landing

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/kkker-yeran/makefun-flight-game-dec19/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/kkker-yeran/makefun-flight-game-dec19/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

An original, complete little flight game in one self-contained `game/index.html` (canvas pseudo-3D, zero dependencies, no network — open it offline in any desktop browser). Chase view over a river valley: gradient sky and sun, snow-capped ridges, patchwork fields, winding river, dirt road, pine trees and farmhouses, with a detailed red-and-white prop plane banking and pitching in frame. Thread 14 chequered rings (bullseye = 500 pts), mind stall and low-altitude warnings, then drop the gear and land gently on the runway (threshold stripes, centreline, edge + PAPI lights) for a graded S/A/B/C bonus; touch down hard, gear-up, or off-runway and you crash.

## How to play

← → / A D bank · ↑ ↓ / W S climb/dive · Shift/Ctrl throttle · Mouse steer · C cockpit view (gauges, yoke, canopy) · G gear · M sound (WebAudio hum + chimes) · R/Space restart/take off. HUD: compass, score, rings cleared, timer, gear, throttle, next-ring distance + guide arrow, altitude/airspeed/attitude gauges (RPM in cockpit).
Open `game/index.html` in a desktop browser — that's all. Demo scenes: `#shot1` title, `#shot2` rings, `#shot3` cockpit, `#shot4` landing. `main.ts` (Node 22, stdlib only) copies `game/` + `screenshots/` to `/output` and writes `dossier.json` via the vendored make.fun library.
