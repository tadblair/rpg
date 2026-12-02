# Atlas Forge

## Current download: 3.2.1 — Live Rotation Sliders

**[Download Atlas Forge 3.2.1 for Windows (ZIP)](https://github.com/tadblair/rpg/releases/download/v3.2.1/AtlasForge-3.2.1-windows-x64.zip)**

[Version 3.2.1 release notes](https://github.com/tadblair/rpg/releases/tag/v3.2.1) · [All releases](https://github.com/tadblair/rpg/releases)

A Windows desktop RPG map editor with configurable grids, layered painting, starter textures, multi-tile objects, image imports, and local project saving.

## Fixed in 3.2.1

- Tilt and azimuth render continuously while you drag the sliders.
- Releasing a slider keeps your zoom, without an automatic Fit jump. Use **Fit** to fit the whole board again.
- Each slider drag is one undo step; redo restores the selected angle.

Project format remains compatible with 3.2.0.

## Download and run

1. Download the application ZIP above, not GitHub’s automatic Source code archive or Code → Download ZIP.
2. Extract the entire ZIP.
3. Open **AtlasForge-win32-x64/AtlasForge.exe** and keep all accompanying files together.

No developer tools, browser, or server are required. Do not open index.html.

## Azimuth and snapshot view

1. Choose **Map view → Isometric 2D**.
2. Set **Azimuth** from **0° to 359°** and **Viewing tilt** from **15° to 75°**, using the sliders or degree fields. The original view uses azimuth **45°** and tilt **30°**.
3. Click **Snapshot view** to lock both angles, then paint terrain or use **Place object** to add artwork. The map stays editable; snapshot does not flatten it into a background image.
4. Choose **Unlock view** to change the angles again, or **Export PNG** to create a flat image of the chosen view.

Angles and snapshot lock state save with each map and support undo/redo. Overhead and angled views edit the same terrain, objects, and footprints.

- Paint terrain and place, select, move, and resize multi-tile objects in either view.
- Ground textures project onto the board; upright sprites stay vertical. Select rendering modes for painted assets and objects.
- Upright sprites sort by ground depth for the selected azimuth within each layer. Layer order still takes priority.
- PNG export uses the selected view, tilt, and azimuth without editing overlays.

Use artwork drawn for a matching angle. Changing azimuth repositions objects with the terrain, while upright sprites retain their artwork and dimensions. It cannot invent unseen building sides. Complex building overlaps may require split artwork or separate layers.

## Projects and assets

Older maps open automatically, retain their tilt, and receive azimuth 45°. New saves use project format 5 and require **Atlas Forge 3.2.0 or newer**. Use Save as to keep copies for older versions.

Import PNG, JPG, WEBP, or Pixelorama PXO artwork. PXO files require Pixelorama 1.x, RGBA mode, and **Include blended** when saving. Frames become separate assets.

Use **Place object (O)** for full-size artwork across multiple tiles and **Select / move (V)** to edit it. Optional grid snapping, adjustable anchors, and saved footprints are included. Footprints do not implement gameplay collision yet.

The editor includes painting, fill, rectangles, layers, undo/redo, zoom, tile-sheet slicing, and local .atlas project saving. **Save manually; autosave is not implemented.** Gameplay systems are planned for later. The portable Windows x64 build is unsigned.
