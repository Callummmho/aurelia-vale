# Aurelia Vale — The Sunshard Trail

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Callummmho/aurelia-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Callummmho/aurelia-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original open-world game in **one HTML file**, entered in
[make.fun's "Make the best open world game" bounty](https://make.fun/bounty/best-open-world-game-20261224-0000).
Open `game/index.html` in a desktop browser and play — fully offline, no
libraries, no network requests, no assets. Or serve it locally:

```sh
node serve.ts   # then open http://localhost:8080
```

## The quest

Dawn broke over Aurelia Vale and the great Sun Crystal shattered into **12
Sunshards**, scattered across the valley's landmarks. Explore the whole vale —
on foot or by cart — recover every shard, and bring the light back.

Landmarks on the golden trail: the Village Green, the Lake Shore, the
Lighthouse Point, the Pinewood, the Old Stone Bridge, the Sunflower Field,
the Windmill Hill, the East Watchtower, the Sunken Ruins, the Orchard, the
Whisper Falls, and the Crystal Shrine.

## Controls

| Input | Action |
|---|---|
| **W A S D** / arrows | Move (camera-relative) |
| **Mouse** | Look around (click captures the mouse, Esc releases) |
| **Shift** | Sprint |
| **Space** | Jump |
| **E** | Ride / leave the wooden cart |
| **M** | Full map of the vale |
| **R** | Restart the trail |
| **N** | Sound on/off |
| **Wheel** | Camera distance |

The HUD shows the current quest, a compass, a live minimap, and your shard
count. A golden beacon always marks the next shard. Collect all 12 to win;
your trail time is shown on the victory screen.

## What's in the world

- Procedural heightfield terrain ringed by snow-capped rim mountains, with a
  lake, pinewood, meadows, sunflower field and orchard
- A village with houses, market stalls, a well and lamps; a striped
  lighthouse; a turning windmill; sunken ruins; a watchtower; a crystal
  shrine; a waterfall; grazing sheep, circling birds and drifting clouds
- A visible stone trail (the route) linking every landmark
- A third-person traveller with animated limbs and a flowing scarf, plus a
  rideable cart for crossing the valley faster
- A full day/night cycle (dawn, day, dusk, starry night) driving sky colour,
  fog and sunlight; windows and lanterns glow as it darkens
- Generated WebAudio chimes and footsteps — no audio files
- Adaptive resolution: if the frame rate dips, pixel ratio steps down so play
  stays smooth; the canvas follows window resizes

## Technical notes

Hand-written WebGL1 with two small shaders; everything is vertex-coloured
geometry built in code (about 91k static triangles in one buffer, dynamic
actors rebuilt per frame). One analytic `groundH(x, z)` function drives the
terrain mesh, object placement, walking physics and the minimap, so they can
never disagree. Deterministic seeded layout: the valley is identical on every
visit. Screenshot viewpoints are built in for capture, e.g.
`game/index.html?view=lighthouse`, `?view=windmill`, `?view=ruins`,
`?view=lake`, `?view=village` (add `&day=0.72` for dusk, `&got=5` to show
progress); `shots.json` lists the captures in `screenshots/`.

`main.ts` (Node 22, standard library only) hands the entry in: it copies
`game/` and `screenshots/` to `/output` and writes `/output/dossier.json`
with `buildDossier` from `vendor/makefun-game.ts` (the make.fun kit library,
copied unchanged).

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?ref=36d5m5q9&utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
