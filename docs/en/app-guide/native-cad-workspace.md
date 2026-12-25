# Native CAD Workspace (GPU renderer)

The CAD editor in the MakerSpell desktop app can run on a native GPU renderer
instead of the embedded browser. The native renderer draws the model with the
graphics card directly, so large multi-body assemblies stay smooth and use far
less memory than the browser-based workspace.

This guide walks you through the CAD Studio you see on screen: the professional
ribbon, the smart context bar, the full-height browser, the context inspector,
the camera capsule and the history timeline.

## What you get

- Direct GPU drawing (no browser engine, no per-tab memory overhead).
- Multicolor 3MF and STL models open with their original colors and materials.
- A layered CAD Studio layout with a ribbon, a browser dock, a context
  inspector, a floating camera capsule, a smart context bar and a history
  timeline.
- Large, colorful, high-contrast MakerSpell vector icons on every ribbon tool,
  so a command is easy to recognize at a glance.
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

The workspace is built around a 3D scene with translucent, glass-like panels, so
your model is never buried under a grey block. These are the surfaces you will
use:

1. The Pro-CAD ribbon at the top.
2. The smart context bar above the camera capsule.
3. The full-height browser dock on the left.
4. The context inspector on the right.
5. The floating camera and view capsule at the bottom.
6. The history timeline along the bottom edge.
7. The keyboard shortcuts window, on demand.

### 1. The Pro-CAD ribbon (Model and Sketch tabs)

The ribbon is the command centre, and it is laid out as a left-aligned tool
strip: every tool sits inside a labelled group, groups are separated by thin
vertical dividers, and each button carries a large, colorful, high-contrast
MakerSpell vector icon.

The top row keeps the MakerSpell CAD title, **Back to Slicer**, the export menu,
**Undo** and **Redo**, the engine status pill and, while you are sketching, the
degrees-of-freedom badge.

#### The Model tab

The Model tab is where ideas become solids. Its groups, from left to right:

| Group | Tools |
| --- | --- |
| **Sketch** | New Sketch |
| **Create** | Extrude, Revolve, Hole |
| **Modify** | Fillet, Chamfer, Shell, Press Pull |
| **Arrange** | Move / Copy, Pattern, Mirror |
| **Configure** | Params, Config Table |
| **Construct** | Plane, Axis, Point |
| **Export** | Insert, Export CAD |

#### The Sketch tab

The Sketch tab is available while a sketch session is active, and the tab gets a
green highlight so you always know you are drawing rather than shaping a solid.

| Group | Tools |
| --- | --- |
| **Create** | Line, Rectangle, Circle, Arc, X-Line |
| **Modify** | Select, Trim, Break, Offset, Fillet |
| **Pattern** | Mirror, Circular, Rectangular |
| **Constrain** | Dimension, then a two-row constraint matrix: Horizontal/Vertical, Parallel, Perpendicular, Coincident and Tangent in the first row; Equal, Fix, Concentric, Midpoint and Symmetry in the second |
| **Reference** | Project, Inspect |
| **Fixed at the right end of the ribbon** | **Finish Sketch** (green) and **Cancel** |

**What Cancel does:** Cancel Sketch only clears the steps you drew in the
current sketch session. Geometry you confirmed earlier stays exactly as it was;
it never rolls a previous sketch back.

#### The sketch context card

While you sketch, a compact card on the right side of the workspace keeps the
drawing options within reach:

- **Line type:** Normal, Construction or Centerline.
- **Show:** check boxes for Constraints, Dimensions, Points, Snap and
  Construction mode (marked with an X).
- **Actions:** Cancel Sketch, Finish Sketch, Look At and Slice.

#### Slicer toolbars step aside

The floating plate toolbars belong to the slicer, not to CAD. As soon as you
enter CAD mode they hide automatically and give the whole canvas to the model.
Return to the slicer and they come back exactly as you left them.

### 2. The smart context bar

The smart context bar floats just above the camera capsule and changes with what
you select in the scene. It is the fastest way to reach the command you are
about to need:

