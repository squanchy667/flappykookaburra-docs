# T012: Kookaburra Animations

| Field | Value |
|-------|-------|
| **Phase** | 3 — Polish |
| **Agent Type** | art-agent |
| **Depends On** | T006 |
| **Blocks** | — |
| **Branch** | `feat/T012-kookaburra-animations` |
| **Status** | PENDING |

## Objective

Create sprite animations for the kookaburra: idle hover, flap, and death states using Unity Animator.

## Context

Animations make the kookaburra feel alive. The flap animation triggers on input, idle plays when gliding, and death plays on collision. Even with placeholder art, the animation state machine should be production-ready.

## Subtasks

1. Create sprite sheets (placeholder or simple pixel art):
   - `Assets/Sprites/Kookaburra/kookaburra-idle.png` (2-3 frames, subtle wing movement)
   - `Assets/Sprites/Kookaburra/kookaburra-flap.png` (3-4 frames, wings up sequence)
2. Create Animator Controller:
   - `Assets/Animations/KookaburraAnimator.controller`
   - States: Idle, Flap, Die
   - Transitions:
     - Idle → Flap (trigger "Flap")
     - Flap → Idle (auto after animation completes)
     - Any → Die (trigger "Die", no exit)
3. Create Animation Clips:
   - `Assets/Animations/Kookaburra-Idle.anim`
   - `Assets/Animations/Kookaburra-Flap.anim`
   - `Assets/Animations/Kookaburra-Die.anim` (rotation to death angle)
4. Update PlayerController to set Animator triggers:
   - `_animator.SetTrigger("Flap")` on flap
   - `_animator.SetTrigger("Die")` on death
5. Assign Animator Controller to Kookaburra prefab
6. Commit: `[Phase 3] T012: Kookaburra sprite animations with state machine`

## Files to Create/Modify

- `Assets/Sprites/Kookaburra/kookaburra-idle.png`
- `Assets/Sprites/Kookaburra/kookaburra-flap.png`
- `Assets/Animations/KookaburraAnimator.controller`
- `Assets/Animations/Kookaburra-Idle.anim`
- `Assets/Animations/Kookaburra-Flap.anim`
- `Assets/Animations/Kookaburra-Die.anim`
- `Assets/Scripts/Player/PlayerController.cs` (add Animator references)
- `Assets/Prefabs/Kookaburra.prefab` (assign Animator)

## Acceptance Criteria

- [ ] Idle animation plays when bird is gliding
- [ ] Flap animation triggers on tap input
- [ ] Death animation plays on collision
- [ ] Animations transition smoothly
- [ ] Animator Controller has correct state machine
