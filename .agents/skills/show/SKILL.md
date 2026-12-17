---
name: show
description: Explain code, flows, options, or UI visually with diagrams, code-shape views, HTML visuals, or real-component screenshots.
---

# Show

**Intent.** Make the current topic clear at a glance. Skip preamble, keep prose brief, and choose the smallest visual that carries the key point without overwhelming the reader.

## Pick the right view

- **Logic / control flow:** short pseudocode or indented call tree.
- **UI structure / ownership:** compact component tree or shallow file tree naming only boundaries and state that matter.
- **Interactions / state transitions:** Mermaid diagram (`sequenceDiagram`, `flowchart`, `stateDiagram`).
- **Changes to existing code or layout:** focused `diff` showing only what moves, changes, or is removed; show a whole block only when most of it is new.
- **Dense comparison or explorable model:** one self-contained HTML page attached to the reply—never rely on local `open` on cloud machines.
- **App UI / layout proposals:** capture the real screen or a real-component mockup in the app's screenshot workflow using real labels and desktop + mobile widths—never hand-drawn HTML imitations.

## Done

Each visual sits next to the few lines it supports and includes only the calls, files, props, states, and boundaries needed for the current question or decision.
