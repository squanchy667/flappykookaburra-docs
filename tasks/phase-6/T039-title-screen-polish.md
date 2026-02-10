# T039: Title Screen Polish

| Field | Value |
|-------|-------|
| **Phase** | 6 — UI Premium Polish |
| **Agent Type** | ui-premium-agent |
| **Depends On** | T036 |
| **Blocks** | T042 |
| **Branch** | `feat/T039-title-screen-polish` |
| **Status** | DONE |

## Objective
Create a polished title screen with animated logo drop, pulsing tap-to-start prompt, floating bird preview, and smooth exit animation using DOTween and easing curves.

## Context
The title screen is the first impression. TitleScreenAnimator.cs orchestrates multiple overlapping animations: a logo that bounces on entry, a TAP TO START text that pulses invitingly, and a bird preview that floats gently. On tap, the screen animates out smoothly, ready for gameplay.

## Subtasks
1. Create TitleScreenAnimator.cs with separate animation methods for each element
2. Implement logo drop animation: falls from above with bounce (OutBounce easing, ~0.6s)
3. Implement pulsing TAP TO START: scales up and down in a loop (InOutSine, yoyo, 0.8s cycle)
4. Implement floating bird: slight vertical bobbing (InOutSine, yoyo, ~1.2s cycle)
5. Implement exit animation: all elements fade/scale out with a completion callback
6. Wire animations to UIManager.cs ShowTitleScreen() and input handling
7. Ensure animations restart cleanly on scene reload

## Files to Create/Modify
- `Sprites/UI/title-logo.png` — Title logo sprite
- `Scripts/UI/TitleScreenAnimator.cs` — Animation orchestrator
- `Scripts/UI/UIManager.cs` — Integrate with title screen flow

## Acceptance Criteria
- [ ] Logo drops and bounces on title screen entry
- [ ] TAP TO START pulses continuously (InOutSine, yoyo)
- [ ] Bird preview floats with gentle bobbing animation
- [ ] Exit animation fades/scales all elements smoothly
- [ ] Animations can be killed and restarted without errors
- [ ] All easing curves are visually polished (no linear feel)
- [ ] Title screen can loop if player doesn't tap within reasonable time
