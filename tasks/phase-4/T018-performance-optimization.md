# T018: Performance Optimization

| Field | Value |
|-------|-------|
| **Phase** | 4 — Production |
| **Agent Type** | systems-agent |
| **Depends On** | T008, T014 |
| **Blocks** | T019 |
| **Branch** | `feat/T018-performance-optimization` |
| **Status** | PENDING |

## Objective

Profile and optimize the game to maintain consistent 60fps, minimize GC allocations, and ensure smooth WebGL performance.

## Context

Flappy Bird-style games must feel buttery smooth — any frame drop during gameplay is immediately noticeable and frustrating. WebGL builds are particularly sensitive to GC spikes.

## Subtasks

1. Profile with Unity Profiler:
   - Check for GC allocations in Update loops
   - Verify object pool is preventing Instantiate/Destroy calls during gameplay
   - Check texture memory usage
2. Optimize sprites:
   - Verify all sprites use appropriate compression (Crunch for WebGL)
   - Ensure sprite atlasing is configured (pack background, obstacles, UI)
   - `Assets/Sprites/SpriteAtlas.spriteatlas`
3. Optimize scripts:
   - Cache all GetComponent calls in Awake
   - Replace string-based Animator parameters with `Animator.StringToHash()`
   - Ensure no per-frame allocations (no string concat, LINQ, or boxing in Update)
4. Optimize parallax:
   - Verify seamless looping doesn't create extra sprites
   - Use shared materials where possible
5. Set quality settings for WebGL:
   - Disable unnecessary post-processing
   - Set fixed timestep appropriately
   - Configure Application.targetFrameRate = 60
6. Commit: `[Phase 4] T018: Performance optimization for 60fps WebGL`

## Files to Create/Modify

- `Assets/Sprites/SpriteAtlas.spriteatlas`
- Various scripts (cache optimizations)
- `ProjectSettings/QualitySettings.asset`
- `ProjectSettings/TimeManager.asset`

## Acceptance Criteria

- [ ] Game maintains 60fps in Unity Profiler
- [ ] Zero GC allocations during gameplay (after pool warmup)
- [ ] Sprites use appropriate compression and atlasing
- [ ] WebGL build runs smoothly in Chrome/Firefox
- [ ] No frame drops during obstacle spawning
