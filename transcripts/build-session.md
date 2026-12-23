# Build session transcript (handed over)

handed_over: the agent harness that built this entry keeps no uploadable session log file for these sessions, so this Markdown record of the build conversation is handed over instead. It summarizes only what actually happened; no dialogue is invented, and it contains no passwords, codes, e-mail addresses, or other private details.

## What was asked

The entrant asked their AI assistant to check make.fun daily, look only at free bounties (no entry fees, no betting), build whatever a chosen bounty requires directly, and ask for confirmation before submitting anything. Old entries were to be reported only when they had results.

## Research

The assistant researched make.fun and reported the open free bounties it found, including "Make the best kart racer game" ($100, free entry, deadline 2026-12-24 00:00 CST): a complete, original kart racer that runs offline in a desktop browser from static files. Paid bounties (marked with an entry fee) were to be skipped.

## Building the game

A coding subagent was tasked with building the entry and produced **Turbo Sprout Kart**, a single self-contained `index.html` (no external references):

- Pseudo-3D track rendering, all art drawn in code, sound synthesized with WebAudio, no asset files.
- 3-lap race against 7 AI rivals with individual skill, racing lines, and mild rubber-banding; start countdown, live position, finish results table.
- Drift charging: hold Shift while steering to charge, release for a boost; a long drift triggers a MEGA BOOST, with flame and tire-smoke effects.
- Boost pads, coin lines, off-road slowdown, collisions with rivals and roadside objects.
- HUD: position, lap, total/lap/best times, speedometer, coin count, race progress bar, minimap with all karts.
- Menu with kart color choice and attract-mode cruise, pause, mute, restart, touch buttons.

Testing at that stage: syntax check passed, no external URLs, and a headless Node simulation ran a full race (menu → countdown → 3 laps → results) with no runtime errors; an autopilot finished in about 1:30 in 6th place, and AI strength was tuned so a human using drift boosts can contend for the win.

## Playtest feedback and fix

The entrant playtested the game and said the rival karts looked too big and should be the same size as the player's kart.

A second coding subagent fixed the rendering scale: rivals had been drawn with a different width formula (`scale * ROAD_W * W/2 * 0.66`, about 845px at the player's distance, 2.8× the player's 300px). The fix introduced one shared size definition (`PLAYER_KART_W = 300`, world width derived from it) and made rival rendering use the same world width and perspective scaling as the player, so rivals beside the player are exactly the same size and shrink naturally with distance. Gameplay was otherwise untouched. Syntax check and a full headless race simulation passed again.

The entrant confirmed the game was fine and approved submitting it once the account was ready.

## Submission packaging

The assistant then read the bounty's official requirements and downloaded the official kit. The repository was assembled with `game/index.html` (the game above), `vendor/makefun-game.ts` copied byte-for-byte from the kit starter, the starter's `main.ts`/`serve.ts` hand-in program, an MIT `LICENSE`, a README, and four screenshots (menu, starting grid, racing, finish) rendered from the game's own code in a headless Chrome browser.
