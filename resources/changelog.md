# Changelog

All notable changes to FlappyKookaburra will be documented in this file.

## [Unreleased]

<!-- Entries added automatically by /sync-docs and /execute-phase -->

## [2026-02-09] Editor Integration Fixes

### Bug Fixes
- Fixed invisible pipe obstacles — scaled pipe transforms to (3, 5, 1) to match `_pipeHeight = 20f` sprite-to-physics mapping
- Added ground (y=-6) and ceiling (y=6) colliders so bird dies when leaving screen bounds
- Added missing packages to manifest.json: `com.unity.ugui`, `com.unity.textmeshpro`, `com.unity.test-framework`
- Fixed test assembly definitions — created `FlappyKookaburra.asmdef` so tests can reference game code
- Removed deprecated `optionalUnityReferences` from test `.asmdef` files

### Documentation
- Added `resources/editor-fixes-and-scene-setup.md` documenting all Editor integration learnings
- Updated `known-issues.md` with resolved issues

## [2026-02-09] Phase 4, Batch 1
- T016: Play mode tests for core gameplay (PlayerController, ScoreManager, ObstacleSpawner, GameState) — DONE
- T017: Edit mode tests for ScriptableObjects and ObjectPool utility — DONE
- T018: Performance optimization (Camera.main caching, null guards, FrameRateManager) — DONE
- T020: Final polish with screen shake, particle spawner, grace period — DONE

## [2026-02-09] Phase 4, Batch 2
- T019: WebGL build script and configuration (actual build requires Unity Editor) — DONE*

## [2026-02-09] Phase 3, Batch 1
- T010: Difficulty manager with AnimationCurve-based progression — DONE
- T011: Audio manager singleton with SFX/ambient support — DONE
- T013: UI polish with fade-in, score punch effect, new high score indicator — DONE
- T014: Parallax scrolling layer system for backgrounds — DONE
- T015: Obstacle art directories (sprites require Unity Editor) — DONE*

## [2026-02-09] Phase 3, Batch 2
- T012: Kookaburra animation integration with Animator triggers — DONE

## [2026-02-09] Phase 1, Batch 1
- T001: Unity project setup with folder structure — DONE

## [2026-02-09] Phase 1, Batch 2
- T002: GameManager singleton with state machine — DONE
- T003: ScriptableObject definitions (BirdStats, DifficultyConfig, AudioConfig) — DONE
- T004: Generic object pool utility — DONE
- T005: WorldBounds utility for camera-based boundaries — DONE

## [2026-02-09] Phase 2, Batch 1
- T006: Player controller with tap-to-flap mechanics — DONE
- T007: Score manager with high score persistence — DONE

## [2026-02-09] Phase 2, Batch 2
- T008: Obstacle spawner with object pooling and score zones — DONE
- T009: Basic UI with menu, HUD, and game over screens — DONE
