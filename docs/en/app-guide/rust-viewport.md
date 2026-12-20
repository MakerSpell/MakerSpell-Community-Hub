# The Rust Viewport: What Changed and What to Expect

MakerSpell's 3D editor now draws models with a native engine (Rust) instead of a web page inside the app. For you the important part is not the technology — it is that the editor behaves the same everywhere, and that when something goes wrong you are told about it instead of staring at a blank screen.

## What you will notice

- **The same editor on phone and computer.** Moving, rotating, scaling, cutting, measuring and arranging models work the same way on Android, Windows and desktop. The tool order follows the familiar desktop slicer layout, so muscle memory from OrcaSlicer carries over.
- **Faster, steadier previews.** The editor re-renders only when something actually changes, and very large windows are capped at a sensible resolution so the app stays responsive.
- **No more phantom toolbar clutter.** Debug-only buttons no longer appear in the released app, and toolbar labels are shown in your language.

## Which platforms are supported?

The native viewport has been verified on **Windows** and **Android**. Other platforms (macOS, Linux, iOS) are planned and will use the same engine; until they are verified, those builds may still open the legacy viewer.

## If the viewport cannot start

On some devices the native engine may fail to load (missing or outdated system components, no usable graphics device, or a version mismatch). In that case MakerSpell does **not** show a blank screen. Instead you see a short notice explaining what happened, with a **"Use legacy viewer"** button that switches you to the previous editor for that session. Nothing is lost: your models, plates and settings are untouched, and you can return to the native viewport by reopening the editor.

A setting from older versions ("use the experimental Rust viewport") is now obsolete. It is ignored: the app always tries the native engine first, and only falls back when the engine genuinely cannot run or when you explicitly choose the legacy viewer from the notice.

## Performance note

On a typical desktop the native editor renders a frame in well under a tenth of a second (about 11 ms at 1414×848 on the reference machine), which is comfortably inside a smooth 30 fps budget. Very dense models (millions of triangles) will still be heavier — that is a property of the model, not of the device.

## Known limitations (being worked on)

- Support and seam painting performed in the new editor is not yet carried into the sliced file. Until that lands, paint supports/seams in the slicer you slice with, or expect them to be regenerated from settings.
- A few arrangement options (auto-rotate while arranging, whole-plate auto-orient modes) are not yet available natively and are reported as unsupported instead of being silently ignored.

---

## Opening files directly in the viewport

### Open a .gcode file without a model

You can inspect a sliced file on its own, with no 3D model loaded:

1. Choose **Open** and select a `.gcode` file (or drag it onto the window).
2. The viewport clears the scene and draws the toolpaths straight from the file.
3. Use the layer slider, the single-layer toggle, and the move scrubber to walk through the print.
4. Switch to the **G-code** tab to read commands next to their line numbers.

This is the fastest way to check a file you downloaded or received from someone else before you send it to a printer.

> **Security tip:** A G-code file is a list of machine commands, not just a picture. Only preview and print files from sources you trust, and read the Pre-Flight and Safety Gate cards before sending.

### Load an .obj file

1. Choose **Open** and pick a `.obj` file.
2. The mesh is loaded as a new object on the plate, and it can be moved, scaled, rotated, and sliced like any other model.

OBJ files carry geometry and often no colour information, so materials are assigned from your own palette after loading.

### Export a real binary STL

1. Select the object (or objects) you want to export.
2. Right-click and choose **Export as one STL** (single merged file) or **Export as STLs** (one file per object).
3. Pick a destination and confirm.

The exported file is a genuine binary STL that other slicers, CAD tools and online services open without complaint. Unit and orientation stay exactly as they are on the plate, so what you see is what you export.
