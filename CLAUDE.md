# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Sunset Rush: a pseudo-3D browser racing game. The whole game is a single self-contained `index.html` (markup, CSS and JS inline). There is no build step, package manager, linter or test suite.

The repo is `racer/` inside the `Desktop\Claude` workspace. The `Claude` folder itself is not a git repo. Remotes: `origin` (rystechsys/racer) and `claude` (rystechsys/claude).

## Running

Open `index.html` in a browser, or serve it with `python -m http.server 8000`. Google Fonts (Russo One, Barlow) load from the web. Without a connection the canvas text falls back to `sans-serif`.

## Architecture

All game code lives in one block-scoped `<script>{ ... }</script>` and is organised around a single mutable state object `S`, which `reset()` recreates on each run.

- **Loop:** `loop` runs `update(dt)` then `draw()` each frame, with `dt` capped at 50ms. The loop stops (it no longer calls `requestAnimationFrame`) when `S.run` is false, and `start()` restarts it. `crash()` sets `S.run=false`, saves the best score to `localStorage` (`sr-best`) and shows the `#over` card. The last line draws one static frame behind the start card.
- **Road rendering:** `draw()` renders the road by scanlines (every 2px from `hz`, the horizon, down). Depth is `z = 200/d`, where `d` is the pixel distance below the horizon. Road half-width `rw` and the `shift(d)` curve offset are derived from `d`. Traffic cars use the same projection (`d = 200/r`), so changes to the road projection must be mirrored in the traffic block.
- **World units:** `S.pos` and `car.z` are world distance. `S.px` is the player's lateral position, where lane offsets are -.62, 0 and .62 and the road edge is at ±1. `|px|>1.05` counts as off-road, which caps speed at 90 and adds screen shake. Car-to-player distance is `r = c.z - S.pos`.
- **Speed:** `S.spd` is the displayed km/h and is converted with `v = spd*.25` for movement. Caps are 100 km/h, 150 with nitro and 90 off-road. The README rules and the `max` line in `update()` must stay in sync.
- **Traffic:** `S.cars` holds recycled car objects. When a car falls behind the player (`r<.2`) it is respawned ahead and awards +25 score. The collision check is `r` in (.35, .9) and lateral distance < .27.
- **Cockpit/HUD:** `cockpit()` draws the dashboard, speed readout, nitro bar, the steering wheel (rotated by `S.steer`) and the score, all on the same canvas.
- **Input:** keyboard state is kept in `K`, keyed by lowercase `e.key`. Touch state is kept in `T` (left half, right half, or two fingers for nitro). `touches()` is bound on `#wrap` with `touch-action:none`.

## Conventions

The code is deliberately compact (terse names, multiple statements per line). Match that style when editing. Keep the game in a single file with no dependencies, as the README promises.
