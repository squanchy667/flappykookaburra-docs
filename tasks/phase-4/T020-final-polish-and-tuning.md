# T020: Final Polish and Gameplay Tuning

| Field | Value |
|-------|-------|
| **Phase** | 4 — Production |
| **Agent Type** | gameplay-agent |
| **Depends On** | T010, T011, T012, T013, T014, T015 |
| **Blocks** | T019 |
| **Branch** | `feat/T020-final-polish-and-tuning` |
| **Status** | PENDING |

## Objective

Final gameplay tuning pass: adjust flap force, gravity, difficulty curves, and add small juice effects (screen shake, particles) for game feel.

## Context

The difference between a good game and a great game is in the feel. This task is a dedicated tuning pass after all systems are in place, adjusting numbers and adding small effects that make the game satisfying.

## Subtasks

1. Gameplay tuning:
   - Playtest and adjust BirdStats SO values (flapForce, gravityScale)
   - Adjust DifficultyConfig curves for smooth progression
   - Tune obstacle gap positioning bounds (not too close to screen edges)
   - Ensure first few obstacles are easy (grace period)
2. Add screen shake on collision:
   - Create `Assets/Scripts/Utils/ScreenShake.cs`
   - Brief camera shake on death (0.2s duration, small magnitude)
3. Add particle effects:
   - `Assets/Prefabs/ScoreParticle.prefab` — small burst on scoring
   - `Assets/Prefabs/DeathParticle.prefab` — feather burst on collision
4. Add ground scrolling texture (tile the ground sprite seamlessly)
5. Final audio balance:
   - Adjust SFX volumes in AudioConfig
   - Ensure kookaburra laugh isn't too loud or too quiet
6. Commit: `[Phase 4] T020: Final polish with screen shake, particles, and tuning`

## Files to Create/Modify

- `Assets/Scripts/Utils/ScreenShake.cs`
- `Assets/Prefabs/ScoreParticle.prefab`
- `Assets/Prefabs/DeathParticle.prefab`
- `Assets/Data/Bird/DefaultBirdStats.asset` (tuned values)
- `Assets/Data/Difficulty/DefaultDifficultyConfig.asset` (tuned curves)
- `Assets/Data/Audio/DefaultAudioConfig.asset` (balanced volumes)

## Acceptance Criteria

- [ ] Game feels responsive and satisfying to play
- [ ] Difficulty ramp is challenging but fair
- [ ] Screen shake fires on death (brief, not nauseating)
- [ ] Particle effects fire on score and death
- [ ] Audio levels are balanced
- [ ] First 3-5 obstacles feel approachable for new players
