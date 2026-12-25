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
