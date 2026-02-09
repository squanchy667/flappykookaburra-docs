# T017: Edit Mode Tests

| Field | Value |
|-------|-------|
| **Phase** | 4 — Production |
| **Agent Type** | test-agent |
| **Depends On** | T003 |
| **Blocks** | T019 |
| **Branch** | `feat/T017-edit-mode-tests` |
| **Status** | PENDING |

## Objective

Write Edit Mode tests validating ScriptableObject configurations, data integrity, and utility classes.

## Context

Edit Mode tests run without entering Play Mode, making them fast. They validate that SO data is within valid ranges and utility classes work correctly.

## Subtasks

1. Create test assembly definition:
   - `Assets/Tests/EditMode/EditModeTests.asmdef`
2. Create `Assets/Tests/EditMode/BirdStatsTests.cs`:
   - Test: flapForce is positive
   - Test: gravityScale is positive
   - Test: maxUpwardVelocity > 0
3. Create `Assets/Tests/EditMode/DifficultyConfigTests.cs`:
   - Test: initialGapSize > minimumGapSize
   - Test: initialScrollSpeed < maximumScrollSpeed
   - Test: spawnInterval > minimumSpawnInterval
   - Test: AnimationCurves are not null and have at least 2 keys
4. Create `Assets/Tests/EditMode/ObjectPoolTests.cs`:
   - Test: PreWarm creates expected number of objects (using simple test MonoBehaviour)
   - Test: Get returns objects, Return makes them available again
5. Commit: `[Phase 4] T017: Edit mode tests for SOs and utilities`

## Files to Create/Modify

- `Assets/Tests/EditMode/EditModeTests.asmdef`
- `Assets/Tests/EditMode/BirdStatsTests.cs`
- `Assets/Tests/EditMode/DifficultyConfigTests.cs`
- `Assets/Tests/EditMode/ObjectPoolTests.cs`

## Acceptance Criteria

- [ ] All edit mode tests pass
- [ ] SO validation tests catch invalid configurations
- [ ] ObjectPool tests verify pool behavior
- [ ] Tests run in under 5 seconds total
