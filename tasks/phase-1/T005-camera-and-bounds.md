# T005: Camera Setup and World Bounds

| Field | Value |
|-------|-------|
| **Phase** | 1 — Foundation |
| **Agent Type** | systems-agent |
| **Depends On** | T001 |
| **Blocks** | T006, T008 |
| **Branch** | `feat/T005-camera-and-bounds` |
| **Status** | PENDING |

## Objective

Configure the main camera for 2D portrait gameplay and define world boundary constants for obstacle spawning, despawning, and ground collision.

## Context

The camera orthographic size and world bounds determine where obstacles spawn (off-screen right), where they despawn (off-screen left), the ground/ceiling kill zones, and the playable area. These constants are referenced by PlayerController, ObstacleSpawner, and ground collider.

## Subtasks

1. Configure Main Camera in MainScene:
   - Orthographic projection
   - Size: 10 (gives ~20 units vertical space)
   - Background color: sky blue (#87CEEB placeholder, will be replaced by background art)
2. Create `Assets/Scripts/Utils/WorldBounds.cs`:
   ```csharp
   public static class WorldBounds
   {
       public static float ScreenRight => Camera.main.orthographicSize * Camera.main.aspect;
       public static float ScreenLeft => -ScreenRight;
       public static float ScreenTop => Camera.main.orthographicSize;
       public static float ScreenBottom => -ScreenTop;
       public static float SpawnX => ScreenRight + 2f;  // off-screen right
       public static float DespawnX => ScreenLeft - 2f;  // off-screen left
   }
   ```
3. Create ground collider GameObject in MainScene:
   - BoxCollider2D spanning full width at bottom of screen
   - Tag: "Ground"
   - Layer: "Obstacle"
4. Create ceiling kill zone (optional — kookaburra can fly off top but clamped)
5. Commit: `[Phase 1] T005: Camera setup and world bounds`

## Files to Create/Modify

- `Assets/Scripts/Utils/WorldBounds.cs`
- `Assets/Scenes/MainScene.unity` (camera config, ground collider)

## Acceptance Criteria

- [ ] Camera is orthographic with correct size for portrait gameplay
- [ ] WorldBounds returns correct screen edges
- [ ] Ground collider exists at bottom of screen
- [ ] Ground tagged "Ground" and on "Obstacle" layer
