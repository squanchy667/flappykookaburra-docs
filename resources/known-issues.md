# Known Issues

Active bugs, limitations, and workarounds for FlappyKookaburra.

<!-- Entries added by quality gate failures and /sync-docs -->

## Active Issues

- **Editor-only tasks incomplete** — T012 (animations), T015 (obstacle art sprites), T019 (WebGL build) have code infrastructure but require Unity Editor to create binary assets (animation clips, sprite imports, build output). Marked `DONE*`.

- **Bird sprite sizing** — The Kookaburra.png (784×1168px) imports at PPU 100 which makes it ~7.8 world units wide — too large for the game. Needs PPU adjustment in Unity Editor (try PPU 400-600) or scale the prefab transform down.

- **Sprite-sheet animation not wired** — A 5-frame animation sprite sheet (animation.jpg, 832×1248px) exists at `Assets/Sprites/Kookaburra/kookaburra-animation-ref.jpg` but is a JPG (no alpha channel). To use it: (1) recreate as PNG with transparency, (2) slice into 5 frames in Unity Sprite Editor, (3) create sprite-swap animation clips via Animation window. This requires manual Unity Editor work.

- **Pipe/background proportions** — Real art assets (Pipe.png, backgrounds, Ground.png) may need PPU and transform scale adjustments in the Unity Editor to match the game's camera orthographic size (5 units).

## Resolved

### Invisible pipe obstacles
- **Symptom**: Bird flies forever without encountering any obstacles
- **Cause**: Pipe sprite (32×256px at 64ppu = 4 world units) was not scaled to match `ObstaclePair._pipeHeight = 20f`. Pipes were positioned at y=±12, entirely outside the camera's visible range (y=-5 to y=5)
- **Fix**: Scaled pipe transforms to `(3, 5, 1)` in `GameSetup.cs` so sprites cover 20 world units vertically and 1.5 units wide

### No ground/ceiling death boundary
- **Symptom**: Bird can fly above screen or fall below screen without dying
- **Cause**: `PlayerController.Die()` triggers on `OnCollisionEnter2D` but no colliders existed outside the visible screen area
- **Fix**: Added Ground (y=-6) and Ceiling (y=6) GameObjects with `BoxCollider2D` in `GameSetup.cs`

### Missing Unity packages
- **Symptom**: Compile errors on first Editor open
- **Cause**: `manifest.json` missing `com.unity.ugui`, `com.unity.textmeshpro`, `com.unity.test-framework`
- **Fix**: Added packages to manifest manually

### Test assembly can't reference game code
- **Symptom**: Test files can't access `GameManager`, `PlayerController`, etc.
- **Cause**: No explicit game `.asmdef` — tests can't reference implicit `Assembly-CSharp`
- **Fix**: Created `Assets/Scripts/FlappyKookaburra.asmdef` for the game assembly
