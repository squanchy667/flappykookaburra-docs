# T008: Obstacle Spawner and Obstacles

| Field | Value |
|-------|-------|
| **Phase** | 2 — Core Gameplay |
| **Agent Type** | gameplay-agent |
| **Depends On** | T002, T003, T004, T005, T007 |
| **Blocks** | T010, T014 |
| **Branch** | `feat/T008-obstacle-spawner` |
| **Status** | PENDING |

## Objective

Implement the obstacle system: spawning pairs of top/bottom pipes with a gap, moving them left, recycling via object pool, and scoring when the player passes through.

## Context

Obstacles are the core challenge. They spawn off-screen right, scroll left at the current difficulty speed, and despawn off-screen left. A trigger zone between the pipes increments the score when the player passes through.

## Subtasks

1. Create `Assets/Scripts/Obstacles/Obstacle.cs`:
   - `SpriteRenderer` for the pipe/tree visual
   - `BoxCollider2D` for collision
   - `float scrollSpeed` — set by spawner each spawn
   - `Update()`: move left at `scrollSpeed * Time.deltaTime`
   - `OnBecameInvisible()` or X-position check: return to pool when past DespawnX
2. Create `Assets/Scripts/Obstacles/ObstaclePair.cs`:
   - Contains top Obstacle, bottom Obstacle, and ScoreZone trigger
   - `void Setup(float gapCenterY, float gapSize, float speed)`:
     - Position top pipe above gap
     - Position bottom pipe below gap
     - Size ScoreZone trigger to match gap
3. Create `Assets/Scripts/Obstacles/ScoreZone.cs`:
   - BoxCollider2D (trigger)
   - `OnTriggerEnter2D`: if player, call `ScoreManager.Instance.IncrementScore()`
   - Ensure only triggers once per pass (disable after trigger, re-enable on pool return)
4. Create `Assets/Scripts/Obstacles/ObstacleSpawner.cs`:
   - `[SerializeField] DifficultyConfig difficultyConfig`
   - `[SerializeField] ObstaclePair obstaclePairPrefab`
   - `ObjectPool<ObstaclePair> _pool`
   - `float _spawnTimer`
   - Pre-warm pool with 5 obstacle pairs
   - `Update()`: when in Playing state, count down spawn timer
   - On spawn: get from pool, randomize gap Y position within safe bounds, set gap size and speed from difficulty config
   - Listen to `GameManager.OnGameStateChanged`: clear all obstacles on restart
5. Create placeholder pipe sprites:
   - `Assets/Sprites/pipe-top-placeholder.png`
   - `Assets/Sprites/pipe-bottom-placeholder.png`
6. Create ObstaclePair prefab:
   - `Assets/Prefabs/ObstaclePair.prefab`
   - Top pipe (Obstacle + SpriteRenderer + BoxCollider2D)
   - Bottom pipe (Obstacle + SpriteRenderer + BoxCollider2D)
   - ScoreZone child (BoxCollider2D trigger)
7. Add ObstacleSpawner GameObject to MainScene
8. Commit: `[Phase 2] T008: Obstacle spawner with object pooling and score zones`

## Files to Create/Modify

- `Assets/Scripts/Obstacles/Obstacle.cs`
- `Assets/Scripts/Obstacles/ObstaclePair.cs`
- `Assets/Scripts/Obstacles/ScoreZone.cs`
- `Assets/Scripts/Obstacles/ObstacleSpawner.cs`
- `Assets/Sprites/pipe-top-placeholder.png`
- `Assets/Sprites/pipe-bottom-placeholder.png`
- `Assets/Prefabs/ObstaclePair.prefab`
- `Assets/Scenes/MainScene.unity`

## Acceptance Criteria

- [ ] Obstacles spawn off-screen right and scroll left
- [ ] Gap position is randomized within playable bounds
- [ ] Score increments when player passes through gap
- [ ] Score zone only triggers once per obstacle pair
- [ ] Obstacles return to pool when off-screen left
- [ ] Pool pre-warms 5 pairs on scene load
- [ ] All obstacles cleared on game restart
- [ ] Speed and gap size read from DifficultyConfig SO
