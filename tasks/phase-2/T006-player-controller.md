# T006: Player Controller (Kookaburra)

| Field | Value |
|-------|-------|
| **Phase** | 2 — Core Gameplay |
| **Agent Type** | gameplay-agent |
| **Depends On** | T002, T003, T005 |
| **Blocks** | T012, T014, T016 |
| **Branch** | `feat/T006-player-controller` |
| **Status** | PENDING |

## Objective

Implement the kookaburra player controller with tap-to-flap mechanics, gravity, rotation, and collision detection.

## Context

This is the core mechanic — the player taps to apply upward force against gravity. The bird rotates based on velocity (up when flapping, down when falling). On collision with obstacles or ground, the game ends.

## Subtasks

1. Create kookaburra placeholder sprite:
   - `Assets/Sprites/kookaburra-placeholder.png` (simple colored rectangle or basic bird shape)
2. Create `Assets/Scripts/Player/PlayerController.cs`:
   - `[RequireComponent(typeof(Rigidbody2D))]`
   - `[SerializeField] BirdStats birdStats` — reference to SO
   - `Rigidbody2D _rb` — cached in Awake
   - `bool _isAlive = true`
   - **Input handling** in Update():
     - `Input.GetMouseButtonDown(0)` or `Input.GetKeyDown(KeyCode.Space)` or touch
     - Call `Flap()` when in Playing state
   - **Flap()**: set `_rb.velocity = Vector2.up * birdStats.flapForce` (velocity set, not additive)
   - **Rotation** in Update(): lerp Z rotation based on `_rb.velocity.y` (nose up when rising, nose down when falling)
   - **Clamp**: cap upward velocity to `birdStats.maxUpwardVelocity`
   - **OnCollisionEnter2D**: if alive, call `Die()`
   - **Die()**: set `_isAlive = false`, disable input, play death rotation, call `GameManager.Instance.GameOver()`
   - Listen to `GameManager.OnGameStateChanged` to enable/disable
3. Create Kookaburra prefab:
   - `Assets/Prefabs/Kookaburra.prefab`
   - SpriteRenderer (placeholder sprite)
   - Rigidbody2D (gravity scale from BirdStats)
   - CircleCollider2D (sized to sprite)
   - PlayerController script
   - Reference DefaultBirdStats SO
4. Place Kookaburra instance in MainScene at left-center position
5. Commit: `[Phase 2] T006: Player controller with tap-to-flap mechanics`

## Files to Create/Modify

- `Assets/Scripts/Player/PlayerController.cs`
- `Assets/Sprites/kookaburra-placeholder.png`
- `Assets/Prefabs/Kookaburra.prefab`
- `Assets/Scenes/MainScene.unity`

## Acceptance Criteria

- [ ] Tapping/clicking/space applies upward force
- [ ] Bird falls under gravity when not flapping
- [ ] Bird rotates based on vertical velocity
- [ ] Collision with ground triggers GameOver
- [ ] Bird is disabled during Menu and GameOver states
- [ ] Gravity and flap force read from BirdStats SO
