# T019: WebGL Build and Deployment

| Field | Value |
|-------|-------|
| **Phase** | 4 — Production |
| **Agent Type** | devops-agent |
| **Depends On** | T016, T017, T018 |
| **Blocks** | — |
| **Branch** | `feat/T019-webgl-build-and-deploy` |
| **Status** | PENDING |

## Objective

Create a production WebGL build and deploy to a web host (itch.io or S3) for browser-based play.

## Context

The primary distribution target is WebGL — players access the game via a URL in their browser. This task produces the final build and deploys it.

## Subtasks

1. Configure WebGL build settings:
   - Player Settings → WebGL:
     - Product Name: "FlappyKookaburra"
     - Resolution: 540x960 (portrait, half-HD for performance)
     - Compression: Brotli
     - Memory size: 256MB
     - Exception support: None (release build)
   - Decompression fallback: enabled
2. Create WebGL build:
   - File → Build Settings → WebGL → Build
   - Output to `Builds/WebGL/`
3. Test locally:
   - Serve with `python3 -m http.server` or Unity's local server
   - Verify in Chrome and Firefox
   - Check: touch input works on mobile browsers
4. Deploy to itch.io (or S3):
   - Create itch.io page for FlappyKookaburra
   - Upload WebGL build as ZIP
   - Configure embed dimensions (540x960)
   - Alternatively: upload to S3 + CloudFront
5. Create `index.html` template override if needed (custom loading screen)
6. Commit: `[Phase 4] T019: WebGL build and deployment`

## Files to Create/Modify

- `Builds/WebGL/` (build output)
- `ProjectSettings/ProjectSettings.asset` (WebGL settings)
- `Assets/WebGLTemplates/` (optional custom template)

## Acceptance Criteria

- [ ] WebGL build completes without errors
- [ ] Game plays correctly in Chrome
- [ ] Game plays correctly in Firefox
- [ ] Touch input works on mobile browsers
- [ ] Build size under 20MB compressed
- [ ] Game deployed and accessible via URL
