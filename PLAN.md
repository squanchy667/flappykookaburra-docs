# FlappyKookaburra — Master Plan

## Vision

FlappyKookaburra reimagines the classic Flappy Bird with an Australian twist. Players control a charming kookaburra navigating through eucalyptus trees and outback obstacles. The game features the kookaburra's iconic laughing call as sound effects, hand-drawn sprite art with an Australian palette, and progressively challenging gameplay with score tracking and leaderboards.

## Tech Stack

| Technology | Purpose |
|-----------|---------|
| Unity (2D) | Game engine with 2D physics |
| C# | Game logic and systems |
| ScriptableObjects | Game configuration (difficulty curves, bird stats) |
| Unity UI / TextMeshPro | Menus, HUD, score display |
| Unity Animator | Kookaburra flap/idle/death animations |
| Unity Audio | Sound effects and background music |

## Key Features

- **Kookaburra Player Character** — Animated sprite with flap, idle, and death states; signature laughing sound effects
- **Tap-to-Flap Mechanics** — Classic gravity-based flight with tap/click/space input
- **Obstacle Generation** — Procedural eucalyptus tree gaps with configurable difficulty progression
- **Score System** — Point tracking, high score persistence, visual score display
- **Australian Theme** — Outback background parallax, eucalyptus tree obstacles, warm color palette
- **Game States** — Main menu, playing, game over with restart flow
- **Difficulty Progression** — Gap size shrinks and speed increases over time via ScriptableObject curves
- **Audio** — Kookaburra laugh on score, flap sound, collision sound, ambient outback audio

## Phase Overview

### Phase 1 — Foundation (5 tasks: T001–T005)
Set up the Unity project, core systems, and infrastructure that everything else builds on.
- Unity project with folder structure and 2D settings
- GameManager singleton with state machine
- ScriptableObject definitions (BirdStats, DifficultyConfig, AudioConfig)
- Generic object pool utility
- Camera setup and world bounds

### Phase 2 — Core Gameplay (4 tasks: T006–T009)
Implement the playable game loop — flap, obstacles, scoring, and basic UI.
- Kookaburra player controller with tap-to-flap mechanics
- Score manager with high score persistence
- Obstacle spawner with object pooling and score zones
- Basic UI (main menu, HUD, game over)

### Phase 3 — Polish (6 tasks: T010–T015)
Add difficulty progression, audio, animations, art, and UI styling.
- Difficulty manager with curve-based progression
- Audio manager with kookaburra SFX
- Kookaburra sprite animations
- UI polish and themed styling
- Background art with parallax scrolling
- Eucalyptus tree obstacle art

### Phase 4 — Production (5 tasks: T016–T020)
Testing, optimization, tuning, and deployment.
- Play mode tests for core gameplay
- Edit mode tests for data validation
- Performance optimization for 60fps WebGL
- Final gameplay tuning and juice effects
- WebGL build and deployment

## Dependency Graph

```
T001 ──┬── T002 ──┬── T006 ──┬── T012
       │          │          ├── T014 ── T018 ──┐
       │          │          └── T016            │
       │          ├── T007 ──┬── T008 ──┬── T010│
       │          │          │          ├── T015│
       │          │          │          └── T016│
       │          │          ├── T009 ── T013   │
       │          │          └── T011           │
       │          └── T009                      │
       ├── T003 ──┬── T006                      │
       │          ├── T008                      │
       │          ├── T010                      │
       │          └── T017                      │
       ├── T004 ── T008                         │
       └── T005 ──┬── T006                      │
                  └── T008                      │
                                                │
       T020 (depends on all Phase 3) ───────────┤
       T019 (depends on T016, T017, T018, T020) ┘
```

## Architecture

See [System Overview](./architecture/system-overview.md) for detailed architecture documentation.

## Task Board

See [TASK_BOARD.md](./TASK_BOARD.md) for the complete task breakdown with dependency tracking.
