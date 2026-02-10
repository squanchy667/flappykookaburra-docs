# T040: Death Sequence

| Field | Value |
|-------|-------|
| **Phase** | 6 — UI Premium Polish |
| **Agent Type** | ui-premium-agent |
| **Depends On** | T036 |
| **Blocks** | T042 |
| **Branch** | `feat/T040-death-sequence` |
| **Status** | DONE |

## Objective
Implement a death sequence that combines screen flash, camera shake, slow-motion time dilation, and particle effects to create impact when the player collides with obstacles.

## Context
Death is a critical gameplay moment. A well-executed death sequence provides visual and auditory feedback that feels responsive and impactful. The sequence uses ScreenFlash.cs for a white overlay, ScreenShake.cs for camera trauma, and Time.timeScale manipulation for slow-motion. All effects are non-blocking and restore normal state before transitioning to game over.

## Subtasks
1. Create DeathSequence.cs: main orchestrator called on PlayerController death event
2. Implement ScreenFlash.cs: white overlay that fades in (0.6 alpha, 0.15s), then fades out
3. Implement ScreenShake.cs utility: camera shake via DOTween or Cinemachine trauma
4. Trigger screen flash at collision (0.0s)
5. Trigger camera shake at 0.0s (0.3s duration)
6. Apply slow-motion: reduce timeScale to 0.3 for 0.5s, then restore to 1.0
7. Spawn feather particle burst at death point
8. Delay game over screen by 0.8s to allow animations to complete
9. Ensure timeScale is always restored, even on scene skip

## Files to Create/Modify
- `Scripts/UI/DeathSequence.cs` — Death animation orchestrator
- `Scripts/UI/ScreenFlash.cs` — White screen overlay effect
- `Scripts/Utils/ScreenShake.cs` — Camera shake implementation
- `Scripts/Player/PlayerController.cs` — Call DeathSequence on death

## Acceptance Criteria
- [ ] Screen flashes white (0.6 alpha) for 0.15s on death
- [ ] Camera shakes for 0.3s with noticeable but not distracting amplitude
- [ ] Game enters slow-motion (timeScale 0.3) for 0.5s
- [ ] timeScale is restored to 1.0 before game over screen appears
- [ ] Feather particles burst from death point
- [ ] 0.8s delay before game over allows all effects to complete
- [ ] timeScale is restored even if scene is skipped or reloaded
- [ ] No visual glitches from overlapping effects
