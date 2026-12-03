# Atlas Forge

## Current download: 3.3.0 — Perspective View

**[Download Atlas Forge 3.3.0 for Windows (ZIP)](https://github.com/tadblair/rpg/releases/download/v3.3.0/AtlasForge-3.3.0-windows-x64.zip)**

[Version 3.3.0 release notes](https://github.com/tadblair/rpg/releases/tag/v3.3.0) · [All releases](https://github.com/tadblair/rpg/releases)

A Windows desktop RPG map editor with configurable grids, layered painting, starter textures, multi-tile objects, image imports, and local project saving.

## New in 3.3

- **Perspective view** makes the far edge narrower and distant upright sprites smaller.
- Adjust **Perspective strength (1–100%)**, tilt, and azimuth with live previews while dragging.
- Snapshot locks the selected camera settings while the map stays editable.
- Painting, object placement, selection, dragging, and PNG export follow the perspective view.
- Overhead and Isometric 2D remain available.

## Download and run

1. Download the application ZIP above, not GitHub’s automatic Source code archive or Code → Download ZIP.
2. Extract the entire ZIP.
3. Open **AtlasForge-win32-x64/AtlasForge.exe** and keep all accompanying files together.

No developer tools, browser, or server are required. Do not open index.html.

## Perspective, rotation, and snapshot view

1. Choose **Map view → Perspective** for depth foreshortening, or **Isometric 2D** for parallel edges.
2. Set **Azimuth** from **0° to 359°** and **Viewing tilt** from **15° to 75°**. In Perspective, adjust **Perspective strength** from **1–100%**; higher values create stronger depth.
3. Click **Snapshot view** to lock the controls, then paint terrain or use **Place object** to add artwork. The snapshot does not flatten the map.
4. Choose **Unlock view** to adjust the camera again, or **Export PNG** for a flat image of the selected view.

Sliders redraw during dragging. Releasing a slider keeps your zoom; use **Fit** to fit the board again. Each drag is one undo step. Camera settings and snapshot lock state save with each map. All views edit the same terrain, objects, and footprints.

Ground textures and flat objects follow the projected plane. Upright sprites stay vertical and scale with distance in Perspective. They sort by ground depth within each layer; layer order still takes priority. PNG export omits editing overlays.

Use artwork drawn for a matching angle. Changing the camera cannot invent unseen building sides. Complex overlaps may need split artwork or separate layers. Perspective ground rendering requires WebGL support.

## Projects and assets

Older maps open automatically and retain their existing views and angles. New saves use project format 6 and require **Atlas Forge 3.3 or newer**. Use **Save as** to keep copies for older versions.

Import PNG, JPG, WEBP, or Pixelorama PXO artwork. PXO files require Pixelorama 1.x, RGBA mode, and **Include blended** when saving. Frames become separate assets.

Use **Place object (O)** for full-size artwork across multiple tiles and **Select / move (V)** to edit it. Image dimensions do not need to be multiples of the tile size. Optional grid snapping, adjustable anchors, and saved footprints are included. Footprints do not implement gameplay collision yet.

The editor includes painting, fill, rectangles, layers, undo/redo, zoom, tile-sheet slicing, and local .atlas project saving. **Save manually; autosave is not implemented.** Gameplay systems are planned for later. The portable Windows x64 build is unsigned.
