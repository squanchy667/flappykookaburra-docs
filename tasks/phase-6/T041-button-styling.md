# T041: Button Styling

| Field | Value |
|-------|-------|
| **Phase** | 6 — UI Premium Polish |
| **Agent Type** | ui-premium-agent |
| **Depends On** | T036 |
| **Blocks** | T042 |
| **Branch** | `feat/T041-button-styling` |
| **Status** | DONE |

## Objective
Create interactive button components with tactile press/release animations and consistent visual styling using ButtonAnimator.cs, 9-slice button backgrounds, and DOTween for feedback.

## Context
Buttons are the primary way players interact with menus. ButtonAnimator.cs adds tactile feedback: pressing scales the button to 0.9x with OutQuad easing, releasing bounces back with OutBack easing. By implementing IPointerDown and IPointerUp handlers, buttons feel responsive to touch. 9-slice button-bg.png allows buttons of any size to maintain proper corners and edges.

## Subtasks
1. Create 9-slice button-bg.png sprite in Sprites/UI/
2. Create ButtonAnimator.cs: implements IPointerDown, IPointerUp
3. On pointer down: scale to 0.9x (0.1s, OutQuad)
4. On pointer up: scale back to 1.0x (0.15s, OutBack)
5. Use SetUpdate(true) to animate even when timeScale is 0
6. Add optional click sound trigger
7. Apply UIColorPalette button color to all buttons via ButtonAnimator
8. Add HUD drop shadows via TextMeshPro underlay if applicable
9. Wire ButtonAnimator to restart and pause buttons in UIManager

## Files to Create/Modify
- `Sprites/UI/button-bg.png` — 9-slice button background sprite
- `Scripts/UI/ButtonAnimator.cs` — Button press/release animation handler
- `Scripts/UI/UIManager.cs` — Apply ButtonAnimator to menu buttons

## Acceptance Criteria
- [ ] Button sprite uses 9-slice border setup correctly
- [ ] Button scales to 0.9x on press (OutQuad, 0.1s)
- [ ] Button scales back to 1.0x on release (OutBack, 0.15s)
- [ ] Animations play even when timeScale is 0 (SetUpdate(true))
- [ ] Button color matches UIColorPalette.buttonColor
- [ ] All UI buttons (Restart, Pause, Resume) have ButtonAnimator attached
- [ ] Click feel is responsive and polished (not sluggish)
- [ ] Rapid taps don't cause animation glitches
