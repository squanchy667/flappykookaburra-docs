# T030: DOTween Installation

| Field | Value |
|-------|-------|
| **Phase** | 5 — Art & Polish |
| **Agent Type** | art-rigging-agent |
| **Depends On** | None |
| **Blocks** | T031, T033, T034 |
| **Branch** | `feat/T030-dotween-installation` |
| **Status** | DONE |

## Objective
Integrate DOTween lightweight library into the project and refactor ScreenShake.cs from coroutine-based to DOTween-based animation for cleaner, more performant screen shake effects.

## Context
DOTween is a powerful tweening library that replaces coroutine-heavy animation code with declarative tweens. This foundation enables smooth, tweakable animations for camera shake, UI transitions, and object movements throughout Phase 5 polish work. Installing it early allows dependent rigging tasks to use DOTween patterns immediately.

## Subtasks
1. Create DOTween plugin directory structure at Assets/Plugins/DOTween/
2. Implement DOTween.cs core library with core tween engine and extension methods
3. Create DOTweenExtensions.cs with Unity-specific helpers (transform, color, scale tweens)
4. Create DOTweenInitializer.cs MonoBehaviour for initialization and cleanup
5. Refactor ScreenShake.cs to use DOTween's DOShakePosition instead of coroutine
6. Test tween sequences with delay, duration, easing parameters
7. Document DOTween API usage in developer guides

## Files to Create/Modify
- Assets/Plugins/DOTween/DOTween.cs
- Assets/Plugins/DOTween/DOTweenExtensions.cs
- Scripts/Systems/DOTweenInitializer.cs
- Scripts/Utils/ScreenShake.cs

## Acceptance Criteria
- [ ] DOTween library files created with core tween engine and easing functions
- [ ] DOTweenExtensions provide Vector3, float, Color tweens for common use cases
- [ ] DOTweenInitializer MonoBehaviour can be added to GameManager scene
- [ ] ScreenShake.cs refactored to use DOShakePosition with same visual result
- [ ] All tweens properly clean up on Application.quit or object destruction
- [ ] No external dependencies (standalone implementation)
