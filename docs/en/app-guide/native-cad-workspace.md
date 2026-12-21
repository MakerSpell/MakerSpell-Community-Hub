# Native CAD Workspace (GPU renderer)

The CAD editor in the MakerSpell desktop app can run on a native GPU renderer
instead of the embedded browser. The native renderer draws the model with the
graphics card directly, so large multi-body assemblies stay smooth and use far
less memory than the browser-based workspace.

This guide walks you through the CAD Studio you see on screen: the ribbon, the
feature tree, the context inspector, the camera capsule and the history
timeline, plus the quick-start strip that greets you on an empty scene.

## What you get

- Direct GPU drawing (no browser engine, no per-tab memory overhead).
- Multicolor 3MF and STL models open with their original colors and materials.
- A layered CAD Studio layout with a ribbon, a feature tree, a context
  inspector, a floating camera capsule and a history timeline.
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

---

## The CAD Studio workspace

The workspace is built from five surfaces. Each one floats over the 3D scene
with a translucent, glass-like panel, so your model is never buried under a grey
block.

### 1. The two-tier ribbon at the top

The ribbon is the command centre and it has two layers:

- **The brand and action row** holds the MakerSpell CAD title, the **Back to
  Slicer** button, the export menu, **Undo** and **Redo**, the engine status
  pill and, while you are sketching, the degrees-of-freedom badge.
- **The tab and tool row** holds the workspace tabs (**Model**, **Sketch** and
  **Inspect**) and the grouped tool buttons underneath them, such as **Create**
  and **Modify** groups with Sketch, Inspect and Measure actions.

A quick tour of the row:

| Element | What it tells you |
| --- | --- |
| **Engine pill** | Which CAD engine is currently driving the workspace and whether it is busy or ready. |
| **Degrees of freedom** | Appears during a sketch session. It counts the directions your sketch can still move; a fully constrained sketch shows zero. |
| **Undo / Redo** | Steps through your command history. The same actions are on the keyboard as Ctrl+Z and Ctrl+Y. |
| **Tabs** | Model for solid tools, Sketch for drawing and constraints, Inspect for reports and measurement. |

Active tools glow with an accent underline. Hover any button to see its label
and shortcut.

### 2. The collapsible Feature Tree on the left

The feature tree lists what your document contains, from top to bottom:

- **Origin** and the base planes, each with its own eye icon.
- **Sketches**, with the number of profiles they currently hold.
- **Bodies**, one row per solid, each with a visibility eye and a delete action.
- **Features**, the count of modelling steps applied so far.

Click a row to select it and highlight it in the scene; click the eye to hide or
show it. Press the collapse arrow in the panel header to shrink the tree to a
single **Browser** pill and give the scene more room. The panel remembers its
state while the workspace stays open.

### 3. The Context Inspector on the right

When you start a tool, its options appear in the inspector on the right instead
of covering the model. Depending on the tool you will see:

- A plane picker, sketch text options, hole and offset-plane settings, parameter
  tables or modify options.
- Colour-coded cards: cutting and destructive operations are marked red, normal
  operations use the brand accent.
- A **Confirm / Cancel** action bar at the bottom of every card. Confirm (green)
  applies the operation; Cancel (red) closes it and leaves your model untouched.

You can keep rotating and zooming the model while the inspector is open, so you
can always check the result before you confirm.

### 4. The floating Camera & View capsule at the bottom

The capsule gives you one-click navigation:

- **Home** and **Fit** to frame the whole model.
- **Isometric**, **Front**, **Top** and **Right** standard views.
- Display styles: **Shaded + Edges**, **Shaded** and **X-Ray** (a see-through
  wireframe-style view that shows the inner structure).
- **Grid**, the print-bed preview, and **Section** analysis, which cuts the model
  with a plane so you can look inside without hiding bodies.

The active view and style are highlighted, so you always know what you are
looking at.

### 5. The History Timeline at the bottom

Every modelling step becomes a chip on the timeline, in the order you applied
it: sketch, extrude, cut, fillet, plane and so on. Chips are colour-coded by
state: active, rolled back, suppressed or cut.

Use the rollback arrows at the left of the bar to step through the history:

- `|<` jumps to the very first step.
- `<` steps back one feature.
- `>` steps forward one feature.
- `>|` returns to the latest state.

