# Development Agents

## Agent Types

| Agent | Description | Skills |
|-------|-------------|--------|
| **setup-agent** | Project scaffolding, Unity configuration, package installation | Unity Editor, project settings, package manager |
| **systems-agent** | Core systems, singletons, utilities, data infrastructure | C#, MonoBehaviour patterns, ScriptableObjects, optimization |
| **gameplay-agent** | Player mechanics, obstacles, scoring, difficulty, game feel | C#, Rigidbody2D, physics, collision, gameplay tuning |
| **ui-agent** | Menu screens, HUD, overlays, styling, UI animations | Unity UI, TextMeshPro, Canvas, UI transitions |
| **art-agent** | Sprite creation, animations, background art, visual assets | Sprite editing, Unity Animator, parallax, sprite sheets |
| **test-agent** | Play mode and edit mode tests, test infrastructure | Unity Test Framework, NUnit, test assembly definitions |
| **devops-agent** | Build configuration, deployment, performance profiling | WebGL builds, hosting, profiler, quality settings |

## Batch Execution Plan

### Batch 1 — Bootstrap
| Agent | Task |
|-------|------|
| setup-agent | T001: Unity Project Setup |

### Batch 2 — Foundation Systems
| Agent | Task |
|-------|------|
| systems-agent (A) | T002: GameManager Singleton |
| systems-agent (B) | T003: ScriptableObject Definitions |
| systems-agent (C) | T004: Object Pool Utility |
| systems-agent (D) | T005: Camera Setup and World Bounds |

**Max parallel: 4 agents**

### Batch 3 — Core Gameplay (Part 1)
| Agent | Task |
|-------|------|
| gameplay-agent | T006: Player Controller |
| systems-agent | T007: Score Manager |

**Max parallel: 2 agents**

### Batch 4 — Core Gameplay (Part 2)
| Agent | Task |
|-------|------|
| gameplay-agent | T008: Obstacle Spawner |
| ui-agent | T009: Basic UI |

**Max parallel: 2 agents**

### Batch 5 — Polish
| Agent | Task |
|-------|------|
| gameplay-agent | T010: Difficulty Manager |
| systems-agent | T011: Audio Manager |
| art-agent (A) | T012: Kookaburra Animations |
| ui-agent | T013: UI Polish |
| art-agent (B) | T014: Background and Parallax |
| art-agent (C) | T015: Obstacle Art |

**Max parallel: 6 agents**

### Batch 6 — Testing
| Agent | Task |
|-------|------|
| test-agent (A) | T016: Play Mode Tests |
| test-agent (B) | T017: Edit Mode Tests |

**Max parallel: 2 agents**

### Batch 7 — Final Prep
| Agent | Task |
|-------|------|
| systems-agent | T018: Performance Optimization |
| gameplay-agent | T020: Final Polish and Tuning |

**Max parallel: 2 agents**

### Batch 8 — Ship It
| Agent | Task |
|-------|------|
| devops-agent | T019: WebGL Build and Deploy |

**Max parallel: 1 agent**

## Coverage Matrix

| Agent Type | Tasks | Phase Coverage |
|-----------|-------|----------------|
| setup-agent | T001 | Phase 1 |
| systems-agent | T002, T003, T004, T005, T007, T011, T018 | Phase 1, 2, 3, 4 |
| gameplay-agent | T006, T008, T010, T020 | Phase 2, 3, 4 |
| ui-agent | T009, T013 | Phase 2, 3 |
| art-agent | T012, T014, T015 | Phase 3 |
| test-agent | T016, T017 | Phase 4 |
| devops-agent | T019 | Phase 4 |
