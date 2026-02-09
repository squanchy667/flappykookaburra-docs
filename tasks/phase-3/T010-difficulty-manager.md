# T010: Difficulty Manager

| Field | Value |
|-------|-------|
| **Phase** | 3 — Polish |
| **Agent Type** | gameplay-agent |
| **Depends On** | T002, T003, T007, T008 |
| **Blocks** | — |
| **Branch** | `feat/T010-difficulty-manager` |
| **Status** | PENDING |

## Objective

Implement the DifficultyManager that evaluates AnimationCurve data from DifficultyConfig to progressively increase challenge based on current score.

## Context

Without difficulty progression, the game feels flat. The DifficultyManager maps the current score to gap size, scroll speed, and spawn interval using AnimationCurves, creating a smooth ramp that keeps players engaged.

## Subtasks

1. Create `Assets/Scripts/Systems/DifficultyManager.cs`:
   - Singleton pattern
   - `[SerializeField] DifficultyConfig config`
   - `public float CurrentGapSize { get; private set; }`
   - `public float CurrentScrollSpeed { get; private set; }`
   - `public float CurrentSpawnInterval { get; private set; }`
   - Listen to `ScoreManager.OnScoreChanged`:
     - Evaluate `config.gapSizeCurve.Evaluate(score)` → scale between initial and minimum gap
     - Evaluate `config.scrollSpeedCurve.Evaluate(score)` → scale between initial and max speed
     - Evaluate `config.spawnIntervalCurve.Evaluate(score)` → scale between initial and min interval
   - `ResetDifficulty()`: called on game restart, reset to initial values
   - Listen to `GameManager.OnGameStateChanged`: reset on Playing
2. Update `ObstacleSpawner` to read from `DifficultyManager.Instance` instead of raw config values
3. Add DifficultyManager GameObject to MainScene, wire DefaultDifficultyConfig
4. Tune default curves for good gameplay feel:
   - Gap: starts 4.0, reaches 2.5 by score 40
   - Speed: starts 3.0, reaches 5.5 by score 40
   - Interval: starts 1.5s, reaches 0.9s by score 40
5. Commit: `[Phase 3] T010: Difficulty manager with curve-based progression`

## Files to Create/Modify

- `Assets/Scripts/Systems/DifficultyManager.cs`
- `Assets/Scripts/Obstacles/ObstacleSpawner.cs` (update to use DifficultyManager)
- `Assets/Scenes/MainScene.unity`

## Acceptance Criteria

- [ ] Gap size shrinks as score increases
- [ ] Scroll speed increases as score increases
- [ ] Spawn interval decreases as score increases
- [ ] Difficulty resets on game restart
- [ ] All curves editable in Inspector via DifficultyConfig SO
