# Atlas Forge

## Current download: 3.1.0 — Adjustable Tilt

**[Download Atlas Forge 3.1.0 for Windows (ZIP)](https://github.com/tadblair/rpg/releases/download/v3.1.0/AtlasForge-3.1.0-windows-x64.zip)**

[Version 3.1.0 release notes](https://github.com/tadblair/rpg/releases/tag/v3.1.0) · [All releases](https://github.com/tadblair/rpg/releases)

A Windows desktop RPG map editor with configurable grids, layered painting, starter textures, multi-tile objects, image imports, and local project saving.

## Download and run

1. Download the application ZIP above, not GitHub’s automatic Source code archive or Code → Download ZIP.
2. Extract the entire ZIP.
3. Open **AtlasForge-win32-x64/AtlasForge.exe** and keep all accompanying files together.

No developer tools, browser, or server are required. Do not open index.html.

## New in 3.1.0: Adjustable viewing tilt

Choose **Map view → Isometric 2D** above the canvas. Adjust **Viewing tilt** from **15° to 75°** with the slider or degree field. **Reset 2:1 (30°)** restores the original view. Tilt is saved with each map and supports undo/redo. Overhead and angled views edit the same terrain, objects, and footprints.

- Paint terrain and place, select, move, and resize multi-tile objects in either view.
- Ground textures project onto the board; upright sprites stay vertical. Select rendering modes for painted assets and objects.
- Upright sprites sort by ground depth within each layer. Layer order still takes priority.
- PNG export uses the selected view and tilt without editing overlays.

Use artwork drawn for a matching angle: the projection cannot invent unseen building sides. Tilt changes the ground projection; upright sprites retain their artwork and dimensions. It does not rotate a 3D camera or reveal new sides. Complex building overlaps may require split artwork or separate layers.

## Projects and assets

Older maps open automatically with their original 30° tilt. New saves use project format 4 and require **Atlas Forge 3.1.0 or newer**. Use Save as to keep copies for older versions.

Import PNG, JPG, WEBP, or Pixelorama PXO artwork. PXO files require Pixelorama 1.x, RGBA mode, and **Include blended** when saving. Frames become separate assets.

Use **Place object (O)** for full-size artwork across multiple tiles and **Select / move (V)** to edit it. Optional grid snapping, adjustable anchors, and saved footprints are included. Footprints do not implement gameplay collision yet.

The editor includes painting, fill, rectangles, layers, undo/redo, zoom, tile-sheet slicing, and local .atlas project saving. **Save manually; autosave is not implemented.** Gameplay systems are planned for later. The portable Windows x64 build is unsigned.

