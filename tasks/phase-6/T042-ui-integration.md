# T042: UI Integration

| Field | Value |
|-------|-------|
| **Phase** | 6 — UI Premium Polish |
| **Agent Type** | ui-premium-agent |
| **Depends On** | T038, T039, T040, T041 |
| **Blocks** | none |
| **Branch** | `feat/T042-ui-integration` |
| **Status** | DONE |

## Objective
Integrate all Phase 6 UI components into a cohesive end-to-end flow: Title Screen → Gameplay → Death Sequence → Game Over → Restart. Wire all animations through UIManager.cs, remove deprecated coroutine-based animations, and ensure clean DOTween lifecycle management.

## Context
Phase 6 has created 5 independent UI systems (T036–T041). This final integration task brings them together into a single coherent experience. GameSetup.cs loads all SOs and initializes UI, UIManager.cs orchestrates scene transitions and animation callbacks, and DOTween.KillAll() ensures cleanup on scene unload to prevent memory leaks.

## Subtasks
1. Review UIManager.cs state machine: Title → Play → Die → GameOver → Restart/Menu
2. Wire TitleScreenAnimator into ShowTitleScreen() with proper exit callback
3. Wire GameOverSequence into ShowGameOverScreen() with score and medal data
4. Wire DeathSequence into PlayerController death event
5. Ensure all DOTween animations use OnComplete callbacks for state transitions
6. Remove deprecated coroutine-based animations from codebase
7. Add DOTween.KillAll() call on scene unload (in OnDestroy or scene transition)
8. Update GameSetup.cs to initialize UIColorPalette and MedalConfig SOs
9. Update CLAUDE.md with UI animation patterns and DOTween conventions
10. Run full game flow: Title → Play → Die → GameOver → Restart to verify seamless transitions

## Files to Create/Modify
- `Editor/GameSetup.cs` — Initialize all Phase 6 SOs and components
- `Scripts/UI/UIManager.cs` — Central orchestrator for all UI flow
- `Scripts/Player/PlayerController.cs` — Integrate death sequence callback
- `.claude/CLAUDE.md` — Document UI patterns and animation conventions

## Acceptance Criteria
- [ ] Full game flow (Title → Play → Die → GameOver → Restart) executes without errors
- [ ] All animations play in correct sequence and timing
- [ ] Title screen exits cleanly on tap and transitions to gameplay
- [ ] Death sequence plays immediately on collision and completes before game over
- [ ] Game over screen shows score, medal, and restart button
- [ ] Restart button returns to title screen or restarts level
- [ ] No lingering DOTween animations between scenes
- [ ] DOTween.KillAll() is called appropriately on scene unload
- [ ] All deprecated coroutine animations are removed
- [ ] No memory leaks or resource leaks after multiple restart cycles
- [ ] CLAUDE.md updated with UI animation patterns