| What is selected | Shortcuts offered |
| --- | --- |
| Empty canvas | New Sketch, Box, Cylinder, Import STEP |
| Active sketch, nothing selected | Line, Rectangle, Circle, Trim, Look At, Finish Sketch |
| One sketch item | Dimension, Horizontal/Vertical, Trim, Offset, Delete |
| Two sketch items | Parallel, Perpendicular, Coincident, Equal, Tangent, Trim, Offset, Delete |
| A closed profile | Extrude, Revolve, Edit Sketch, Delete |
| A 3D face | New Sketch, Extrude / Press Pull, Offset Plane, Shell |
| A 3D edge | Fillet, Chamfer, Measure |
| One body | Move / Copy, Pattern, Mirror, Shell, Send to Slicer |
| Several bodies | Union, Cut, Intersect, Move / Copy |

Because it follows your selection, you rarely have to hunt through the ribbon:
select the edge you want to soften and Fillet is already waiting for you.

#### Picking faces and edges directly in 3D

In CAD mode, while no sketch is active, you can work straight from the model:

- **Hover first:** move the pointer over a face or an edge and it lights up
  before you click: a translucent blue overlay on faces, a thick bright outline
  on edges, and the cursor turns into a pointer. Nothing is selected yet; the
  preview only shows what a click would pick.
- **Edge snapping follows your zoom:** close to the model you get precise
  picking, and from further away the edges stay easy to hit, so you do not have
  to zoom in for every small edge.
- **Click a face** to select it. The bar switches to the face shortcuts, and
  **New Sketch** starts a sketch directly on that face instead of asking you to
  choose a plane first.
- **Click an edge** to select it. The bar switches to the edge shortcuts, and
  **Fillet**, **Chamfer** and **Measure** open directly on the edges you picked.
- **Hold Shift while clicking** to add more faces or edges to the selection. The
  first click starts the selection; every Shift+click extends it.
- **Click to select, drag to orbit:** a short click selects the face or edge
  under the pointer, while dragging on the model rotates the camera and never
  makes an accidental selection.
- **Clear the highlights:** they disappear when the pointer leaves the scene,
  and you can also clear them by clicking empty space, pressing `Esc`, starting
  a sketch or leaving CAD mode.

Selected faces and edges are highlighted in the scene, so you can check the
selection before you run a command. Tools that accept several edges, such as
Fillet, use every selected edge at once.

Closed profiles work the same way inside a sketch: with the Select tool active,
hovering inside a closed shape highlights the area lightly. Click it and the
whole profile is selected with a strong green highlight; **Extrude** then
applies directly to that selected area.

#### Automatic surface and hole recognition

When you switch from the slicer or the editor into CAD mode, MakerSpell looks at
the model automatically. On STL and 3MF imports this analysis turns a plain mesh
into recognizable surfaces, cylindrical holes and clean edges, so you can edit
it much more like a solid.

A small readiness badge tells you what was found:

| Badge | What it means for you |
| --- | --- |
| **Prismatic** | Flat, machine-like geometry. Almost everything is recognized, so faces, holes and edges are the easiest to edit. |
| **Hybrid** | A mix of flat and curved surfaces. Most of the model can be edited as surfaces, while curved regions stay as they are. |
| **Organic** | A sculpt-like shape. It stays safely in standard mesh editing; nothing is forced and no detail is lost. |

Once surfaces are recognized you can:

- **Select a whole face at once:** clicking anywhere on a smooth surface selects
  the merged face, not one tiny triangle.
- **Read a hole's size:** select the inside of a cylindrical hole and its
  diameter appears as `Ø` followed by the value in millimetres.
- **Resize Hole:** set a new diameter to fit a screw, a shaft or a heat-set
  insert.
- **New Sketch on Face:** start a sketch directly on the recognized face.
- **Offset / Push-Pull:** thicken or move a face in a single step.
- **Fillet / Chamfer:** round or bevel the recognized edges.

Automatic solid-surface analysis switches on by itself as desktop engine updates
roll out. If it is not available for a model, nothing breaks: standard face,
edge and body selection keeps working exactly as before, and you can still edit
the model with the classic tools.

#### Exporting a STEP file

When a part has been recognized, you can share it with other CAD software as an
analytic STEP (AP214) solid:

1. Make sure the part you want is in the scene and selected.
2. In the smart context bar, click **Export STEP**.
3. Pick a location and a name. MakerSpell saves a `.step` file.

What goes into the file:

- Flat faces and cylindrical holes or surfaces become exact analytic faces, so
  the receiving program gets a real solid instead of a triangle cloud.
