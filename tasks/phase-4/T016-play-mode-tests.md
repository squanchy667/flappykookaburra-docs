# T016: Play Mode Tests

| Field | Value |
|-------|-------|
| **Phase** | 4 — Production |
| **Agent Type** | test-agent |
| **Depends On** | T006, T007, T008 |
| **Blocks** | T019 |
| **Branch** | `feat/T016-play-mode-tests` |
| **Status** | PENDING |

## Objective

Write Play Mode tests covering core gameplay mechanics: flap physics, collision detection, scoring, and game state transitions.

## Context

Play Mode tests run in a simulated Unity environment and can test actual MonoBehaviour interactions. These validate that the core game loop works correctly before building.

## Subtasks

1. Create test assembly definition:
   - `Assets/Tests/PlayMode/PlayModeTests.asmdef` (reference main assembly + UnityEngine.TestRunner)
2. Create `Assets/Tests/PlayMode/PlayerControllerTests.cs`:
   - Test: flap applies upward velocity
   - Test: gravity pulls bird down over time
   - Test: collision with obstacle triggers GameOver
   - Test: collision with ground triggers GameOver
   - Test: input disabled during Menu and GameOver states
3. Create `Assets/Tests/PlayMode/ScoreManagerTests.cs`:
   - Test: score starts at 0
   - Test: IncrementScore increases by 1
   - Test: score resets on game restart
   - Test: high score persists (mock PlayerPrefs)
4. Create `Assets/Tests/PlayMode/ObstacleSpawnerTests.cs`:
   - Test: obstacles spawn during Playing state
   - Test: obstacles don't spawn during Menu/GameOver
   - Test: obstacles move left each frame
   - Test: obstacles return to pool when off-screen
5. Create `Assets/Tests/PlayMode/GameStateTests.cs`:
   - Test: initial state is Menu
   - Test: StartGame transitions to Playing
   - Test: GameOver transitions to GameOver
   - Test: RestartGame resets state
6. Commit: `[Phase 4] T016: Play mode tests for core gameplay`

## Files to Create/Modify

- `Assets/Tests/PlayMode/PlayModeTests.asmdef`
- `Assets/Tests/PlayMode/PlayerControllerTests.cs`
- `Assets/Tests/PlayMode/ScoreManagerTests.cs`
- `Assets/Tests/PlayMode/ObstacleSpawnerTests.cs`
- `Assets/Tests/PlayMode/GameStateTests.cs`

## Acceptance Criteria

- [ ] All play mode tests pass in Unity Test Runner
- [ ] Player flap and gravity mechanics validated
- [ ] Score increment and persistence validated
- [ ] Obstacle spawn and pool lifecycle validated
- [ ] Game state transitions validated
- [ ] No test relies on specific frame timing (use WaitForSeconds or yield)
