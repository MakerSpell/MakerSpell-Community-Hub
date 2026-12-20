# Native CAD Workspace (GPU renderer)

The CAD editor in the MakerSpell desktop app can run on a native GPU renderer
instead of the embedded browser. The native renderer draws the model with the
graphics card directly, so large multi-body assemblies stay smooth and use far
less memory than the browser-based workspace.

## What you get

- Direct GPU drawing (no browser engine, no per-tab memory overhead).
- Multicolor 3MF and STL models open with their original colors and materials.
- The same ribbon, sketch tools and history timeline you already know.
- Files you export keep their color assignments.

## When the native renderer starts

The app checks three things automatically when you press **CAD Mode**:

1. Your platform supports it (Windows, Linux, macOS desktop builds).
2. The native CAD library is present next to the application.
3. You have not switched it off in your preferences.

If all three are true, the native CAD window opens in its own frame. If any of
them fails, MakerSpell quietly opens the familiar in-app CAD workspace instead,
so you never lose access to the editor.

## Opening the native CAD window

1. Open any model in the 3D viewer.
2. Open the object tools grid and tap **CAD Mode**.
3. The native CAD window appears with your model loaded.

Closing that window returns you to the main app. You can reopen it whenever you
like; only one native CAD window can be open at a time.

## Working with colored models

1. Import a 3MF or STL file into the viewer.
2. Enter **CAD Mode**.
3. Use the appearance tools to assign a color to a body.
4. Export with **File → Export 3MF**.

The exported file keeps the colors you assigned, so slicers show the same result
you saw on screen.

## Sending a CAD model straight to the slicer

You no longer have to export a file and re-import it to slice what you just
modeled:

1. Finish your model in **CAD Mode**.
2. Press **Send to Slicer**.
3. MakerSpell hands your part to the slicer in memory and switches back to the
   slicer tab with it ready to slice.

Your part goes through the same 3MF pipeline as an export, so colors and body
structure are preserved. If the slicer cannot be reached, the app falls back to
the classic path and tells you in your own language instead of failing silently.

## Importing and exporting files

The CAD workspace speaks the same file languages as the rest of the app, in
both directions:

- **Import STEP:** open a `.step` or `.stp` file and it arrives as editable CAD
  geometry, not just a frozen mesh. You can keep modelling it with the full
  toolset afterwards.
- **Export STEP:** save your part as STEP when you want to move it to another
  CAD program or send it to a manufacturer. Curves stay exact.
- **Export STL:** save your part as a printable mesh for any slicer, including
  MakerSpell itself.
- **Export 3MF:** save the project form, which keeps colours and body
  structure together.

Every export uses the units and orientation you see on screen, so the file
matches what you modelled.

## Shaping tools: fillet, circular cut and booleans

Beyond creating and transforming bodies, the CAD workspace can finish a part
the way a mechanical design needs:

- **Fillet (rounded edges):** select the edges you want softened and give them a
  radius. Sharp corners become smooth transitions, which removes stress
  concentrations and prints far more cleanly. Heavy fillet work on very detailed
  models is the most demanding operation in the workspace, so give it a moment
  to finish.
- **Circular cut:** cut a round hole, pocket or counterbore straight through a
  body. This is the quick way to make screw holes and shaft clearances without
  drawing a profile first.
- **Boolean union, cut and intersect:** combine two bodies into one, carve one
  out of the other, or keep only the volume they share. Use union for parts that
  belong together, cut for holes and slots, and intersect to trim a model to a
  bounding shape.

Booleans and cuts produce a new single body. If the result is not what you
expected, undo and check that the two bodies actually overlap before trying
again.

See [STEP import, Boolean operations & connector plane cutting](step-import-and-boolean-csg.md)
for the step-by-step walkthrough with pictures-free instructions, including
splitting a too-tall model with an alignment pin.


## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| CAD Mode opens the in-app workspace | The native library was not found | Reinstall the app, or check that the native CAD component was included in your build |
| The native window does not appear | A window is already open | Close the existing CAD window and try again |
| The window closes immediately | The graphics driver could not create a surface | Update your GPU driver and retry |
| **Send to Slicer** reports an error | The part could not be handed over | Check that your model has at least one body, then retry; the message says which step failed |

## Tips

- Use the native window for large models; it handles millions of triangles with
  much lower memory use.
- Colors are preserved end to end: viewer → CAD → 3MF export.
- Your existing shortcuts work the same way in both renderers.
