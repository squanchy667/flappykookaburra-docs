# T013: UI Polish and Styling

| Field | Value |
|-------|-------|
| **Phase** | 3 — Polish |
| **Agent Type** | ui-agent |
| **Depends On** | T009 |
| **Blocks** | — |
| **Branch** | `feat/T013-ui-polish` |
| **Status** | PENDING |

## Objective

Polish the UI with Australian-themed styling, proper fonts, transition animations, and a "New High Score" indicator.

## Context

The basic UI from Phase 2 is functional but plain. This task adds visual polish: themed colors, a nice font, fade transitions between screens, and a celebratory high score indicator.

## Subtasks

1. Choose and import a fun, readable font (Google Fonts — e.g., Fredoka One or similar rounded font):
   - `Assets/UI/Fonts/`
   - Create TextMeshPro font asset
2. Apply Australian-themed color palette:
   - Background: warm outback orange/yellow
   - Text: dark brown (#3E2723)
   - Buttons: eucalyptus green (#4CAF50)
   - Accents: sky blue (#87CEEB)
3. Add UI animations:
   - Main menu title: subtle bounce/scale animation
   - Game over panel: slide in from top or fade in
   - Score text: brief scale punch on increment
4. Add "New High Score!" indicator:
   - Shows on game over panel when high score is beaten
   - Gold color, pulsing animation
5. Add medal/star system (optional but fun):
   - Bronze: 10+ score
   - Silver: 20+ score
   - Gold: 30+ score
6. Style buttons with rounded corners and hover states
7. Commit: `[Phase 3] T013: UI polish with themed styling and animations`

## Files to Create/Modify

- `Assets/UI/Fonts/` (imported font + TMP font asset)
- `Assets/Scripts/UI/UIManager.cs` (animations, high score indicator)
- `Assets/Scripts/UI/ScorePunchEffect.cs` (score scale animation)
- `Assets/Scenes/MainScene.unity` (styled UI elements)

## Acceptance Criteria

- [ ] Custom font applied to all text elements
- [ ] Color scheme matches Australian theme
- [ ] Score text punches on increment
- [ ] Game over panel animates in
- [ ] "New High Score!" shows when applicable
- [ ] Buttons have visual feedback on press
