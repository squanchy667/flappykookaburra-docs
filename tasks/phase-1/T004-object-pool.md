# T004: Object Pool Utility

| Field | Value |
|-------|-------|
| **Phase** | 1 — Foundation |
| **Agent Type** | systems-agent |
| **Depends On** | T001 |
| **Blocks** | T008 |
| **Branch** | `feat/T004-object-pool` |
| **Status** | PENDING |

## Objective

Implement a generic object pool for recycling obstacle GameObjects to avoid runtime allocation and GC spikes.

## Context

Flappy Bird constantly spawns and destroys obstacles. Without pooling, this causes garbage collection stutters. A simple generic pool solves this and is used by ObstacleSpawner.

## Subtasks

1. Create `Assets/Scripts/Utils/ObjectPool.cs`:
   - Generic `ObjectPool<T> where T : MonoBehaviour`
   - Constructor takes prefab reference and initial pool size
   - `T Get()` — return inactive object or instantiate new one
   - `void Return(T obj)` — deactivate and return to pool
   - `void PreWarm(int count)` — pre-instantiate objects on scene load
   - Pool parent Transform to keep hierarchy clean
2. Commit: `[Phase 1] T004: Generic object pool utility`

## Files to Create/Modify

- `Assets/Scripts/Utils/ObjectPool.cs`

## Acceptance Criteria

- [ ] Pool pre-warms specified number of objects
- [ ] Get() returns inactive objects before creating new ones
- [ ] Return() deactivates object and makes it available
- [ ] Pooled objects parented under a pool container in hierarchy
