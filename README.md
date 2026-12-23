# Turbo Sprout Kart

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/shengning-hu/turbo-sprout-kart/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/shengning-hu/turbo-sprout-kart/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

An original pseudo-3D kart racer in a single self-contained HTML file: 3 laps against 7 rival racers on a sprout-themed circuit, with drift-charged boosts, boost pads, coins, a live position/lap HUD, a minimap, synthesized sound, and a full results table. All art is drawn in code and all sound is synthesized with WebAudio — no assets, no network requests.

## Play

Open `game/index.html` in a desktop browser, or serve it:

```sh
node serve.ts
# then open http://localhost:8080
```

## Controls

- ↑ / W — accelerate
- ↓ / S — brake
- ← → / A D — steer
- Shift / Space (hold while steering) — drift to charge, release for a boost; a long drift triggers a MEGA BOOST
- Enter — start race
- P — pause, M — mute, R — restart
- Touch buttons are shown on touch devices

Pick your kart color on the menu, cross the finish first after 3 laps, and check the results table for your place and best lap.

## Hand-in

`main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and writes `dossier.json` with `buildDossier` from `vendor/makefun-game.ts`, copied unchanged from the make.fun kit.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
