# T007: Score Manager

| Field | Value |
|-------|-------|
| **Phase** | 2 — Core Gameplay |
| **Agent Type** | systems-agent |
| **Depends On** | T002 |
| **Blocks** | T008, T010, T011 |
| **Branch** | `feat/T007-score-manager` |
| **Status** | PENDING |

## Objective

Implement the ScoreManager that tracks current score, persists high score, and fires events on score changes.

## Context

Score is central to gameplay — it drives the difficulty curve, the UI display, and player motivation. The high score persists across sessions via PlayerPrefs.

## Subtasks

1. Create `Assets/Scripts/Systems/ScoreManager.cs`:
   - Singleton pattern (or child of GameManager — keep as separate singleton for clarity)
   - `public static ScoreManager Instance { get; private set; }`
   - `public int CurrentScore { get; private set; }`
   - `public int HighScore { get; private set; }`
   - `public static event Action<int> OnScoreChanged;`
   - `public static event Action<int> OnHighScoreChanged;`
   - `public void IncrementScore()`:
     - `CurrentScore++`
     - Check/update high score
     - Fire events
   - `public void ResetScore()`:
     - `CurrentScore = 0`
     - Fire event
   - High score persistence:
     - Load from `PlayerPrefs.GetInt("HighScore", 0)` in Awake
     - Save via `PlayerPrefs.SetInt("HighScore", value)` on new high score
   - Listen to `GameManager.OnGameStateChanged`:
     - Reset score when transitioning to Playing
2. Add ScoreManager GameObject to MainScene
3. Commit: `[Phase 2] T007: Score manager with high score persistence`

## Files to Create/Modify

- `Assets/Scripts/Systems/ScoreManager.cs`
- `Assets/Scenes/MainScene.unity`

## Acceptance Criteria

- [ ] Score increments and fires OnScoreChanged
- [ ] High score persists across play sessions (PlayerPrefs)
- [ ] Score resets to 0 on game restart
- [ ] OnHighScoreChanged fires when high score is beaten
