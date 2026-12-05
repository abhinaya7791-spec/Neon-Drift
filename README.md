
# G0051 – NEON DRIFT

A futuristic 2D top-down neon arcade racing game built with vanilla HTML5 Canvas, CSS3, and JavaScript.

## Project Overview

Neon Drift is a 2D arcade racing game focused on drifting through neon tracks and collecting boost energy.

Players progress through two levels with different challenges, collect Energy Cores, earn points, and aim to achieve victory.

## Project Files

- `index.html` — Game interface, HUD, menu, level selection, and game-state overlays.
- `style.css` — Dark futuristic neon theme.
- `game.js` — 2D game engine, drift physics, collision detection, particle effects, and state management.
- `README.md` — Project and gameplay documentation.

## Controls

| Key | Action |
| --- | --- |
| W / Arrow Up | Accelerate |
| S / Arrow Down | Brake / Reverse |
| A / Arrow Left | Steer Left |
| D / Arrow Right | Steer Right |
| Space | Activate Boost |
| Esc / P | Pause or Resume |
| R | Quick Restart |

## Keyboard Control Guide

### Movement Controls

- Hold `W` or `Arrow Up` to accelerate.
- Hold `S` or `Arrow Down` to brake or reverse.
- Hold `A` or `Arrow Left` to steer left.
- Hold `D` or `Arrow Right` to steer right.
- Release the movement key to stop sending that direction's input.

### Boost Control

- Press and hold `Space` to activate boost.
- Boost is available when sufficient boost energy has been collected.

### Pause and Restart

- Press `P` to toggle pause and resume.
- Press `Escape` to close an active modal when applicable, otherwise toggle pause.
- Press `R` to restart the active level.

### Keyboard Input Behaviour

- The game tracks currently pressed keys.
- Movement inputs are maintained while their keys are held.
- Releasing a key removes that input from the active key state.
- When the browser window loses focus, the keyboard input state is cleared.

## Levels & Objectives

### Level 01 — DRIFT TRAINING

- Track: Single-screen closed neon training circuit.
- Hazards: None.
- Timer: Elapsed training timer.
- Objective: Collect 6 Energy Cores to unlock Level 2.

### Level 02 — NEON CHALLENGE

- Track: Larger multi-chicane circuit with camera tracking and mini-map.
- Hazards: 7 animated moving neon blockers.
- Lives: 3.
- Timer: 75-second countdown.
- Objective: Collect 10 Energy Cores before time expires or all lives are lost.

## Scoring & Mechanics

- Drifting earns continuous drift points.
- Each Energy Core restores 25% Boost Energy and awards 150 points.
- Level 1 completion awards 400 bonus points.
- Level 2 victory awards 600 base bonus points plus remaining-time and remaining-lives bonuses.

## Game Flow

| State | Description |
| --- | --- |
| MENU | Main game menu |
| PLAYING | Active gameplay |
| PAUSED | Temporarily paused gameplay |
| LEVEL_COMPLETE | Level 1 completed |
| WIN | Game successfully completed |
| GAME_OVER | Unsuccessful game session |

### Gameplay Progression

1. Start the game from the main menu.
2. Enter a playable level.
3. Control the vehicle around the neon track.
4. Collect Energy Cores.
5. Complete the level objective.
6. Restart when another attempt is needed.

## Technical Overview

- Rendering: HTML5 Canvas 2D.
- Programming: Vanilla JavaScript.
- Styling: CSS3.
- Animation: requestAnimationFrame.
- Timing: Delta-time based animation loop.
- Physics: Arcade-style drifting.
- Track: Spline-based geometry.
- Effects: Particles, sparks, and neon tire marks.
- Dependencies: No external frameworks or libraries.

## Running Locally

### Method 1 – Direct File Launch

Open `index.html` in a modern web browser.

### Method 2 – Local Static Server

Run:

```bash
python -m http.server 8080
```

Open:

```text
http://localhost:8080
```

Alternatively:

```bash
npx serve .
```

## Project Information

- Project ID: G0051
- Project Name: Neon Drift
- Category: Racing
- Difficulty: Medium
- Technology: HTML5, CSS3, JavaScript
- Game Type: 2D Arcade Racing
- Levels: 2

---

**Neon Drift – Drift, Collect, Boost, and Win!**
