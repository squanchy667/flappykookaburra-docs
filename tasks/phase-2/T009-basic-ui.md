# T009: Basic UI (Menu, HUD, Game Over)

| Field | Value |
|-------|-------|
| **Phase** | 2 — Core Gameplay |
| **Agent Type** | ui-agent |
| **Depends On** | T002, T007 |
| **Blocks** | T013 |
| **Branch** | `feat/T009-basic-ui` |
| **Status** | PENDING |

## Objective

Implement the three UI screens: main menu, in-game HUD (score display), and game over overlay with score summary and restart button.

## Context

UI ties the game loop together. The player sees the menu, taps to start, sees their score during play, and gets a summary with restart option on death.

## Subtasks

1. Create `Assets/Scripts/UI/UIManager.cs`:
   - `[SerializeField] GameObject mainMenuPanel`
   - `[SerializeField] GameObject hudPanel`
   - `[SerializeField] GameObject gameOverPanel`
   - `[SerializeField] TMP_Text scoreText` (HUD)
   - `[SerializeField] TMP_Text finalScoreText` (game over)
   - `[SerializeField] TMP_Text highScoreText` (game over)
   - `[SerializeField] Button restartButton`
   - `[SerializeField] Button startButton`
   - Listen to `GameManager.OnGameStateChanged`:
     - Menu: show mainMenuPanel, hide others
     - Playing: show hudPanel, hide others
     - GameOver: show gameOverPanel, hide others
   - Listen to `ScoreManager.OnScoreChanged`: update scoreText
   - On game over: populate finalScoreText and highScoreText
   - Wire buttons: startButton → `GameManager.Instance.StartGame()`, restartButton → `GameManager.Instance.RestartGame()`
2. Create UI Canvas in MainScene:
   - Canvas (Screen Space - Overlay)
   - Main Menu Panel: title "FlappyKookaburra", "Tap to Start" text, start button
   - HUD Panel: score text (large, center-top)
   - Game Over Panel: "Game Over" title, final score, high score, restart button
3. Style with TextMeshPro (basic — polish in Phase 3)
4. Add UIManager to MainScene and wire references
5. Commit: `[Phase 2] T009: Basic UI with menu, HUD, and game over screens`

## Files to Create/Modify

- `Assets/Scripts/UI/UIManager.cs`
- `Assets/Scenes/MainScene.unity` (Canvas, panels, text, buttons)

## Acceptance Criteria

- [ ] Main menu shows on launch with start button
- [ ] HUD shows current score during gameplay
- [ ] Game over shows final score and high score
- [ ] Restart button returns to main menu or restarts game
- [ ] UI panels transition correctly with game state changes
- [ ] Score display updates in real-time
