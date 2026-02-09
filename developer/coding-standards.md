# Coding Standards

## File Naming

- Scripts: `PascalCase.cs` (e.g., `PlayerController.cs`, `ObstacleSpawner.cs`)
- ScriptableObjects: `PascalCase.asset` (e.g., `DifficultyConfig.asset`)
- Prefabs: `PascalCase.prefab`
- Scenes: `PascalCase.unity`

## Code Style

- Follow C# conventions: PascalCase for public members, camelCase for private
- Use `[SerializeField]` for inspector-exposed private fields
- Prefix private fields with underscore: `_score`, `_isAlive`
- One class per file, filename matches class name

## Import Conventions

- Group `using` statements: Unity namespaces first, then project namespaces
- Remove unused `using` statements

## Error Handling

- Use `[RequireComponent]` attribute for mandatory component dependencies
- Validate ScriptableObject references in `OnValidate()`
- Log warnings for missing references, don't silently fail

## Testing

- Play mode tests for game mechanics (flap, collision, scoring)
- Edit mode tests for ScriptableObject validation
- Test files in `Assets/Tests/` matching source structure
