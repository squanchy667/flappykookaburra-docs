# Test Plan

## Strategy

Focus on play mode tests for core gameplay mechanics and edit mode tests for data validation. Manual QA for visual/audio polish and feel.

## Coverage Goals

| Area | Target | Priority |
|------|--------|----------|
| Player mechanics (flap, gravity, collision) | 90% | High |
| Score system (increment, high score, persist) | 90% | High |
| Obstacle spawning (pooling, positioning) | 80% | Medium |
| Difficulty progression (curve evaluation) | 80% | Medium |
| Game state transitions | 70% | Medium |
| UI flow (menu, HUD, game over) | Manual QA | Low |

## Test Types

| Type | Tool | Location |
|------|------|----------|
| Play Mode | Unity Test Framework | `Assets/Tests/PlayMode/` |
| Edit Mode | Unity Test Framework | `Assets/Tests/EditMode/` |
| Manual QA | Play testing | N/A |

## Running Tests

Open Unity → Window → General → Test Runner → Run All
