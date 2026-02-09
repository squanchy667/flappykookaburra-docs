# T015: Obstacle Art (Eucalyptus Trees)

| Field | Value |
|-------|-------|
| **Phase** | 3 — Polish |
| **Agent Type** | art-agent |
| **Depends On** | T008 |
| **Blocks** | — |
| **Branch** | `feat/T015-obstacle-art` |
| **Status** | PENDING |

## Objective

Replace placeholder pipe sprites with eucalyptus tree/branch obstacles that fit the Australian theme.

## Context

The generic pipes should become themed obstacles — eucalyptus tree trunks or branches growing from top and bottom of the screen. This is a visual-only change that replaces sprites without changing gameplay logic.

## Subtasks

1. Create obstacle sprites:
   - `Assets/Sprites/Obstacles/tree-trunk-top.png` (eucalyptus branch/trunk hanging from top)
   - `Assets/Sprites/Obstacles/tree-trunk-bottom.png` (eucalyptus trunk growing from bottom)
   - Sprites should tile vertically (trunk body can stretch, cap/tip at the gap end)
2. Alternative approach — use 9-slice sprites:
   - Create sliceable trunk sprite that stretches cleanly
   - Cap sprite for the end facing the gap
3. Update ObstaclePair prefab:
   - Replace placeholder sprites with tree sprites
   - Adjust collider sizes to match new sprites
4. Ensure sprites match the color palette (eucalyptus greens and bark browns)
5. Commit: `[Phase 3] T015: Eucalyptus tree obstacle art`

## Files to Create/Modify

- `Assets/Sprites/Obstacles/tree-trunk-top.png`
- `Assets/Sprites/Obstacles/tree-trunk-bottom.png`
- `Assets/Prefabs/ObstaclePair.prefab` (update sprite references)

## Acceptance Criteria

- [ ] Obstacles look like eucalyptus trees/branches
- [ ] Sprites tile or stretch cleanly at various gap sizes
- [ ] Colliders match visual bounds
- [ ] Art style consistent with background and kookaburra