Rolling back shows the model exactly as it was at that moment without deleting
anything. Move forward again to bring the later features back, or right-click a
chip to suppress a single step. A glowing marker shows where the rollback
cursor currently sits.

---

## Quick start on an empty scene

The first time you enter CAD mode with nothing in the scene, a **Quick start**
strip appears above the camera capsule. It offers four one-click starting
points:

| Button | What it does |
| --- | --- |
| **Box** | Starts a box primitive with the default size. |
| **Cylinder** | Starts a cylinder primitive. |
| **Sketch** | Opens the sketch plane picker so you can draw a profile. |
| **Import STEP** | Opens a file picker and brings a STEP model in as editable geometry. |

The strip is there to remove the "what do I do first?" moment: pick one, and the
normal tool flow takes over.

It hides itself automatically as soon as the first body, sketch, feature or
layer selection exists, and it never covers the ribbon or the timeline. Press
the **×** on the right of the strip if you prefer a clean scene; the strip stays
dismissed for the rest of that session and appears again the next time you open
the app.

---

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

## Full round trip with `.ms3mf` projects

A MakerSpell hybrid project keeps your CAD design, the printable mesh and your
print settings together in a single `.ms3mf` file, so nothing gets lost between
sessions.

### Saving the project

1. Finish your design and place the part on the build plate.
2. Choose **Export** from the file menu.
3. Keep the hybrid format MakerSpell suggests (or pick plain 3MF if you only
   need the mesh).
4. Name the file and save. It uses the `.ms3mf` extension.

The file now contains the CAD document, an exact geometry copy when available,
the slice settings and the plate layout, including per-plate overrides such as
temperatures, layer height, infill and brim.

### Reopening it

1. Choose **Open** and select the `.ms3mf` file, or pick it from **Recent
   Projects**.
2. The mesh, every plate and the slice settings are restored.
3. If the file carries a CAD document, MakerSpell rebuilds the design in the CAD
   workspace so you can keep editing.

Recent Projects remembers the original `.ms3mf` path, so reopening a project
from the list brings back the hybrid file itself rather than a temporary copy.
If the saved mesh no longer matches the CAD design, MakerSpell warns you and
offers to re-export or to slice the mesh that is already inside the file.

> **Tip:** if you keep modelling after saving, export again. The mesh inside the
> file does not update by itself.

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
- **Export 3MF:** save the project form, which keeps colours and body structure
  together.
- **Export hybrid project:** save the full round-trip form with CAD data and
  slice settings in one `.ms3mf` file.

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

---

## Hardware safety note

MakerSpell only starts a print automatically on hardware that has been verified
in the field:

- Creality K1 series
- Snapmaker U1
- Creality Hi Combo

For every other printer, MakerSpell stays in **Upload Only** safe mode: the
file is transferred to the printer's storage and you start the print yourself on
the machine. This is deliberate. Never expect an unverified printer to start
printing on its own.

## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| CAD Mode opens the in-app workspace | The native library was not found | Reinstall the app, or check that the native CAD component was included in your build |
| The native window does not appear | A window is already open | Close the existing CAD window and try again |
| The window closes immediately | The graphics driver could not create a surface | Update your GPU driver and retry |
| The quick-start strip does not appear | The scene is not empty, or you dismissed it | Clear the bodies and sketches, or reopen the app to bring it back |
| A panel is missing | It was collapsed | Press the panel header arrow, or the Browser pill on the left |
| **Send to Slicer** reports an error | The part could not be handed over | Check that your model has at least one body, then retry; the message says which step failed |
| Project settings did not come back | The file was saved as a plain 3MF | Re-export as a hybrid project and reopen the `.ms3mf` file |

## Tips

- Use the native window for large models; it handles millions of triangles with
  much lower memory use.
- Collapse the feature tree while you rotate the model; the extra space makes a
  big difference on smaller screens.
- Watch the degrees-of-freedom badge while sketching: zero means your profile is
  fully defined and will not move when you edit it later.
- Use rollback to inspect an earlier state instead of hiding bodies one by one.
- Colors are preserved end to end: viewer → CAD → 3MF export.
- Your existing shortcuts work the same way in both renderers.
