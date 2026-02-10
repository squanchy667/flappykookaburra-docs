# T036: Typography and Colors

| Field | Value |
|-------|-------|
| **Phase** | 6 — UI Premium Polish |
| **Agent Type** | ui-premium-agent |
| **Depends On** | T035 |
| **Blocks** | T037, T039, T040, T041 |
| **Branch** | `feat/T036-typography-and-colors` |
| **Status** | DONE |

## Objective
Establish a cohesive visual identity by importing premium typography and creating a reusable color system as a ScriptableObject. This foundation enables all downstream UI components to inherit consistent styling.

## Context
The title screen, game over sequence, and HUD buttons require unified typography and color theming. By creating a UIColorPalette.cs SO and importing Fredoka One font, we establish a design system that all UI components reference. This eliminates hardcoded colors and fonts, making theme changes trivial.

## Subtasks
1. Import Fredoka One font file to UI/Fonts/
2. Create UIColorPalette.cs with primary, button, and medal (bronze/silver/gold/platinum) color fields
3. Generate DefaultUIColorPalette.asset ScriptableObject instance in Data/UI/
4. Update GameSetup.cs to load and expose the palette in a public static or Inspector-assignable field
5. Document color usage in CLAUDE.md

## Files to Create/Modify
- `UI/Fonts/FredokaOne-Regular.ttf` — Font file
- `Scripts/Data/UIColorPalette.cs` — ScriptableObject class for colors
- `Data/UI/DefaultUIColorPalette.asset` — Instance of UIColorPalette
- `Editor/GameSetup.cs` — Load palette on game setup

## Acceptance Criteria
- [ ] Fredoka One font renders in TextMeshPro dropdown
- [ ] UIColorPalette.cs defines all required colors (primary, button, bronze, silver, gold, platinum)
- [ ] DefaultUIColorPalette.asset exists and is assigned in GameSetup
- [ ] All UI components can query the palette without hardcoding colors
- [ ] Font and colors appear in game at runtime and in editor preview
