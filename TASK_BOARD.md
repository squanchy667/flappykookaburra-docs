# Task Board

## How This Works

Each task has a dedicated spec file in `tasks/` with full context for an autonomous agent to execute it independently. Tasks within a phase can run in parallel unless blocked by dependencies.

### Task Lifecycle
```
PENDING → IN_PROGRESS → IN_REVIEW → DONE
                ↓
            BLOCKED (waiting on dependency)
```

### Agent Assignment
Each task specifies a recommended agent type. When starting work, spin up an agent for each unblocked task and let them work in parallel.

---

## Phase 1 — Foundation

| ID | Task | Agent Type | Depends On | Status |
|----|------|-----------|------------|--------|
| T001 | [Unity Project Setup](tasks/phase-1/T001-unity-project-setup.md) | setup-agent | — | PENDING |
| T002 | [GameManager Singleton](tasks/phase-1/T002-game-manager-singleton.md) | systems-agent | T001 | PENDING |
| T003 | [ScriptableObject Definitions](tasks/phase-1/T003-scriptable-object-definitions.md) | systems-agent | T001 | PENDING |
| T004 | [Object Pool Utility](tasks/phase-1/T004-object-pool.md) | systems-agent | T001 | PENDING |
| T005 | [Camera Setup and World Bounds](tasks/phase-1/T005-camera-and-bounds.md) | systems-agent | T001 | PENDING |

## Phase 2 — Core Gameplay

| ID | Task | Agent Type | Depends On | Status |
|----|------|-----------|------------|--------|
| T006 | [Player Controller (Kookaburra)](tasks/phase-2/T006-player-controller.md) | gameplay-agent | T002, T003, T005 | PENDING |
| T007 | [Score Manager](tasks/phase-2/T007-score-manager.md) | systems-agent | T002 | PENDING |
| T008 | [Obstacle Spawner and Obstacles](tasks/phase-2/T008-obstacle-spawner.md) | gameplay-agent | T002, T003, T004, T005, T007 | PENDING |
| T009 | [Basic UI (Menu, HUD, Game Over)](tasks/phase-2/T009-basic-ui.md) | ui-agent | T002, T007 | PENDING |

## Phase 3 — Polish

| ID | Task | Agent Type | Depends On | Status |
|----|------|-----------|------------|--------|
| T010 | [Difficulty Manager](tasks/phase-3/T010-difficulty-manager.md) | gameplay-agent | T002, T003, T007, T008 | PENDING |
| T011 | [Audio Manager](tasks/phase-3/T011-audio-manager.md) | systems-agent | T002, T007 | PENDING |
| T012 | [Kookaburra Animations](tasks/phase-3/T012-kookaburra-animations.md) | art-agent | T006 | PENDING |
| T013 | [UI Polish and Styling](tasks/phase-3/T013-ui-polish.md) | ui-agent | T009 | PENDING |
| T014 | [Background Art and Parallax](tasks/phase-3/T014-background-and-parallax.md) | art-agent | T006, T008 | PENDING |
| T015 | [Obstacle Art (Eucalyptus Trees)](tasks/phase-3/T015-obstacle-art.md) | art-agent | T008 | PENDING |

## Phase 4 — Production

| ID | Task | Agent Type | Depends On | Status |
|----|------|-----------|------------|--------|
| T016 | [Play Mode Tests](tasks/phase-4/T016-play-mode-tests.md) | test-agent | T006, T007, T008 | PENDING |
| T017 | [Edit Mode Tests](tasks/phase-4/T017-edit-mode-tests.md) | test-agent | T003 | PENDING |
| T018 | [Performance Optimization](tasks/phase-4/T018-performance-optimization.md) | systems-agent | T008, T014 | PENDING |
| T019 | [WebGL Build and Deployment](tasks/phase-4/T019-webgl-build-and-deploy.md) | devops-agent | T016, T017, T018, T020 | PENDING |
| T020 | [Final Polish and Tuning](tasks/phase-4/T020-final-polish-and-tuning.md) | gameplay-agent | T010, T011, T012, T013, T014, T015 | PENDING |

---

## Summary

| Phase | Theme | Tasks | Parallel Batches |
|-------|-------|-------|-----------------|
| 1 | Foundation | 5 (T001–T005) | 2 (T001 solo → T002-T005 parallel) |
| 2 | Core Gameplay | 4 (T006–T009) | 2 (T006+T007 → T008+T009) |
| 3 | Polish | 6 (T010–T015) | 1 (all can run in parallel) |
| 4 | Production | 5 (T016–T020) | 3 (T016+T017 → T018+T020 → T019) |
| **Total** | | **20 tasks** | **8 batches** |
