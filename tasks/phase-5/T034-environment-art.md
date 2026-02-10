# T034: Environment Art

| Field | Value |
|-------|-------|
| **Phase** | 5 — Art & Polish |
| **Agent Type** | art-rigging-agent |
| **Depends On** | T030 |
| **Blocks** | T035 |
| **Branch** | `feat/T034-environment-art` |
| **Status** | DONE |

## Objective
Create 4+ parallax background layers (sky gradient, hills silhouette, trees midground, clouds, near grass) and implement CloudSpawner.cs for dynamic cloud spawning. Add modular ground with surface and underground sections for visual depth.

## Context
A layered parallax background creates visual depth and enhances immersion without expensive 3D geometry. Dynamic cloud spawning adds movement and life to the scene. Modular ground allows varied terrain and future obstacles like underground tunnels. Together, these elements transform the visual presentation from minimal to polished.

## Subtasks
1. Create sky-gradient.png (blue sky, subtle gradient top to bottom)
2. Create hills-silhouette.png (dark foreground hills, no details)
3. Create trees-midground.png (tree silhouettes, some variation in height)
4. Create cloud-small.png and cloud-large.png (white cloud sprites, varied sizes)
5. Create ground-surface.png (grass/soil surface layer, ~96 pixels tall)
6. Create ground-sub.png (underground layer, dirt/roots texture)
7. Implement CloudSpawner.cs: spawns clouds at random Y, scrolls with parallax speed
8. Set up parallax layer GameObjects with correct sorting order and scroll speeds
9. Create background layer prefab combining all layers
10. Test parallax scrolling at various game speeds

## Files to Create/Modify
- Sprites/Background/sky-gradient.png
- Sprites/Background/hills-silhouette.png
- Sprites/Background/trees-midground.png
- Sprites/Background/cloud-small.png
- Sprites/Background/cloud-large.png
- Sprites/Ground/ground-surface.png
- Sprites/Ground/ground-sub.png
- Scripts/Systems/CloudSpawner.cs
- Prefabs/Background.prefab (optional, for convenience)

## Acceptance Criteria
- [ ] All 7 background/ground sprite PNGs created with consistent art style
- [ ] CloudSpawner correctly instantiates cloud GameObjects at screen edges
- [ ] Parallax layers scroll at different speeds (sky slowest, near grass fastest)
- [ ] Sorting order correct: sky, hills, trees, clouds, ground-surface, ground-sub, obstacles, player
- [ ] No visual gaps between tiled ground layers at any resolution
- [ ] Cloud spawning performance acceptable (object pooling or culling)
- [ ] Background layers loop seamlessly as player progresses
