# T003: ScriptableObject Definitions

| Field | Value |
|-------|-------|
| **Phase** | 1 — Foundation |
| **Agent Type** | systems-agent |
| **Depends On** | T001 |
| **Blocks** | T006, T008, T010 |
| **Branch** | `feat/T003-scriptable-object-definitions` |
| **Status** | PENDING |

## Objective

Define all ScriptableObject data types and create default asset instances for bird stats, difficulty config, and audio config.

## Context

ScriptableObjects make the game data-driven — designers (or AI agents) can tweak values in the Inspector without touching code. Defining these early lets all gameplay systems reference them from the start.

## Subtasks

1. Create `Assets/Scripts/Data/BirdStats.cs`:
   ```csharp
   [CreateAssetMenu(fileName = "BirdStats", menuName = "FlappyKookaburra/BirdStats")]
   public class BirdStats : ScriptableObject
   {
       public float flapForce = 5f;
       public float gravityScale = 2.5f;
       public float maxUpwardVelocity = 8f;
       public float rotationSpeed = 10f;
       public float deathRotation = -90f;
   }
   ```
2. Create `Assets/Scripts/Data/DifficultyConfig.cs`:
   ```csharp
   [CreateAssetMenu(fileName = "DifficultyConfig", menuName = "FlappyKookaburra/DifficultyConfig")]
   public class DifficultyConfig : ScriptableObject
   {
       public float initialGapSize = 4f;
       public float minimumGapSize = 2.5f;
       public AnimationCurve gapSizeCurve;        // maps score → gap multiplier
       public float initialScrollSpeed = 3f;
       public float maximumScrollSpeed = 6f;
       public AnimationCurve scrollSpeedCurve;     // maps score → speed multiplier
       public float spawnInterval = 1.5f;
       public float minimumSpawnInterval = 0.8f;
       public AnimationCurve spawnIntervalCurve;   // maps score → interval multiplier
   }
   ```
3. Create `Assets/Scripts/Data/AudioConfig.cs`:
   ```csharp
   [CreateAssetMenu(fileName = "AudioConfig", menuName = "FlappyKookaburra/AudioConfig")]
   public class AudioConfig : ScriptableObject
   {
       public AudioClip flapSound;
       public AudioClip scoreSound;      // kookaburra laugh
       public AudioClip collisionSound;
       public AudioClip ambientLoop;
       [Range(0f, 1f)] public float sfxVolume = 1f;
       [Range(0f, 1f)] public float musicVolume = 0.5f;
   }
   ```
4. Create default SO instances:
   - `Assets/Data/Bird/DefaultBirdStats.asset`
   - `Assets/Data/Difficulty/DefaultDifficultyConfig.asset`
   - `Assets/Data/Audio/DefaultAudioConfig.asset`
5. Configure default AnimationCurve values in DifficultyConfig (linear ramp over 0-50 score range)
6. Commit: `[Phase 1] T003: ScriptableObject definitions with default assets`

## Files to Create/Modify

- `Assets/Scripts/Data/BirdStats.cs`
- `Assets/Scripts/Data/DifficultyConfig.cs`
- `Assets/Scripts/Data/AudioConfig.cs`
- `Assets/Data/Bird/DefaultBirdStats.asset`
- `Assets/Data/Difficulty/DefaultDifficultyConfig.asset`
- `Assets/Data/Audio/DefaultAudioConfig.asset`

## Acceptance Criteria

- [ ] All three SO types appear in Create Asset menu
- [ ] Default assets created with sensible starting values
- [ ] AnimationCurves configured in DifficultyConfig
- [ ] All SO fields exposed in Inspector
