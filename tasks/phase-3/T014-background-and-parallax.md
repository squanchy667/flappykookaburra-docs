# T014: Background Art and Parallax Scrolling

| Field | Value |
|-------|-------|
| **Phase** | 3 — Polish |
| **Agent Type** | art-agent |
| **Depends On** | T006, T008 |
| **Blocks** | — |
| **Branch** | `feat/T014-background-and-parallax` |
| **Status** | PENDING |

## Objective

Create layered background art (sky, distant hills, near trees, ground) with parallax scrolling to create depth.

## Context

Parallax scrolling gives the flat 2D game a sense of depth and motion. Multiple layers scroll at different speeds — distant elements slower, near elements faster — creating the illusion of a 3D environment.

## Subtasks

1. Create background sprites (placeholder or simple gradient art):
   - `Assets/Sprites/Background/sky.png` (static gradient, light blue to warm orange)
   - `Assets/Sprites/Background/hills.png` (distant hills silhouette, repeating)
   - `Assets/Sprites/Background/trees.png` (eucalyptus tree silhouettes, repeating)
   - `Assets/Sprites/Background/ground.png` (ground strip, repeating)
2. Create `Assets/Scripts/Systems/ParallaxLayer.cs`:
   - `[SerializeField] float scrollSpeedMultiplier` (0.0 = static, 1.0 = full scroll speed)
   - Two SpriteRenderers side-by-side for seamless looping
   - `Update()`: move both sprites left, when one is fully off-screen, reposition it to the right
   - Speed driven by `DifficultyManager.CurrentScrollSpeed * scrollSpeedMultiplier` (or base speed if DifficultyManager not yet initialized)
3. Set up parallax layers in MainScene:
   - Sky: static (scrollSpeedMultiplier = 0)
   - Hills: slow (scrollSpeedMultiplier = 0.2)
   - Trees: medium (scrollSpeedMultiplier = 0.5)
   - Ground: full speed (scrollSpeedMultiplier = 1.0)
4. Set proper sorting layers:
   - Background (sky, hills, trees)
   - Ground
   - Obstacles
   - Player
   - UI
5. Commit: `[Phase 3] T014: Background art with parallax scrolling`

## Files to Create/Modify

- `Assets/Scripts/Systems/ParallaxLayer.cs`
- `Assets/Sprites/Background/sky.png`
- `Assets/Sprites/Background/hills.png`
- `Assets/Sprites/Background/trees.png`
- `Assets/Sprites/Background/ground.png`
- `Assets/Scenes/MainScene.unity` (parallax layers, sorting layers)

## Acceptance Criteria

- [ ] Background layers scroll at different speeds
- [ ] Layers loop seamlessly with no visible seam
- [ ] Sky is static, ground matches obstacle speed
- [ ] Sorting layers render in correct order
- [ ] Parallax stops when game is not in Playing state
