# T011: Audio Manager

| Field | Value |
|-------|-------|
| **Phase** | 3 — Polish |
| **Agent Type** | systems-agent |
| **Depends On** | T002, T007 |
| **Blocks** | — |
| **Branch** | `feat/T011-audio-manager` |
| **Status** | PENDING |

## Objective

Implement the AudioManager that plays sound effects (flap, score, collision) and ambient background audio, driven by AudioConfig ScriptableObject.

## Context

Audio brings the kookaburra to life. The iconic laughing call on scoring is the signature feature. Audio is driven by events from other systems, keeping it decoupled.

## Subtasks

1. Create `Assets/Scripts/Systems/AudioManager.cs`:
   - Singleton pattern
   - `[SerializeField] AudioConfig audioConfig`
   - Two AudioSources: one for SFX, one for music/ambient
   - `public void PlayFlap()`: play flapSound one-shot
   - `public void PlayScore()`: play scoreSound (kookaburra laugh) one-shot
   - `public void PlayCollision()`: play collisionSound one-shot
   - `public void StartAmbient()`: loop ambientLoop on music source
   - `public void StopAmbient()`: stop music source
   - Listen to `GameManager.OnGameStateChanged`:
     - Playing: StartAmbient()
     - GameOver: StopAmbient(), PlayCollision()
   - Listen to `ScoreManager.OnScoreChanged`: PlayScore()
2. Add placeholder audio clips (can be silent .wav files for now):
   - `Assets/Audio/flap.wav`
   - `Assets/Audio/kookaburra-laugh.wav`
   - `Assets/Audio/collision.wav`
   - `Assets/Audio/ambient.wav`
3. Wire clips into DefaultAudioConfig SO
4. Add AudioManager GameObject to MainScene with two AudioSource components
5. Update PlayerController to call `AudioManager.Instance.PlayFlap()` on flap
6. Commit: `[Phase 3] T011: Audio manager with SFX and ambient audio`

## Files to Create/Modify

- `Assets/Scripts/Systems/AudioManager.cs`
- `Assets/Audio/flap.wav` (placeholder)
- `Assets/Audio/kookaburra-laugh.wav` (placeholder)
- `Assets/Audio/collision.wav` (placeholder)
- `Assets/Audio/ambient.wav` (placeholder)
- `Assets/Data/Audio/DefaultAudioConfig.asset` (wire clips)
- `Assets/Scripts/Player/PlayerController.cs` (add flap SFX call)
- `Assets/Scenes/MainScene.unity`

## Acceptance Criteria

- [ ] Flap sound plays on each tap
- [ ] Kookaburra laugh plays on score increment
- [ ] Collision sound plays on death
- [ ] Ambient audio loops during gameplay
- [ ] Volume levels configurable in AudioConfig SO
- [ ] Audio stops/starts with game state transitions
