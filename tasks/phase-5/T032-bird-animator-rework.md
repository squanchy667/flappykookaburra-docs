# T032: Bird Animator Rework

| Field | Value |
|-------|-------|
| **Phase** | 5 — Art & Polish |
| **Agent Type** | art-rigging-agent |
| **Depends On** | T031 |
| **Blocks** | T035 |
| **Branch** | `feat/T032-bird-animator-rework` |
| **Status** | DONE |

## Objective
Replace scale-based animation clips with rotation-based clips for child wing and tail transforms. Create state machine with Idle/Flap/Glide/Die states plus a Blink sub-layer for independent eye animation.

## Context
Rotation-based animation provides more natural bird movement than scale tweening. A dedicated Blink layer allows eyes to blink independently of flight states, improving character expressiveness. The state machine separates flight behaviors (Idle → Flap → Glide → Die) for clearer logic flow and easier tweaking of animation timings.

## Subtasks
1. Create Idle.anim clip: subtle body bob, gentle wing flap at rest
2. Create Flap.anim clip: wing rotates upward (Z+ rotation) and downward with ~0.15s cycle
3. Create Glide.anim clip: wing held at mid-angle, body tilt forward slightly
4. Create Die.anim clip: body rotation to 90°, wing droops, no looping
5. Create Blink.anim sub-layer: eye sprite flickers with ~3s interval
6. Set up KookaburraAnimator controller with 4 states and transitions (speed-based for Flap↔Glide)
7. Update PlayerController.cs to drive animator state parameter (Idle, Flap, Glide, Dead)
8. Test smooth transitions and animation blending at runtime

## Files to Create/Modify
- Animations/Idle.anim
- Animations/Flap.anim
- Animations/Glide.anim
- Animations/Die.anim
- Animations/Blink.anim
- Animations/KookaburraAnimator.controller
- Scripts/Player/PlayerController.cs

## Acceptance Criteria
- [ ] All 4 state clips created with wing/tail/body rotation curves
- [ ] Blink.anim plays independently on eye child SpriteRenderer
- [ ] KookaburraAnimator controller has correct state graph with transitions
- [ ] Transitions use appropriate conditions (speed thresholds, dead boolean)
- [ ] PlayerController drives animator with correct state parameter values
- [ ] Animation clips loop correctly (Idle, Flap, Glide loop; Die does not)
- [ ] No animation jitter or Z-fighting between layers
