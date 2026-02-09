# Tech Stack

## Technology Choices

| Technology | Version | Purpose |
|-----------|---------|---------|
| Unity | 2022.3 LTS | Game engine |
| C# | 9.0+ | Game logic |
| ScriptableObjects | (built-in) | Data-driven configuration |
| Unity UI + TextMeshPro | (built-in) | Menus and HUD |
| Rigidbody2D + Collider2D | (built-in) | Physics and collision |
| Unity Animator | (built-in) | Sprite animations |
| Unity Audio | (built-in) | Sound effects and music |

## Rationale

| Decision | Why |
|----------|-----|
| Unity over Godot | Broader ecosystem, better 2D tooling, more deployment targets |
| ScriptableObjects over JSON | Native Unity workflow, inspector-editable, no serialization overhead |
| Object pooling over Instantiate | Critical for smooth 60fps gameplay, avoids GC spikes |
| PlayerPrefs over file I/O | Simple high score persistence, works across all platforms |
| 2D physics over custom | Rigidbody2D provides reliable gravity and collision out of the box |
