# Changelog

All notable changes to FlappyKookaburra will be documented in this file.

## [Unreleased]

<!-- Entries added automatically by /sync-docs and /execute-phase -->

## [2026-02-10] Phase 5-6: Premium Visual Upgrade

### Phase 5 — Art & Animation Overhaul (T030-T035)
- T030: Custom DOTween-compatible tweening library (Assets/Plugins/DOTween/) — DONE
- T031: Bird sprite integration with real pixel art Kookaburra — DONE
- T032: Scale-based squash/stretch animator (Idle, Flap, Glide, Die) — DONE
- T033: Obstacle art — real eucalyptus pipe sprites — DONE
- T034: Environment art — Australian outback backgrounds (far mountains, near trees, ground) — DONE
- T035: Art integration and GameSetup overhaul — DONE

### Phase 6 — UI Premium Polish (T036-T042)
- T036: UIColorPalette ScriptableObject with themed colors — DONE
- T037: MedalConfig SO + MedalDisplay + SpriteScoreDisplay — DONE
- T038: GameOverSequence with DOTween choreography (slide, count-up, medal pop) — DONE
- T039: TitleScreenAnimator (logo drop, bob, tap pulse, exit) — DONE
- T040: DeathSequence (screen flash, camera shake, slow-mo) — DONE
- T041: ButtonAnimator (IPointerDown/Up with DOTween feedback) — DONE
- T042: UI integration — UIManager wired to all premium systems — DONE

### Infrastructure
- Custom DOTween library with Tween, Sequence, easing functions, extension methods
- DOTween.asmdef for assembly isolation + FlappyKookaburra.asmdef reference
- DOTweenInitializer with RuntimeInitializeOnLoadMethod auto-init
- 2 specialized agents: art-rigging-agent, ui-premium-agent
- 13 task specs in docs repo (phase-5 and phase-6)

### Known Limitations
- Bird sprite is single-frame PNG with scale animation; the 5-frame animation sprite sheet (animation.jpg) needs manual Unity Editor work to slice and wire as sprite-swap animation
- Pixel art sprites need PPU tuning in Unity Editor to get correct size/proportions
- Real art assets (Kookaburra.png, Pipe.png, backgrounds, Ground.png) are in the project but need manual Editor adjustment for sizing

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
