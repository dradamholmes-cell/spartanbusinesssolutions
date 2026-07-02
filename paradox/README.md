# Paradox

A 3D game built in [Godot 4](https://godotengine.org/) (4.3+, Forward+ renderer).

## Getting started

1. Install Godot 4.3 or later (free, no account required): https://godotengine.org/download
2. Open Godot, choose "Import", and select `paradox/project.godot`.
3. Press F5 (or the Play button) to run the game.

## Current scaffold

- `scenes/main.tscn` — starter level: ground plane, directional light, sky, and the player.
- `scenes/player.tscn` / `scripts/player.gd` — first-person `CharacterBody3D` with WASD movement, mouse look, and jump.
- Controls: **WASD** to move, **mouse** to look, **space** to jump, **Esc** to release the mouse cursor.

This is a starting point, not a finished game — swap the placeholder capsule/box meshes, tune the lighting, and build out real levels and mechanics from here.

## Adding your own assets

- Drop 3D models into `assets/models/` (`.glb`/`.gltf` is the most reliable format for Godot; `.fbx` also imports directly).
- Drop textures into `assets/textures/` and audio into `assets/audio/`.
- Godot auto-detects new files in the FileSystem dock (bottom-left panel) — you may need to click the refresh icon.
- Drag a model from the FileSystem dock into the 3D viewport (or onto a node in the Scene tree) to add it to the world, then position/scale it and save the scene.

## Collaborating

This project lives in git (this repo) rather than a synced cloud drive folder like Google Drive or Dropbox. Godot's scene files (`.tscn`) are plain text, so they diff and merge reasonably well — but two people should still avoid editing the same scene at the same time. Normal git workflow applies: branch, commit, open a PR, merge.
