# System Overview

## Architecture

```
GameManager (Singleton)
    │
    ├── PlayerController      ← Kookaburra input, physics, animations
    ├── ObstacleSpawner       ← Procedural pipe/tree generation
    ├── ScoreManager          ← Point tracking, high score persistence
    ├── DifficultyManager     ← Progressive difficulty via SO curves
    ├── AudioManager          ← SFX and background audio
    └── UIManager             ← Menu flow, HUD, game over screen
```

## Components

| Component | Responsibility |
|-----------|---------------|
| GameManager | Game state machine (Menu → Playing → GameOver), system coordination |
| PlayerController | Kookaburra flap input, Rigidbody2D gravity, animation state |
| ObstacleSpawner | Spawn pipes/trees at intervals, recycle off-screen obstacles |
| ScoreManager | Increment score on pass-through, persist high score with PlayerPrefs |
| DifficultyManager | Adjust gap size, speed, spawn rate based on score via AnimationCurves |
| AudioManager | Play kookaburra laugh, flap sounds, collision SFX, ambient audio |
| UIManager | Main menu, score HUD, game over overlay, restart button |

## Technology Choices

| Choice | Rationale |
|--------|-----------|
| Unity 2D | Industry-standard for 2D games, excellent physics and animation support |
| Rigidbody2D | Simple gravity-based flight mechanics |
| ScriptableObjects | Data-driven difficulty tuning without code changes |
| Object pooling | Efficient obstacle recycling for smooth performance |
| PlayerPrefs | Lightweight high score persistence (no backend needed) |

## Deployment

| Platform | Target |
|----------|--------|
| WebGL | Primary — browser-based play |
| Windows/macOS | Secondary — development and testing |
| Mobile (stretch) | Touch input already supported via tap mechanics |
