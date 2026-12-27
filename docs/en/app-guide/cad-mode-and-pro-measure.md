# CAD Mode & Pro Measurement Guide

MakerSpell's 3D Preparation workspace includes a built-in **CAD Mode** and **Pro Measurement** suite designed for quick, 3D-print-ready part creation and dimensional inspection on both Windows and mobile devices.

## Opening CAD Workspace

1. Open any model (or start on an empty plate) in **Preparation**.
2. Click **CAD Mode** in the editor toolbar to switch into the dedicated CAD workspace (with top Ribbon Bar, collapsible left **Browser** tree, bottom **History** timeline, and **Back to Slicer** switcher).
3. Use the **Model / Sketch / Inspect / Construct** Ribbon tabs to choose a plane (**XY**, **XZ**, **YZ**, or **Pick Face**) or switch display styles (**Shaded + Edges**, **Shaded**, **X-Ray**) from the bottom-center camera bar.

## 2D Sketching & 3D Operations

1. Add 2D profiles using **+ Rect**, **+ Circle**, or **+ Hex**.
2. Use **Offset +1.5** to expand or contract profiles for clearances and lid fits.
3. Enter a distance in **mm** and choose an action:
   - **Extrude**: Creates a new watertight solid body on the plate.
   - **Join**: Merges the extruded shape into the selected model.
   - **Cut**: Carves holes, pockets, or slots out of the selected model.
   - **Revolve**: Spins the profile 360° around the sketch axis.

## Direct Modeling & Print Engineering

- **Push/Pull**: Extends or trims the selected model along its axis by the entered millimeter value.
- **Shell**: Hollows out the selected solid with an even wall thickness for enclosures and boxes.
- **Chamfer**: Bevels top edges for cleaner overhangs and assembly.
- **Pattern 2x2**: Duplicates and merges the part in a grid layout.
- **Tolerance**: Compensates XY dimensions (e.g., `+0.15 mm`) for tight-fitting mechanical prints.
- **Feature Tree**: Displays every applied CAD step on the active body; use **Undo / Redo** anytime to step back or forward.

## Pro CAD Measurement

1. Open **Measure** from the editor toolbar.
2. Hover over the model to see live smart-snap indicators (**Vertex**, **Midpoint**, **Edge**, **Center**, **Face**).
3. Switch between **Standard** (two-point/edge/face/hole-center distance, angle, and 3D ΔX/ΔY/ΔZ guides) and **Wall Thickness** (single-click opposite-wall thickness inspection).
4. Click **Pin** to keep multiple measurements visible on the bed at the same time.
5. Enter a desired value in **Target (mm)** and click **Scale** to proportionally resize the model to match your target dimension.

## Finding your way around: top bar and side rail

CAD Mode sits right inside your normal workspace. The segmented workspace
bar at the top switches between **Slicer** and **CAD Mode**, and a dark
vertical rail at the side holds the CAD tools. Tapping a tool opens its
options in a flyout panel beside the rail, and flyouts always stay fully on
screen. For the step-by-step tour, see
[Integrated CAD Mode: Top Workspace Bar and Side Tool Rail](integrated-cad-workspace-bar.md).

## 3D Viewport Tools: Measure & In-Place Mirror

Two everyday tools sit right in the 3D viewport, so you can check and flip a
part without leaving the plate.

### Measure (always on top)

1. Turn on **Measure** from the viewport toolbar.
2. Click the first point on the model. An endpoint marker appears immediately.
3. Move the pointer across the model. A live preview — a line from the first
   point, endpoint markers and a distance badge — follows your pointer as you
   go, so you can line up the exact spot before you commit.
4. Click the second point to lock the measurement. The distance is shown in
   millimetres.
5. Click **Clear** to remove it, or click another point to replace it. Turning
   **Measure** off clears the line and markers.

The measurement line, markers and distance badge are drawn on an always-on-top
layer above the model, so they never disappear behind the part while you rotate
or zoom to check a dimension. This works on walls, edges, holes and corners.

### In-Place Mirror (X / Y / Z)

Mirror flips the selected model without moving it on the build plate:

1. Select the model on the plate.
2. Right-click it and open **Mirror**, or use the **Mirror** tool in the CAD
   rail, and pick an axis:
   - **X** — Left ↔ Right
   - **Y** — Front ↔ Back
   - **Z** — Top ↔ Bottom
3. The model is reflected across that axis in its exact spot. It does not slide
   sideways or jump to a new position on the plate, so your layout stays as you
   set it.
