# Fluxion

**Interactive Dynamical Systems Discovery Environment**

**Author:** Saket Gangulakunti  
**License:** GNU General Public License v3.0  
**Platforms:** Windows • macOS • Linux  
**Status:** Medium-research-grade foundation (~professional architecture, substantial core complete)

---

## Overview

Fluxion is a high-performance native application for interactive exploration and discovery of spatiotemporal dynamical systems, with integrated high-quality celestial mechanics visualization.

It is aimed at research-oriented users working in nonlinear dynamics, complex systems, celestial mechanics, and related fields.

### Core Capabilities (Current Scope)

- Fast native architecture for 3D scientific visualization
- Interactive phase-space and attractor exploration (framework)
- Hybrid symbolic + neural-style equation discovery (SINDy-inspired library + neural path)
- Real-time “what-if” intervention interface on discovered models
- High-quality approximate solar-system ephemeris:
  - Sun + 8 planets + Pluto
  - Major moons (Galilean, Titan, Enceladus, Rhea, Iapetus, Tritons, Uranian moons, Phobos/Deimos, Moon)
  - Keplerian propagation with Newton-solved eccentric anomaly
- Orbital elements → Cartesian state conversion
- Numerical integration: Euler, classical RK4, adaptive-style path (Ultra Mode)
- **Ultra Mode**: 4× render scale, ray-tracing path flag, advanced shadow sample counts, hyper-accuracy numerical tolerances (1e-12)

### Design Philosophy

Fluxion prioritizes:
- Clean, modern C++20 architecture
- Research-usable numerical foundations
- Clear separation of science, celestial, discovery, rendering and UI layers
- Open-source (GPL-3.0) with full attribution to Saket Gangulakunti

---

## Building

### Requirements
- CMake ≥ 3.20
- C++20 compiler (GCC, Clang, or MSVC)
- Optional: Vulkan SDK for future rendering backend

### Linux / macOS
```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DFLUXION_ENABLE_ULTRA=ON
cmake --build . --config Release -j$(nproc)
```

### Windows
```bat
mkdir build
cd build
cmake .. -G "Visual Studio 17 2022" -A x64 -DFLUXION_ENABLE_ULTRA=ON
cmake --build . --config Release
```

Binary appears in `build/bin/`.

---

## Ultra Mode

```bash
./fluxion --ultra
```

Enables:
- 4× internal rendering resolution scale
- Ray-tracing code path preparation
- Higher shadow sample counts
- Tighter integrator & discovery tolerances

---

## Project Layout

```
Fluxion/
├── include/fluxion/
│   ├── core/          Math, Application, Engine, Config, Logger
│   ├── render/        Renderer, UltraMode, Camera, Scene
│   ├── ui/            MainWindow, Viewport, ControlPanel
│   ├── science/       Integrator, DynamicalSystem, PhaseSpace
│   ├── celestial/     CelestialBody, Ephemeris, SolarSystem, OrbitalMechanics
│   └── discovery/     EquationDiscoverer, SymbolicRegression, NeuralODE
├── src/               Matching implementations
├── scripts/           Platform build helpers
├── assets/
├── CMakeLists.txt
├── LICENSE
└── README.md
```

---

## Current Completeness (Agreed Scope)

| Area                          | Status                          |
|-------------------------------|---------------------------------|
| Project architecture          | Professional                    |
| Numerical integrators         | Medium-research (RK4 + adaptive path) |
| Celestial ephemeris           | Substantial approximate library |
| Equation discovery            | SINDy-style + neural interface  |
| What-if simulation            | Functional skeleton             |
| Ultra Mode                    | Implemented (flags + tolerances)|
| UI framework                  | Native window skeleton          |
| Full ray-traced renderer      | Prepared (not production)       |
| High-precision JPL kernels    | Out of current scope            |

This version is a solid medium-research-grade foundation ready for continued development toward full research use.

---

## License

Copyright (C) 2026 Saket Gangulakunti  

This program is free software under the GNU General Public License v3.0.  
See the `LICENSE` file for the full text.

---

## Disclaimer

Fluxion is research-oriented software. Celestial positions are approximate (Keplerian). Equation discovery results and numerical integrations should be independently validated before any scientific conclusions are drawn.
