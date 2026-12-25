# 3D Color Cube Puzzle | Unity prototype

A Unity/C# color-placement and pattern-scoring prototype. This repository contains Unity project source, not a standalone browser game. The legacy WebXR, PWA, and HTML Canvas design notes describe intended or earlier approaches; they are not verified releases of the current project.

## Open the project

1. Install Unity Editor **6000.0.74f1** using Unity Hub (the version recorded in [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt)).
2. Clone the repository:

   ```sh
   git clone https://github.com/roshanjagdesh13/3d-cube-puzzle-webxr.git
   cd 3d-cube-puzzle-webxr
   ```

3. Add the cloned folder as a Unity project in Unity Hub. Let Unity resolve the dependencies from [Packages/manifest.json](Packages/manifest.json).
4. Open [Assets/Scenes/MainScene.unity](Assets/Scenes/MainScene.unity) and enter Play mode.

These are source-based setup instructions. A clean Unity import, editor playthrough, player build and XR-device test have not been verified here. No standalone `index.html` is present at the repository root.

## Controls and gameplay implemented in the C# source

| Input | Intended behavior |
| --- | --- |
| Left mouse click | Place a colored box on an empty grid cell or remove an existing box |
| Number keys 1–8 | Select a color |
| R | Toggle rainbow mode |
| C | Clear placed boxes |

The source implements grid snapping, an eight-color palette, score and combo updates, and bonuses for lines of at least three matching colors and matching 2×2 patterns. Its UI is assembled through Unity components.

## Source map

- [SceneSetup.cs](Assets/Scripts/SceneSetup.cs): camera, grid, interface, score and combo display.
- [BoxPlacer.cs](Assets/Scripts/BoxPlacer.cs): grid cell interaction, color selection, pattern scoring and animation.
- [GridBackground.cs](Assets/Scripts/GridBackground.cs): visual grid using line renderers.
- [FPSCounter.cs](Assets/Scripts/FPSCounter.cs): optional frame-rate display component; no measured performance claim.
- [EditorBuildSettings.asset](ProjectSettings/EditorBuildSettings.asset): configured scene.

## Verification and limitations

The project version, package manifest, configured scene and listed C# files have been inspected. Runtime, build, platform compatibility and performance remain unverified. Browser delivery, WebXR/VR/AR packages and device integration, PWA support and procedural audio should not be represented as shipped capabilities.

The [portfolio case study](https://roshanjagdesh.vercel.app/project-3d-cube-puzzle-webxr.html) includes a conceptual CSS illustration rather than a running Unity export. The [previous README](https://github.com/roshanjagdesh13/3d-cube-puzzle-webxr/blob/211eaa62dcf57c839de8c163b390dc8fb1206441/README.md) and remaining planning documents preserve the earlier design ideas for reference.

## License

[MIT](LICENSE).
