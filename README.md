# Atlas Forge

## Current download: 3.0.0 — Isometric 2D

**[Download Atlas Forge 3.0.0 for Windows (ZIP, 155 MB)](https://github.com/tadblair/rpg/releases/download/v3.0.0/AtlasForge-3.0.0-windows-x64.zip)**

[Version 3.0.0 release notes](https://github.com/tadblair/rpg/releases/tag/v3.0.0) · [All releases](https://github.com/tadblair/rpg/releases)

A Windows desktop RPG map editor with configurable grids, layered painting, starter textures, multi-tile objects, image imports, and local project saving.

## Download and run

1. Download the application ZIP above, not GitHub’s automatic Source code archive or Code → Download ZIP.
2. Extract the entire ZIP.
3. Open **AtlasForge-win32-x64/AtlasForge.exe** and keep all accompanying files together.

No developer tools, browser, or server are required. Do not open index.html.

## New in 3.0.0: Isometric editing

Choose **Map view → Isometric 2D (2:1)** above the canvas. Overhead and angled views edit the same terrain, objects, and footprints.

- Paint terrain and place, select, move, and resize multi-tile objects in either view.
- Ground textures project onto the board; upright sprites stay vertical. Select rendering modes for painted assets and objects.
- Upright sprites sort by ground depth within each layer. Layer order still takes priority.
- PNG export uses the selected view without editing overlays.

Use artwork drawn for a matching angle: the projection cannot invent unseen building sides. This is a fixed 2D view, not a rotatable 3D camera. Complex building overlaps may require split artwork or separate layers.

## Projects and assets

Older maps open automatically. New saves use project format 3 and require **Atlas Forge 3.0.0 or newer**. Use Save as to keep copies for older versions.

Import PNG, JPG, WEBP, or Pixelorama PXO artwork. PXO files require Pixelorama 1.x, RGBA mode, and **Include blended** when saving. Frames become separate assets.

Use **Place object (O)** for full-size artwork across multiple tiles and **Select / move (V)** to edit it. Optional grid snapping, adjustable anchors, and saved footprints are included. Footprints do not implement gameplay collision yet.

The editor includes painting, fill, rectangles, layers, undo/redo, zoom, tile-sheet slicing, and local .atlas project saving. **Save manually; autosave is not implemented.** Gameplay systems are planned for later. The portable Windows x64 build is unsigned.
