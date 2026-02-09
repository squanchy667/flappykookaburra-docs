# T002: GameManager Singleton

| Field | Value |
|-------|-------|
| **Phase** | 1 — Foundation |
| **Agent Type** | systems-agent |
| **Depends On** | T001 |
| **Blocks** | T006, T007, T008, T009, T010, T011 |
| **Branch** | `feat/T002-game-manager-singleton` |
| **Status** | PENDING |

## Objective

Implement the central GameManager singleton that owns the game state machine and coordinates all systems.

## Context

GameManager is the backbone — it manages Menu → Playing → GameOver state transitions and provides events that all other systems subscribe to. Every gameplay system depends on this.

## Subtasks

1. Create `Assets/Scripts/Systems/GameState.cs`:
   ```csharp
   public enum GameState { Menu, Playing, GameOver }
   ```
2. Create `Assets/Scripts/Systems/GameManager.cs`:
   - Singleton MonoBehaviour pattern (persists across scene, but single-scene game so keep simple)
   - `public static GameManager Instance { get; private set; }`
   - `public GameState CurrentState { get; private set; }`
   - `public static event Action<GameState> OnGameStateChanged;`
   - `public void StartGame()` — transition to Playing
   - `public void GameOver()` — transition to GameOver
   - `public void RestartGame()` — reload scene or reset state
   - `Awake()` — singleton setup
3. Create GameManager GameObject in MainScene with the script attached
4. Commit: `[Phase 1] T002: GameManager singleton with state machine`

## Files to Create/Modify

- `Assets/Scripts/Systems/GameState.cs`
- `Assets/Scripts/Systems/GameManager.cs`
- `Assets/Scenes/MainScene.unity` (add GameManager GameObject)

## Acceptance Criteria

- [ ] GameManager.Instance is accessible from any script
- [ ] State transitions fire OnGameStateChanged event
- [ ] StartGame(), GameOver(), RestartGame() work correctly
- [ ] No duplicate GameManagers when scene reloads
