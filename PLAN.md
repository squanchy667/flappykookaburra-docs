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
- **Obstacle Generation** — Procedural pipe/tree gaps with configurable difficulty progression
- **Score System** — Point tracking, high score persistence, visual score display
- **Australian Theme** — Outback background parallax, eucalyptus tree obstacles, warm color palette
- **Game States** — Main menu, playing, game over with restart flow
- **Difficulty Progression** — Gap size shrinks and speed increases over time via ScriptableObject curves
- **Audio** — Kookaburra laugh on score, flap sound, collision sound, ambient outback audio

## Phase Overview

<!-- Phases to be filled by /plan-project -->

## Architecture

See [System Overview](./architecture/system-overview.md) for detailed architecture documentation.

## Task Board

See [TASK_BOARD.md](./TASK_BOARD.md) for the complete task breakdown with dependency tracking.
