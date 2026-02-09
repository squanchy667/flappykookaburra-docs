# Data Flow

## Game Loop Flow

```
Input (Tap/Space/Click)
    → PlayerController.Flap()
        → Rigidbody2D.AddForce(Vector2.up * flapForce)
        → Animator.SetTrigger("Flap")
        → AudioManager.PlayFlap()

Each Frame:
    → ObstacleSpawner checks spawn timer
        → Spawn obstacle pair from pool
        → Set gap position and size from DifficultyManager
    → Obstacles move left at current speed
    → Off-screen obstacles return to pool

On Trigger (ScoreZone):
    → ScoreManager.IncrementScore()
    → UIManager.UpdateScoreDisplay()
    → AudioManager.PlayKookaburraLaugh()
    → DifficultyManager.UpdateDifficulty(currentScore)

On Collision (Obstacle/Ground):
    → GameManager.GameOver()
    → PlayerController.Die()
    → ScoreManager.CheckHighScore()
    → UIManager.ShowGameOver()
```

## State Management

```
GameState enum:
    Menu → Playing → GameOver → Menu (restart)
```

| State | Active Systems |
|-------|---------------|
| Menu | UIManager (main menu), AudioManager (ambient) |
| Playing | All systems active |
| GameOver | UIManager (game over), ScoreManager (persist), AudioManager (death SFX) |

## Error Handling

- Object pool pre-warms on scene load to avoid runtime allocation
- Score persistence uses try/catch around PlayerPrefs
- Null checks on ScriptableObject references in editor validation
