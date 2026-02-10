# T035: Art Integration

| Field | Value |
|-------|-------|
| **Phase** | 5 — Art & Polish |
| **Agent Type** | art-rigging-agent |
| **Depends On** | T031, T032, T033, T034 |
| **Blocks** | T036 |
| **Branch** | `feat/T035-art-integration` |
| **Status** | DONE |

## Objective
Update GameSetup.cs (Editor script) to properly build all new multi-part prefabs (rigged kookaburra, modular obstacles, layered background). Verify prefab regeneration works correctly after sprite decomposition and animation rework.

## Context
GameSetup.cs is the central hub for configuring prefabs and scene hierarchy. After major sprite and animation changes, this script must be updated to correctly assemble complex nested hierarchies with proper component references. This integration task ensures all Phase 5 art assets work together coherently in the game scene.

## Subtasks
1. Review GameSetup.cs current prefab instantiation logic
2. Update Kookaburra.prefab instantiation to use KookaburraRig references and animator controller
3. Update ObstaclePair prefab instantiation to handle modular obstacle generation
4. Add Background.prefab instantiation with all parallax layers and CloudSpawner
5. Verify all prefab references in GameSetup point to correct asset locations
6. Test prefab regeneration: delete all instances, re-run GameSetup, verify correct appearance
7. Document prefab assembly process for future art updates

## Files to Create/Modify
- Editor/GameSetup.cs
- Prefabs/Kookaburra.prefab
- Prefabs/ObstaclePair.prefab
- Prefabs/Background.prefab (create if not exists)

## Acceptance Criteria
- [ ] GameSetup.cs instantiates Kookaburra with correct rig and animator settings
- [ ] ObstaclePair generation accounts for segment tiling and cap placement
- [ ] Background layers all rendered with correct sorting and scroll behavior
- [ ] All prefab asset references resolve correctly (no null references)
- [ ] Regenerating prefabs from GameSetup produces identical visual result
- [ ] No missing GameObjects or disabled components in regenerated scene
- [ ] Documentation updated explaining prefab build process