- Free-form, conical and toroidal surfaces are not converted into analytic STEP
  faces; they keep their mesh shape.
- Open or non-watertight shells may still export, but without a guarantee that
  the result is a closed solid.

When a part cannot be exported, MakerSpell explains why and does not save a
misleading file:

| What you see | What it means | What to do |
| --- | --- | --- |
| "Organic or curved mesh: it cannot be exported as an analytic STEP AP214 solid. Export STL or 3MF instead." | The model is an organic sculpt or a curved mesh. | Export STL or 3MF; both keep the shape as a mesh. |
| "STEP export is not available in this CAD engine build." | Your desktop engine is older and does not include mesh-to-STEP conversion yet. | Update the app, or export STL or 3MF for now. |
| A notice that no mesh is loaded | There is nothing in the scene to export. | Open or create a model first; no file is saved. |

> **Safety note:** exporting a `.step` file only writes a local CAD exchange file
> to your computer. It never starts a print and never changes the safe printer
> workflow described later in this guide.

### 3. The full-height browser dock

On desktop, the browser fills the height between the top ribbon and the bottom
timeline instead of sitting in a corner. It is still a narrow left panel, and you
can collapse it to a small **Browser** capsule whenever you want more room for
the model.

- **Live search at the top:** type a sketch, body or feature name and the tree
  filters as you type. One click on the clear button brings everything back.
- **Document Settings (mm):** the document units, always the first row.
- **Named Views (expandable):** Top, Front, Right and Isometric. Click one and
  the camera turns straight to that view.
- **Origin:** the XY, XZ and YZ base planes.
- **Sketches:** each sketch, with its closed profiles listed underneath.
- **Bodies:** one row per solid, with visibility control and a delete action.
- **Features:** the modelling steps, mirroring the history timeline.

Click a row to select it and highlight it in the scene; click the eye to hide or
show it. The dock remembers its state while the workspace stays open.

### 4. The context inspector on the right

When you start a tool, its options appear in the inspector on the right instead
of covering the model. Depending on the tool you will see:

- A plane picker, sketch text options, hole and offset-plane settings, parameter
  tables or modify options.
- Color-coded cards: cutting and destructive operations are marked red, normal
  operations use the brand accent.
- A **Confirm / Cancel** action bar at the bottom of every card. Confirm (green)
  applies the operation; Cancel (red) closes it and leaves your model untouched.

You can keep rotating and zooming the model while the inspector is open, so you
can always check the result before you confirm.

### 5. The floating camera and view capsule

The capsule gives you one-click navigation:

- **Home** and **Fit** to frame the whole model.
- **Isometric**, **Front**, **Top** and **Right** standard views.
- Display styles: **Shaded + Edges**, **Shaded** and **X-Ray** (a see-through
  wireframe-style view that shows the inner structure).
- **Grid**, the print-bed preview, and **Section** analysis, which cuts the model
  with a plane so you can look inside without hiding bodies.

The active view and style are highlighted, so you always know what you are
looking at.

### 6. The history timeline

Every modelling step becomes a chip on the timeline, in the order you applied
it: sketch, extrude, cut, fillet, plane and so on. Chips are color-coded by
state: active, rolled back, suppressed or cut.

Use the rollback arrows at the left of the bar to step through the history:

- `|<` jumps to the very first step.
- `<` steps back one feature.
- `>` steps forward one feature.
- `>|` returns to the latest state.

Rolling back shows the model exactly as it was at that moment without deleting
anything. Move forward again to bring the later features back, or right-click a
chip to suppress a single step. A glowing marker shows where the rollback cursor
currently sits.

### 7. The keyboard shortcuts window

Press `?` anywhere in the CAD Studio, or use the shortcut button on the ribbon,
and a translucent shortcut reference appears over the scene. Entries are grouped
into **Model**, **Sketch**, **Camera** and **History**, so you can look up the key
for your next step without leaving the workspace or breaking your flow. Close it
and carry on exactly where you left off.

---

## Integrated CAD Mode: top bar, side rail and on-screen flyouts

