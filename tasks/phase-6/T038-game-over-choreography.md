# T038: Game Over Choreography

| Field | Value |
|-------|-------|
| **Phase** | 6 — UI Premium Polish |
| **Agent Type** | ui-premium-agent |
| **Depends On** | T037 |
| **Blocks** | T042 |
| **Branch** | `feat/T038-game-over-choreography` |
| **Status** | DONE |

## Objective
Create a polished game over sequence using DOTween Sequence that orchestrates panel entry, score count-up animation, medal pop, and restart button reveal in a choreographed timeline.

## Context
The game over screen is the final impression players have. A well-choreographed sequence makes the moment feel premium and gives players time to absorb their score and achievement. DOTween Sequence allows precise timing of multiple animated elements, each triggering at a specific timestamp in a 2-second window.

## Subtasks
1. Create GameOverSequence.cs with DOTween Sequence as the primary animator
2. Implement panel slide-in at 0.0s (OutBack easing, ~0.3s duration)
3. Add game over text scale animation at 0.3s
4. Implement score count-up from 0 to final score at 0.6s (OutQuad, ~0.4s)
5. Trigger medal pop animation at 1.0s (delegates to MedalDisplay)
6. Fade in high score text at 1.4s
7. Slide in restart button at 1.8s
8. Wire GameOverSequence into UIManager.cs ShowGameOverScreen()
9. Ensure Sequence is killed on scene transition or skip

## Files to Create/Modify
- `Scripts/UI/GameOverSequence.cs` — DOTween Sequence orchestrator
- `Scripts/UI/UIManager.cs` — Call GameOverSequence.Play()

## Acceptance Criteria
- [ ] GameOverSequence uses DOTween.Sequence() with precise timing
- [ ] Panel enters at 0.0s with OutBack easing
- [ ] Game over text scales at 0.3s
- [ ] Score counts from 0 to final in 0.4s starting at 0.6s
- [ ] Medal pops at 1.0s with elastic easing
- [ ] High score fades in at 1.4s
- [ ] Restart button slides in at 1.8s
- [ ] Entire sequence is killable and restartable
- [ ] Sequence plays smoothly without frame drops
