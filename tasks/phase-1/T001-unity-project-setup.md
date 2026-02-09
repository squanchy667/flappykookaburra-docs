# T001: Unity Project Setup

| Field | Value |
|-------|-------|
| **Phase** | 1 — Foundation |
| **Agent Type** | setup-agent |
| **Depends On** | — |
| **Blocks** | T002, T003, T004, T005 |
| **Branch** | `feat/T001-unity-project-setup` |
| **Status** | PENDING |

## Objective

Create the Unity project with proper folder structure, 2D settings, and essential packages.

## Context

Every other task depends on having a valid Unity project. This establishes the directory conventions, installs required packages (TextMeshPro, 2D Sprite, 2D Physics), and configures the project for 2D gameplay.

## Subtasks

1. Create Unity 2D project (URP not needed — use built-in renderer for simplicity)
2. Create folder structure under `Assets/`:
   - `Assets/Scripts/Systems/`
   - `Assets/Scripts/Player/`
   - `Assets/Scripts/Obstacles/`
   - `Assets/Scripts/UI/`
   - `Assets/Scripts/Utils/`
   - `Assets/Data/Difficulty/`
   - `Assets/Data/Bird/`
   - `Assets/Data/Audio/`
   - `Assets/Prefabs/`
   - `Assets/Scenes/`
   - `Assets/Sprites/`
   - `Assets/Audio/`
   - `Assets/UI/`
   - `Assets/Tests/PlayMode/`
   - `Assets/Tests/EditMode/`
3. Configure Project Settings:
   - Target resolution: 1080x1920 (portrait) or 800x600 (landscape — decide based on Flappy Bird convention: portrait)
   - Color space: Linear
   - Default orientation: Portrait
4. Install packages via Package Manager:
   - TextMeshPro
   - Test Framework
5. Create empty `MainScene.unity` in `Assets/Scenes/`
6. Set MainScene as the default scene in Build Settings
7. Commit: `[Phase 1] T001: Unity project setup with folder structure`

## Files to Create/Modify

- `Assets/Scenes/MainScene.unity`
- `ProjectSettings/ProjectSettings.asset` (resolution, orientation)
- `Packages/manifest.json` (TextMeshPro, Test Framework)
- All folder `.gitkeep` files

## Acceptance Criteria

- [ ] Unity project opens without errors in Unity 2022.3 LTS
- [ ] All `Assets/` subdirectories exist
- [ ] MainScene loads as default
- [ ] TextMeshPro and Test Framework packages installed
- [ ] Project configured for 2D, portrait orientation