4. Mirror the same axis again to restore the previous orientation.

> **Tip:** use an X mirror for a left/right pair of brackets, or a Z mirror
> when you need to flip a part so the other face sits on the plate. Because the
> part stays in place, you can compare both orientations without re-centering.

## Upgraded 3D Surface Measure (Surface Picking, Ø & Wall Thickness)

The upgraded **3D Surface Measure** lets you measure directly on the model's surface with smart point snapping:

1. Open **Measure** from the viewport or CAD toolbar.
2. Click directly on the model surface. Smart snapping recognizes three kinds of targets:
   - **Vertices:** exact corner points of the geometry.
   - **Sharp edge midpoints:** snaps to the middle of crisp edges for symmetric measurements.
   - **Cylindrical hole diameters (Ø):** clicking a circular hole wall shows its **Ø diameter** and center position directly — ideal for bolt and pin holes.
3. **Instant opposite-wall thickness readout:** while measuring across a wall or shell, the thickness between the front and back walls appears immediately so you can verify minimum printable wall thickness without switching tools.
4. **ΔX / ΔY / ΔZ + angle HUD:** the on-screen HUD panel shows the component offsets (**ΔX**, **ΔY**, **ΔZ** in mm), total distance, and the **angle** between measurements, updating live as you pick points.

## Native CAD Workspace: Single-Window Experience

On Windows desktop, **Native CAD Workspace** gives you a true single-window CAD experience with no embedded browser frames:

- **One unified native window:** model view, top workspace bar, left tool rail, flyout panels and bottom history strip live together in a single fast native window.
- **Smooth camera & direct editing:** orbit, pan, and zoom stay responsive while running sketch, extrude, cut, revolve, fillet/chamfer, and measure commands.
- **Seamless hand-off back to slicing:** switch back to the Slicer from the top segmented workspace bar whenever your part is ready, keeping your model placement on the build plate.

## Right-Click Quick Actions

Right-click anywhere on the CAD canvas (or long-press on a touch screen) to open the CAD quick-action menu. It only offers CAD commands — you never see slicer plate actions mixed in.

### While no sketch is open

- **New Sketch** — starts a sketch session right away.
- **Add Primitive** — a submenu with **Box**, **Cylinder** and **Sphere**.
- **Model commands** — **Extrude**, **Revolve**, **Fillet**, **Chamfer**, **Shell** and **Offset Plane**. **Fillet**, **Chamfer** and **Shell** stay grey until a body is selected.
- **Boolean** — a submenu with **Union**, **Cut** and **Intersect**.
- **Camera** — a submenu with **Isometric**, **Top**, **Front** and **Right** views.
- **Undo** (`Ctrl+Z`) and **Redo** (`Ctrl+Y`) — grey when there is nothing to undo or redo.
- **Import STEP** and **Export STEP** — at the bottom of the menu.

### While a sketch is open

The menu switches to sketch commands: **Finish Sketch** (green), **Cancel Sketch**, then **Line**, **Rectangle**, **Circle**, **Trim** and **Dimension**. The camera, undo/redo and STEP entries stay available below.

### Right-click in the Browser tree

Right-click a row in the left **Browser** tree (or long-press it) to act on that item directly:

| Row | Actions |
| --- | --- |
| **Sketch** | **Edit Sketch**, **Show** / **Hide**, **Clear** |
| **Body** | **Show** / **Hide**, **Delete** |
| **Feature** | **Hide** (suppresses the step) or **Show** (brings it back) |
| **Contour** | **Delete** |

Double-click a sketch row to jump straight back into that sketch for editing.

## One Unified Look: Slicer and CAD Mode

Slicer and CAD Mode now share a single Midnight & Indigo visual language, so your eyes never have to re-learn the screen when you switch workspaces.

- **Same colours for the same meaning:** indigo marks the active tool and primary actions, green means confirm, red means cut or cancel, amber marks warnings and construction geometry, and blue marks hints such as an under-defined sketch.
- **Same glass panels:** flyouts, inspectors, the Browser dock, the History strip, slice progress, paint and slicer feature panels all use the same translucent panels, borders and spacing.
- **Theme aware:** in the dark theme you get the midnight studio look; in the light theme the same hierarchy stays readable on a bright background.
- **Same icons and sizes:** CAD tools and slicer tools use the same colourful icon family, and every button is at least finger-sized on touch screens.
