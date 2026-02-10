# T037: Medal System

| Field | Value |
|-------|-------|
| **Phase** | 6 — UI Premium Polish |
| **Agent Type** | ui-premium-agent |
| **Depends On** | T036 |
| **Blocks** | T038 |
| **Branch** | `feat/T037-medal-system` |
| **Status** | DONE |

## Objective
Implement a sprite-based score display system and medal achievement system that evaluates final score and displays earned medals with DOTween animation. Medals unlock at configurable thresholds (Bronze 10+, Silver 20+, Gold 30+, Platinum 40+).

## Context
Players need visual feedback for score milestones. The medal system uses MedalConfig.cs SO to define thresholds, allowing designers to tune achievements without code. SpriteScoreDisplay.cs renders individual digit sprites, and MedalDisplay.cs handles the elastic pop animation via DOTween. Both integrate into the game over screen.

## Subtasks
1. Create digit sprite sheet or individual sprites (digit-0.png through digit-9.png) in Sprites/UI/
2. Create medal sprites (medal-bronze.png, medal-silver.png, medal-gold.png, medal-platinum.png)
3. Implement SpriteScoreDisplay.cs: takes score int, renders as individual digit sprites horizontally
4. Create MedalConfig.cs ScriptableObject with threshold and medal sprite fields
5. Implement MedalDisplay.cs: queries MedalConfig, instantiates earned medal, applies elastic pop animation
6. Wire MedalDisplay into GameOverSequence.cs

## Files to Create/Modify
- `Sprites/UI/digit-0.png` through `Sprites/UI/digit-9.png` — Digit sprites
- `Sprites/UI/medal-bronze.png`, `medal-silver.png`, `medal-gold.png`, `medal-platinum.png` — Medal sprites
- `Scripts/UI/SpriteScoreDisplay.cs` — Displays score as digit sprites
- `Scripts/UI/MedalDisplay.cs` — Shows and animates earned medal
- `Scripts/Data/MedalConfig.cs` — ScriptableObject defining thresholds
- `Data/UI/DefaultMedalConfig.asset` — Instance of MedalConfig

## Acceptance Criteria
- [ ] SpriteScoreDisplay correctly renders any score (0–999) using individual sprites
- [ ] MedalConfig.cs has threshold and sprite fields for all 4 medal types
- [ ] MedalDisplay.cs evaluates score and shows correct medal or nothing
- [ ] Medal animates with elastic pop (1.0s OutElastic) on display
- [ ] All sprites are imported and assigned in editor
- [ ] Medals appear correctly in game over screen
