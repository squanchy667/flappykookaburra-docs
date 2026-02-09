# Game Systems Overview

## Architecture

```
GameManager
    │
    ├── PlayerController
    ├── ObstacleSpawner
    ├── ScoreManager
    └── DifficultyManager
```

## System Design Pattern

Each game system follows:
- Singleton MonoBehaviour (one per scene)
- Initialize via GameManager
- ScriptableObject configuration
- Event-driven communication between systems

## Systems

### GameManager
Central state machine controlling game flow. Manages transitions between Menu, Playing, and GameOver states. All other systems register with GameManager on Awake.

### PlayerController
Handles kookaburra input (tap/space/click), applies upward force via Rigidbody2D, drives Animator states (Idle, Flap, Die). Listens for GameState changes to enable/disable input.

### ObstacleSpawner
Spawns obstacle pairs (top/bottom pipes or eucalyptus trees) at timed intervals. Uses object pooling for performance. Gap position randomized within bounds, gap size and speed driven by DifficultyManager.

### ScoreManager
Increments score when kookaburra passes through a ScoreZone trigger. Persists high score via PlayerPrefs. Publishes score change events for UI and difficulty updates.

### DifficultyManager
Reads AnimationCurve data from DifficultyConfig ScriptableObject. Maps current score to gap size, obstacle speed, and spawn interval. Provides smooth difficulty ramp.

## ScriptableObjects

All game data lives in ScriptableObjects:
```
Assets/Data/
├── Difficulty/    # DifficultyConfig (curves for gap, speed, interval)
├── Bird/          # BirdStats (flap force, gravity scale, rotation speed)
└── Audio/         # AudioConfig (volume levels, clip references)
```

## Event System

Systems communicate via events:
```csharp
// Publishing
GameManager.OnGameStateChanged?.Invoke(GameState.Playing);

// Subscribing
GameManager.OnGameStateChanged += HandleGameStateChanged;
```
