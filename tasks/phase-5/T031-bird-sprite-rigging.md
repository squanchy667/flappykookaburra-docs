# T031: Bird Sprite Rigging

| Field | Value |
|-------|-------|
| **Phase** | 5 — Art & Polish |
| **Agent Type** | art-rigging-agent |
| **Depends On** | T030 |
| **Blocks** | T032 |
| **Branch** | `feat/T031-bird-sprite-rigging` |
| **Status** | DONE |

## Objective
Decompose the monolithic kookaburra.png sprite into 5 separate body parts (body, wing, tail, eye) and create KookaburraRig.cs MonoBehaviour to manage their relative transformations and animations independently.

## Context
A rigged bird sprite allows independent animation of wings, tail, and eyes for more expressive and realistic movement. Breaking the sprite into parts enables rotation-based animations and skeletal-style deformation without baking animation frames. This modular approach also supports future variations (different bird species, damage states).

## Subtasks
1. Decompose original kookaburra.png into 5 PNG files: body, wing, tail, eye, feet
2. Position each sprite at correct anchor points for hierarchical rotation
3. Create KookaburraRig.cs MonoBehaviour with child part references and local rotation accessors
4. Restructure Kookaburra.prefab with nested SpriteRenderer children under body root
5. Test hierarchical transform chains: body → wing rotation pivot, body → tail rotation pivot
6. Verify prefab instantiation maintains sprite visibility order (z-sorting)
7. Document sprite decomposition and rig hierarchy in art guidelines

## Files to Create/Modify
- Sprites/Kookaburra/kookaburra-body.png
- Sprites/Kookaburra/kookaburra-wing.png
- Sprites/Kookaburra/kookaburra-tail.png
- Sprites/Kookaburra/kookaburra-eye.png
- Sprites/Kookaburra/kookaburra-feet.png
- Scripts/Player/KookaburraRig.cs
- Prefabs/Kookaburra.prefab

## Acceptance Criteria
- [ ] All 5 sprite PNGs created with transparent backgrounds at 256x256 or higher
- [ ] KookaburraRig.cs exposes wing, tail, eye rotation properties
- [ ] Kookaburra.prefab hierarchy shows nested SpriteRenderer children
- [ ] Z-order (sorting order) correctly positioned to prevent sprite overlap artifacts
- [ ] Child transforms update correctly with parent body rotation (hierarchical)
- [ ] Prefab can be instantiated and sprites render correctly in-game
