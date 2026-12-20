# HoloLearn

A 3D holographic physics and math renderer optimized for Pepper's Ghost pyramid displays. Run it in a browser, place a 4-face acrylic pyramid on your screen, and watch orbital mechanics, wave interference, DNA helices, and Lorentz attractors float in mid-air.

## Features

| Demo | Concept |
|------|---------|
| **Orbital Mechanics** | Planets orbiting a star with moons |
| **Wave Interference** | Two-source wave superposition |
| **DNA Helix** | Double helix with base pairs |
| **Lorentz Attractor** | Chaos theory strange attractor |

## Pepper's Ghost Layout

The screen is split into 4 quadrants, each showing the same 3D scene from a different angle (front, right, left, back). When you place a 4-face acrylic pyramid at 45° on your screen, the reflections combine into a floating 3D hologram in the center.

## Controls

- `1` — Orbital Mechanics
- `2` — Wave Interference  
- `3` — DNA Helix
- `4` — Lorentz Attractor
- Mouse drag — Rotate view (for development, without pyramid)

## Tech Stack

- **Three.js (r160)** — 3D WebGL rendering
- **HTML5 Canvas API** — multi-panel split-screen renderer
- **Vanilla JavaScript** — no build step, runs in any browser

## Installation

```bash
git clone https://github.com/dino8652/HoloLearn.git
cd HoloLearn
# Open src/index.html in any modern browser
```

## MIT Relevance

Demonstrates: 3D computer graphics, WebGL shaders, real-time animation, mathematical modeling (differential equations, orbital mechanics, chaos theory), spatial reasoning, and hardware-software integration (physical pyramid + digital display).

## Physics Behind It

- **Orbital**: Newtonian gravitation approximated via circular motion
- **Waves**: `sin(kx - ωt)` superposition of two coherent sources
- **DNA**: Parametric helix `r cos(θ), r sin(θ), z` with base-pair connectors
- **Lorentz**: `dx/dt = σ(y-x), dy/dt = x(ρ-z) - y, dz/dt = xy - βz`
