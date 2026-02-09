# Setup Guide

## Prerequisites

- Unity 2022.3 LTS or later (via Unity Hub)
- Visual Studio or VS Code with C# extension
- Git

## Installation

1. Clone the repository:
```bash
git clone <repo-url> flappykookaburra
```

2. Open Unity Hub → Add → Browse to `flappykookaburra/`
3. Open the project (Unity will import assets)

## Running Locally

1. Open `Assets/Scenes/MainScene.unity`
2. Press Play in the Unity Editor

## Project Structure

```
flappykookaburra/
├── Assets/
│   ├── Scripts/
│   │   ├── Systems/       # GameManager, ScoreManager, DifficultyManager
│   │   ├── Player/        # PlayerController, animations
│   │   ├── Obstacles/     # ObstacleSpawner, Obstacle, ScoreZone
│   │   ├── UI/            # UIManager, menu scripts
│   │   └── Utils/         # ObjectPool, helpers
│   ├── Data/              # ScriptableObjects
│   │   ├── Difficulty/    # DifficultyConfig SO
│   │   └── Bird/          # BirdStats SO
│   ├── Prefabs/           # Kookaburra, Obstacle, ScoreZone
│   ├── Scenes/            # MainScene
│   ├── Sprites/           # All 2D art assets
│   ├── Audio/             # Sound effects and music
│   └── UI/                # UI sprites and fonts
├── Packages/
└── ProjectSettings/
```

## Useful Commands

| Command | Description |
|---------|-------------|
| `Ctrl+P` / `Cmd+P` | Play/stop in editor |
| `Ctrl+Shift+B` | Open build settings |
| `Ctrl+S` | Save scene |
