# Editor Fixes & Scene Setup Learnings

Lessons learned from transitioning FlappyKookaburra from code-generated infrastructure to a playable game in the Unity Editor. These issues were discovered after running `Tools > Game > Setup Game` (the `GameSetup.cs` editor script).

---

## 1. Package Gaps

The project factory generated `manifest.json` without several packages required by the codebase:

| Package | Why Needed | Symptom |
|---------|-----------|---------|
| `com.unity.ugui` | Unity UI (Canvas, Button, Image) | Compile errors in UIManager.cs |
| `com.unity.textmeshpro` | TextMeshProUGUI components | Compile errors in UI scripts |
| `com.unity.test-framework` | NUnit test attributes | Test files fail to compile |

**Fix**: Added missing packages to `Packages/manifest.json` manually.

**Recommendation**: The project factory's `unity-game` template should include these packages in the base manifest, since UI and testing are standard in every game project.

## 2. Assembly Definition Issues

### 2.1 `optionalUnityReferences` Duplication

The generated test `.asmdef` files included `"optionalUnityReferences": ["TestAssemblies"]` which conflicts with explicit `com.unity.test-framework` references. Unity 2022.3 treats this as a warning/error.

**Fix**: Removed `optionalUnityReferences` from test `.asmdef` files — the explicit reference to `com.unity.test-framework` is sufficient.

### 2.2 Test Assembly Can't Reference `Assembly-CSharp`

Unity's implicit `Assembly-CSharp` assembly (where all scripts without an `.asmdef` live) cannot be directly referenced by name from a test `.asmdef`. Test files couldn't access game classes like `GameManager`, `PlayerController`, etc.

**Fix**: Created `Assets/Scripts/FlappyKookaburra.asmdef` — a game assembly definition that explicitly names the game assembly. Test `.asmdef` files reference `FlappyKookaburra` by name.

**Recommendation**: The project factory should always generate a root game `.asmdef` alongside test `.asmdef` files for Unity projects.

## 3. Prefab Geometry Mismatch (Invisible Pipes)

### The Problem

`ObstaclePair._pipeHeight = 20f`, and `Setup()` positions pipe centers at `gapCenterY ± halfGap + pipeHeight/2`. With default gap center at ~0 and gap size 4:

- Top pipe center: y = 0 + 2 + 10 = **y = 12**
- Bottom pipe center: y = 0 - 2 - 10 = **y = -12**

But the camera shows y = -5 to y = 5 (orthographic size 5). The pipe sprite is only 4 world units tall (256px at 64ppu), so the sprites were entirely offscreen.

### The Fix

Scale each pipe's transform to match `_pipeHeight`:
```csharp
top.transform.localScale = new Vector3(3f, 5f, 1f);    // 4 units × 5 = 20 units tall
bottom.transform.localScale = new Vector3(3f, 5f, 1f); // Also widened for visibility
```

The Y scale of 5 makes the 4-unit sprite cover 20 units, matching `_pipeHeight`. The X scale of 3 widens the pipe from 0.5 to 1.5 units for reasonable gameplay width.

### Root Cause

The code assumed placeholder sprites would be large enough to fill the configured pipe height. `GameSetup.cs` creates 32×256px sprites at 64ppu (= 0.5 × 4 world units), but `ObstaclePair` assumes pipes are 20 units tall. The editor script needs to bridge this gap with transform scaling.

## 4. Missing World Boundaries

### The Problem

`PlayerController.Die()` only triggers on `OnCollisionEnter2D`, but nothing exists above or below the visible screen. The bird can fly infinitely upward or fall infinitely downward without dying.

### The Fix

Added ground and ceiling GameObjects with `BoxCollider2D` in `SetupScene()`:
- **Ground**: y = -6 (one unit below screen bottom at y = -5)
- **Ceiling**: y = 6 (one unit above screen top at y = 5)
- Both use wide BoxCollider2D (40 × 1 units) to catch the bird

The bird's `CircleCollider2D` collides with these boundaries, triggering `OnCollisionEnter2D` → `Die()`.

## 5. Recommendations for Project Factory

### Template Changes

1. **Include UI/testing packages in base manifest** — `com.unity.ugui`, `com.unity.textmeshpro`, `com.unity.test-framework` should be in every `unity-game` template's `manifest.json`.

2. **Generate root game `.asmdef`** — Always create a game assembly definition alongside test assemblies so tests can reference game code.

3. **Remove deprecated `optionalUnityReferences`** — Use explicit package references in test `.asmdef` files instead.

### Editor Script Pattern

4. **Match sprite scale to physics assumptions** — When code uses a `_pipeHeight` or similar dimension, the editor setup script must scale placeholder sprites to match. Add a comment or assertion linking sprite dimensions to physics constants.

5. **Always create world boundaries** — Every 2D game needs ground/ceiling/wall colliders. The editor setup script (or a dedicated task) should create these by default.

6. **Add a "Scene Wiring Verification" task** — After all code tasks complete, include a dedicated task that runs the editor setup script, plays the game, and verifies the core loop works. This catches geometry/physics mismatches before the project is declared complete.

### Task Spec Improvements

7. **Include sprite dimensions in task specs** — When a task creates sprites and another task positions them, both specs should agree on world-unit dimensions.

8. **Tag tasks with `editor-required`** — Clearly mark which tasks need Unity Editor operations vs pure code generation.
