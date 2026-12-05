
# G0051 – NEON DRIFT

A futuristic 2D top-down neon arcade racing game built with **vanilla HTML5 Canvas, CSS3, and JavaScript** — zero frameworks, libraries, or external dependencies.

## Project Overview

Neon Drift is a 2D arcade racing game focused on drifting through neon tracks and collecting boost energy.

Players progress through two levels with different challenges, collect Energy Cores, earn points, and aim to achieve victory.

## Project Files

The application consists of three source files plus documentation:

- `index.html` — Responsive game interface, telemetry HUD, title screen, level selection modal, and game-state overlays.
- `style.css` — Full-screen dark futuristic neon theme with cyan (`#00f5ff`), electric blue (`#0088ff`), purple (`#9d4edd`), and magenta (`#ff00cc`) accents.
- `game.js` — Modular 2D game engine featuring a `requestAnimationFrame` delta-time loop, spline track geometry, drift physics, collision detection, particle effects, and state machine.
- `README.md` — Project information, gameplay instructions, mechanics, and technical documentation.

## Controls

| Key | Action |
| --- | --- |
| `W` / `Arrow Up` | Accelerate |
| `S` / `Arrow Down` | Brake / Reverse |
| `A` / `Arrow Left` | Steer Left |
| `D` / `Arrow Right` | Steer Right |
| `Space` | Activate Boost (when boost energy is available) |
| `Esc` / `P` | Pause or Resume |
| `R` | Quick Restart (active level) |

## Levels & Objectives

### Level 01 — DRIFT TRAINING

- **Track:** Single-screen closed neon training circuit auto-fitted to the viewport.
- **Hazards:** None (practice-focused arena).
- **Timer:** Elapsed training timer (no countdown pressure).
- **Objective:** Master drifting and collect **6 Energy Cores** to unlock Level 2 (`LEVEL_COMPLETE`).

### Level 02 — NEON CHALLENGE

- **Track:** Larger, tighter multi-chicane circuit with smooth camera tracking and mini-map.
- **Hazards:** 7 animated moving neon blockers and 3 Lives.
- **Timer:** 75-second countdown timer.
- **Objective:** Collect **10 Energy Cores** before time expires or all lives are lost to achieve victory (`WIN`).

## Scoring & Mechanics

- **Drifting:** High-speed cornering or brake-assisted turns lower lateral grip for controlled arcade slides, leaving neon tire marks, sparks, and earning continuous drift points.
- **Boost Energy Cores:** Each collected core restores `+25%` Boost Energy and awards `+150` points.
- **Level 1 Completion:** Awards `+400` bonus points.
- **Level 2 Victory:** Awards `+600` base bonus plus remaining-time and remaining-lives bonuses.

## Game Flow

The game uses six main states to manage gameplay:

| State | Description |
| --- | --- |
| `MENU` | Displays the main game menu. |
| `PLAYING` | Runs active gameplay. |
| `PAUSED` | Temporarily pauses gameplay. |
| `LEVEL_COMPLETE` | Indicates successful completion of Level 1. |
| `WIN` | Indicates successful completion of the game. |
| `GAME_OVER` | Represents an unsuccessful game session. |

### Gameplay Progression

1. Start the game from the main menu.
2. Select and enter a playable level.
3. Control the vehicle and navigate the neon track.
4. Collect Energy Cores to earn points and restore boost energy.
5. Complete the level objective to progress or win.
6. Use restart when another attempt is needed.

## Technical Overview

- **Rendering:** HTML5 Canvas 2D.
- **Programming Language:** Vanilla JavaScript.
- **Styling:** CSS3.
- **Animation:** `requestAnimationFrame`.
- **Game Timing:** Delta-time based animation loop.
- **Game Physics:** Arcade-style drifting and vehicle movement.
- **Track System:** Spline-based track geometry.
- **Collision System:** Game-object collision detection.
- **Visual Effects:** Particle effects, sparks, and neon tire marks.
- **Dependencies:** No external frameworks or libraries required.

## Running Locally

Because Neon Drift uses zero external modules or network dependencies, it can run locally.

### Method 1 – Direct File Launch

1. Open the project folder.
2. Locate `index.html`.
3. Open it using a modern web browser.

### Method 2 – Local Static Server

Run either command from the project directory:

```bash
npx serve .
```

Or:

```bash
python -m http.server 8080
```

Then visit:

```text
http://localhost:8080
```

## Project Information

- **Project ID:** G0051
- **Project Name:** Neon Drift
- **Category:** Racing
- **Difficulty:** Medium
- **Technology:** HTML5, CSS3, JavaScript
- **Game Type:** 2D Arcade Racing
- **Levels:** 2

---

**Neon Drift – Drift, Collect, Boost, and Win!**
