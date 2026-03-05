# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file browser game: `parking_game.html`. No build step, no dependencies, no package manager — open directly in a browser.

## Architecture

Everything lives in one HTML file with three sections:

**CSS** — All styling inline in `<style>`. Uses CSS variables via JS (palette colors injected at runtime), flexbox layout, and `@keyframes` animations.

**HTML** — Two top-level screens toggled via `display:none/flex`:
- `#start-screen` — color picker + start button
- `#game-area` — canvas + HUD + overlay (`#ov`)

**JavaScript** — Single `<script>` block, no modules. Key globals:

| Variable | Purpose |
|---|---|
| `PALS` | 8 colour palettes; `pal` = currently selected |
| `LEVELS` | Array of 6 level configs (roads, walls, park spot, start, cars, boosts, cones, time) |
| `car` | Player state `{x,y,a,spd}` |
| `mCars` | Live copies of current level's obstacle cars (waypoint AI) |
| `lvBoosts/lvCones` | Level-local copies of pickups and cone obstacles |
| `lv,sc,li,timer,invF,boostFr` | Game state: level index, score, lives, countdown timer, invincibility frames, boost frames |

**Road/Wall system** — Levels define `roads[]` (drawn, visual only) and `walls[]` (axis-aligned rectangles used for collision). Constants `CX1=310 CX2=470 CY1=185 CY2=355` define the standard cross-road grid.

**Collision** — `hitsWall(x,y,a)` rotates player car corners and tests each against every wall rect and cone. `hitsMC(x,y,a)` tests against axis-aligned bounding boxes of moving cars. Corner unstuck logic: when both forward and backward directions are blocked, the car walks backward along its facing angle in 2px steps.

**AI** — `updMCars()`: each moving car follows a `wps[]` waypoint array. It smoothly rotates toward the next waypoint (max 0.1 rad/frame) and advances at constant `spd`. Waypoints loop.

**Particles** — Unified `parts[]` array; type `'spark'` for crashes, `'conf'` for confetti, handled in `updParts()`/`drawParts()`.

**Audio** — Web Audio API only. Two oscillators (sawtooth + square) through a lowpass filter for engine sound. Procedural noise buffer for crash. Tone sequences for win/boost.

## Level Design Rules

When adding or editing levels, ensure:
- Parking spot `{x,y,w,h}` center must be reachable from `start` without passing through any wall
- Parking spot must lie fully within a road rectangle (not inside a `walls[]` entry)
- Moving car waypoints must stay on roads (check against wall rects manually)
- Moving car initial `a` (angle) should point toward the **first** waypoint to avoid jarring startup turns
- Start position must be far enough from any moving car's patrol zone, or rely on the 160-frame invincibility buffer
הצבע האהוב עלי הוא ורוד