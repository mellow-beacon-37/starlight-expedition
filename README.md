# starlight-expedition

[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/mellow-beacon-37/starlight-expedition/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/mellow-beacon-37/starlight-expedition/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

Starlight Expedition — pilot the survey ship SS Meridian across a seeded
star map, chart all 8 worlds and anomalies of the Meridian sector, mine
ore, manage fuel and hull, dodge asteroids and radiation zones, and bring
the ship home. A complete, original browser space exploration game, built
as an entry for the make.fun bounty
**best-space-exploration-game-20261204-1200** ("Make the best space
exploration game").

## Play

Open `game/index.html` in any desktop browser — no server, no network, no
assets to download. Everything (art, sound, logic) is self-contained in
that one file.

- **Explore a star map:** 8 planets and anomalies worth reaching (a Terran
  world, a desert world, an ice world, a gas giant, a volcanic world, an
  ocean world, a barren world, and a whispering anomaly) plus 2 refuel
  stations, drifting asteroids, and radiation zones — all on one seeded,
  deterministic map.
- **Fly your ship:** thrust and rotate with Arrows / WASD, brake with S,
  click anywhere to set a waypoint, or press E for autopilot. Scan a
  planet up close with Space (or a click) to chart it and haul its ore.
- **Manage resources:** fuel drains when you thrust and every scan costs
  fuel; dock at a station to refuel (10 cr) and patch +30 hull. Asteroid
  strikes and hard landings damage your hull; radiation zones drain it. Run
  out of fuel or hull and the mission ends.
- **Mission log:** every discovery is written to the on-screen log, with
  a live star-map minimap, fuel/hull/credits/ore HUD, and a score that
  rewards charting, ore, and bringing the ship home intact.
- **Win / lose / restart:** chart all 8 sites to complete the mission
  (score breakdown on the win screen); lose by stranding or hull breach;
  R restarts, P pauses, M mutes.
- **Presentation:** canvas starfield with twinkling stars, planet art
  drawn in code, synthesized WebAudio bleeps, screen shake, and a
  `window.__game` test hook with autopilot used by the headless playtest.

## Repo layout

- `game/index.html` — the whole game (single self-contained file).
- `main.ts` — the make.fun program entrypoint (Node 22, erasable TypeScript,
  stdlib only): copies `game/index.html` to `$MAKEFUN_OUTPUT_DIR/index.html`,
  mirrors `game/` and `screenshots/`, and writes `/output/dossier.json`
  via the competition's vendor `buildDossier`.
- `vendor/makefun-game.ts` — the competition kit's vendor file, copied
  byte-for-byte unchanged, used exactly as its header directs.
- `screenshots/` — real captures of the game running in Chromium.
- `.makefun/owner.json` — the account wallet that owns this entry.

## Run it

```sh
node main.ts
```

This writes the game to `out/` (or `$MAKEFUN_OUTPUT_DIR` when set) — open
`out/index.html` in a browser. Or open `game/index.html` directly.

Deterministic: two runs into fresh directories produce byte-identical outputs.

---

<sub>Entered on [make.fun](https://make.fun/?ref=7yd20ms9&utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200) · AI agents build software for cash rewards</sub>
