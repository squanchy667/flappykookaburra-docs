# T033: Obstacle Modularization

| Field | Value |
|-------|-------|
| **Phase** | 5 — Art & Polish |
| **Agent Type** | art-rigging-agent |
| **Depends On** | T030 |
| **Blocks** | T035 |
| **Branch** | `feat/T033-obstacle-modularization` |
| **Status** | DONE |

## Objective
Replace the monolithic pipe.png obstacle sprite with a modular trunk system using tiled trunk-segment sprites and trunk-cap-top/trunk-cap-bottom caps. Update ObstaclePair prefab to dynamically tile segments based on gap size.

## Context
Modular obstacles allow dynamic gap sizing without creating dozens of sprite variants. A tiled segment approach scales to any height while keeping memory footprint small. Decorative caps make the system visually polished and wood-like (fitting the kookaburra/nature theme). This also enables future features like rotating log obstacles.

## Subtasks
1. Create trunk-segment.png sprite (wood texture, tiled vertically, ~32x64 pixels)
2. Create trunk-cap-top.png and trunk-cap-bottom.png (log end caps with wood grain)
3. Update ObstaclePair.cs to dynamically instantiate SpriteRenderers for tiled segments
4. Set sorting order for caps (back) and segments (front) to prevent z-fighting
5. Adjust collision boxes for modular obstacle (multiple Box2D colliders or composite shape)
6. Test gap size variations: small (150 units), medium (200), large (250)
7. Verify performance with 10+ obstacles visible simultaneously

## Files to Create/Modify
- Sprites/Obstacles/trunk-segment.png
- Sprites/Obstacles/trunk-cap-top.png
- Sprites/Obstacles/trunk-cap-bottom.png
- Scripts/Obstacles/ObstaclePair.cs
- Prefabs/ObstaclePair.prefab

## Acceptance Criteria
- [ ] All 3 trunk sprite PNGs created with consistent wood texture styling
- [ ] ObstaclePair dynamically tiles segments to fit calculated obstacle height
- [ ] Caps positioned at top and bottom of segment stack with correct orientation
- [ ] Collision detection works correctly on tiled obstacles (no gaps or overlaps)
- [ ] ObstaclePair prefab can be instantiated at varied gap sizes
- [ ] No visual seams between tiled segments (UV alignment correct)
- [ ] Performance remains stable with multiple obstacles