CAD Mode also lives inside your normal workspace. The segmented workspace
bar at the top switches you between **Slicer** and **CAD Mode** with one tap,
and inside CAD Mode a dark vertical rail holds your tools at the side. Each
tool opens in a flyout panel beside the rail, and flyouts always stay fully
inside the screen, even in small windows and on phones. See
[Integrated CAD Mode: Top Workspace Bar and Side Tool Rail](integrated-cad-workspace-bar.md)
for the step-by-step tour.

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
- **Export STEP:** save a recognized part as an analytic STEP solid for another
  CAD program or a manufacturer. The STEP export subsection above explains what
  is converted and what happens with organic models.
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
| The Sketch tab is missing | No sketch session is active | Start one with **New Sketch**; the tab appears while you draw and closes with **Finish Sketch** |
| The smart context bar offers unexpected tools | The current selection does not match what you want to do | Click empty space to clear the selection, then select the sketch item, profile, face, edge or body you want to work on |
| Clicking a face selects nothing | The click landed on empty space or on the grid | Aim at the shaded surface; the face highlights as soon as it is selected |
| Shift+click replaces the selection | Shift was released before the click | Keep Shift held while you click to add another face or edge |
| Face and edge shortcuts do not appear | A sketch session is active | Finish or cancel the sketch; the 3D selection shortcuts appear in CAD mode only while no sketch is active |
| The model rotates when I try to select | You dragged instead of clicking | Keep the pointer still and click once; a short click selects, a drag orbits the camera |
| The hover preview does not appear | The pointer is over empty space, or a sketch is active | Move the pointer onto a face or edge in CAD mode; inside a sketch, use the Select tool over a closed area |
| Extrude ignores the area I meant | No closed profile was selected | With Select active, click inside the closed shape until it turns green, then run Extrude |
| The readiness badge shows Organic | The model looks sculpted rather than mechanical | That is expected; it stays in standard mesh editing and you can keep selecting faces and edges manually |
| Hole diameter is not shown | The hole was not recognized as cylindrical, or analysis is unavailable for this model | Click the inner wall of the hole directly; standard selection still works |
| Resize Hole is missing | No cylindrical hole is selected | Select the inside of the hole until its diameter appears, then use Resize Hole |
| Export STEP is not offered | No part is selected, or the CAD engine build does not include it | Select a body and retry; if the message says the engine build does not support it, update the app |
| Export STEP warns about an organic or curved mesh | The model is a sculpt or a curved mesh | Export STL or 3MF instead; STEP needs analytic faces |
| The slicer plate toolbars disappeared | You are in CAD mode | They hide on purpose while CAD is open and return when you go back to the slicer |
| The shortcuts window does not open | The CAD window does not have keyboard focus | Click once on the CAD window, then press `?` again |
| A panel is missing | It was collapsed | Press the panel header arrow, or the Browser pill on the left |
| **Send to Slicer** reports an error | The part could not be handed over | Check that your model has at least one body, then retry; the message says which step failed |
| Project settings did not come back | The file was saved as a plain 3MF | Re-export as a hybrid project and reopen the `.ms3mf` file |

## Tips

- Use the native window for large models; it handles millions of triangles with
  much lower memory use.
- Collapse the browser while you rotate the model; the extra space makes a big
  difference on smaller screens.
- Type a name into the browser search instead of scrolling: it filters sketches,
  bodies and features instantly.
- Press `?` whenever you forget a shortcut; the reference covers Model, Sketch,
  Camera and History in one place.
- Select a face before pressing New Sketch: the sketch lands on that face and
  skips the plane picker.
- Hold Shift to collect several edges, then run Fillet once for all of them.
- Press `Esc` to drop a selection and return to the neutral set of shortcuts.
- Watch the pre-highlight before you click: the blue face overlay or the thick
  edge outline shows exactly what will be selected.
- In a sketch, select a closed area and run Extrude in one go instead of drawing
  the profile again.
- The readiness badge is a quick hint: Prismatic models are usually the easiest
  to edit as solids.
- Click once on a smooth area to get the whole merged face; you do not need to
  collect triangles one by one.
- Export STEP for flat faces and cylindrical holes: they arrive in the other
  program as exact analytic surfaces.
- For organic shapes, export STL or 3MF; a STEP solid would misrepresent them.
- Exporting a STEP file is a local file operation: it never starts a print.
- Watch the degrees-of-freedom badge while sketching: zero means your profile is
  fully defined and will not move when you edit it later.
- Use rollback to inspect an earlier state instead of hiding bodies one by one.
- Colors are preserved end to end: viewer → CAD → 3MF export.
- Your existing shortcuts work the same way in both renderers.
