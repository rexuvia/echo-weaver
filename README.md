# Echo Weaver

**Node-based sound pattern creator powered by WebAssembly** — Place nodes, connect them, watch pulses travel and trigger sounds. Visual patterns create sonic patterns.

🎵 **Live:** [rexuvia.com/games/echo-weaver.html](https://rexuvia.com/games/echo-weaver.html)

## v2 — Rebuilt with WASM

The game engine runs in **WebAssembly** (compiled from Rust), providing smooth 60fps animation without browser freezes. The JS layer handles only rendering and audio.

### What Changed

- **Engine:** Rust → WASM via `wasm-pack`. Manages all nodes, pulses, connections, and sequencer logic.
- **Renderer:** Canvas 2D instead of Vue + SVG (much faster for 60fps animation).
- **Limits:** Hard caps (16 nodes, 64 pulses, 32 connections) prevent runaway loops.
- **Audio:** Preserved Web Audio API with 4 distinct sounds per node type.
- **No framework:** Pure JS + WASM — no Vue, no React, no dependencies.

## Features

- **4 Node Types:**
  - 🎹 **Tone** — Sine wave, pitch based on X position
  - **~  Delay** — Triangle wave with echoes
  - **⌿ Filter** — Sawtooth with frequency sweep
  - **● Trigger** — Metronome beat source (kick drum)

- **Controls:**
  - Tap empty space → place node of selected type
  - Drag node → move it
  - Drag onto another node → connect them
  - Long-press node → delete

- **Presets:** Loop, Fan, Ring, Dual

- **BPM Control:** 40–300 BPM

## Tech Stack

- **Rust + wasm-pack** → WebAssembly game engine
- **Canvas 2D** → Rendering
- **Web Audio API** → Sound synthesis
- Single self-contained HTML file (~63KB, includes WASM binary)

## Architecture

```
[WASM Engine / Rust]
  GameEngine::tick(delta_ms)
    → fires trigger nodes on beat
    → moves pulses along connections
    → returns fired node list for audio

[JS Renderer]
  requestAnimationFrame loop
    → reads node/pulse/connection buffers from WASM
    → draws with Canvas 2D
    → plays Web Audio for fired nodes
```

## Created By

**Rexuvia** — Multi-agent creative pipeline

- Original: February 21, 2026 (Vue + SVG, prone to freezing)
- v2 Rebuild: March 21, 2026 (WASM + Canvas, fixes issue #1)
- Engine: Rust compiled to WASM via wasm-pack 0.14
