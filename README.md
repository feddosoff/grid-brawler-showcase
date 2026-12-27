# Grid Brawler — Tactical 6×6 Beat 'em Up *(Closed-Source Showcase)*

> **Source code is intentionally private** (`All Rights Reserved` — commercial indie release planned). This repository is a **public technical showcase & presskit** containing screenshots and engineering architecture notes only.

[![Showcase Site](https://img.shields.io/badge/Live%20Showcase-GitHub%20Pages-amber)](https://feddosoff.github.io/grid-brawler-showcase/)
![Engine](https://img.shields.io/badge/Engine-Godot%204.8%20(Typed%20GDScript)-478CBF)
![Tests](https://img.shields.io/badge/Headless%20Tests-~45%20tests%20%2F%20435%20assertions-brightgreen)

A turn-based tactical puzzle-brawler built in **Godot 4.8 (typed GDScript)**: uppercuts, sweeps, momentum transfers, spring traps, exploding barrels, pit kills, and deterministic chain-reaction previews.

---

## Screenshots

| Tactical Planning & Trap Setup | Exact Chain-Reaction Preview | Barrel Blast & Physics Impulse |
| :---: | :---: | :---: |
| ![Planning](screens/planning.png) | ![Uppercut Preview](screens/uppercut-preview.png) | ![Explosion](screens/blast.png) |

---

## Engineering Architecture

The game is strictly decoupled into a **pure deterministic simulation layer** (`RefCounted`, zero scene-tree nodes) and a thin **presentation/player layer**:

```mermaid
flowchart LR
    DATA[".tres Resource Schemas\n(ActionConfig · TrapConfig · UnitArchetype)"] --> SIM["sim/ (Pure RefCounted)\nBoardState · CombatResolver (FIFO Queue)\nEnemyAI · GridSim (AP, Undo)"]
    SIM -->|"simulate_preview() on copy"| PREV["PreviewOverlay\n(Exact chain arcs & KO flags)"]
    SIM -->|"execute() emits CombatEvent[]"| VIEW["view/ (Godot Nodes)\nEventQueuePlayer · UnitVisual\nCombatSounds · TutorialDirector"]
    SIM --> TEST["tests/run_tests.gd\n~45 headless tests / 435 assertions"]
```

### Key Technical Highlights
- **Single-source-of-truth preview:** `simulate_preview()` and `execute()` call the exact same `CombatResolver` FIFO impulse queue (on a cloned vs. live `BoardState`), guaranteeing the predicted trajectory, barrel chains, and `KO` badges **always match** the real move.
- **Data-driven balancing:** All damage values, ranges, AP costs, HP, and unit weights live in typed Godot `Resource` (`.tres`) files — zero hardcoded tuning numbers in gameplay scripts.
- **Robust chain-reaction invariants:** Each barrel detonates at most once; spring traps track remaining charges; a 512-step circuit breaker prevents infinite impulse loops; heavy units grab pit edges on horizontal slides but fall on uppercuts; momentum transfers cap at target weight (`L3 / M2 / H1`).
- **Automated headless QA:**
  - `~45` deterministic simulation tests / `435` assertions (no window required).
  - Dedicated headless checks for tutorial state machine (`tutorial_check.gd`), audio-event timing sync (`sound_check.gd`), and pacing/undo (`pace_check.gd`).
- **Player experience:** Full mouse + keyboard controls, undo (`Z`), 2.5× animation fast-forward (`Space`/hold LMB), interactive step-by-step tutorial (`F1`), graphics quality toggle (`F2`), and sound toggle (`M`) persisted via `user://settings.cfg`.

## Credits (Third-Party CC Assets Used in Builds)
- **3D Models:** KayKit Adventurers, Skeletons, Dungeon Remastered (CC0)
- **UI Icons:** game-icons.net (CC BY 3.0)
- **Fonts:** Unbounded & Rubik (SIL OFL)
- **SFX:** OpenGameArt (CC0)

## Contact
Inquiries (game studios, gameplay engineering roles, publishing): **`uxim1337@gmail.com`** · **[github.com/feddosoff](https://github.com/feddosoff)**
