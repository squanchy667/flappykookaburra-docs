# Deployment Guide

## Build Targets

| Platform | Build Path | Notes |
|----------|-----------|-------|
| WebGL | `Builds/WebGL/` | Primary for web play |
| Windows | `Builds/Windows/` | Development testing |
| macOS | `Builds/macOS/` | Development testing |

## WebGL Deployment

1. File → Build Settings → WebGL
2. Set compression to Brotli
3. Build to `Builds/WebGL/`
4. Upload to hosting (itch.io, S3, etc.)

## Build Settings

- **Resolution:** 800x600 (16:9 scaled)
- **Compression:** Brotli (WebGL), LZ4 (standalone)
- **Color Space:** Linear
- **Target API:** WebGL 2.0

## Version Management

- Use semantic versioning: `MAJOR.MINOR.PATCH`
- Update in Project Settings → Player → Version
- Tag releases in git: `v1.0.0`
