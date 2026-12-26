# Preview Mode: Translucent Inspector & Line Type Legend

After slicing — or when you open a `.gcode` file directly — **Preview** is
where you inspect the finished toolpath before sending it to a printer. In
Preview mode a frosted, translucent inspector dock floats at the left edge of
the 3D view, so the build plate stays visible behind it while you check every
number.

## Opening Preview

1. Slice your model (or open a `.gcode` file).
2. In the top workspace bar, tap **Preview** — the bar reads
   **Preparation | CAD Mode | AI Tools | Preview | Network Printers**.
3. If a model is on the plate but has not been sliced yet, choosing **Preview**
   starts the slice for you first.
4. The 3D plate stays in the middle; the inspector dock opens on the left and
   starts on the **G-code Preview** tab.

> **Tip:** the **Preview** segment is disabled while slicing or loading, and
> stays disabled until there is G-code to show. Slice once, then open Preview.

## The frosted inspector at a glance

The inspector is one rounded glass panel with a soft blur. The 3D build plate
remains visible through it, and it never covers the layer slider on the right
edge. From top to bottom it has three parts:

1. **Pinned active-plate bar** — always visible, even while the tab content
   scrolls.
2. **Two tabs** — **G-code Preview** and **Objects (N)**.
3. **Tab content** — the G-code breakdown or the full object tree.

### Pinned active-plate bar

The top bar of the dock answers "where am I?" at a glance:

| Element | What it shows |
| --- | --- |
| **Plate name** | The active plate, such as `Plate 1` or the real plate name from a `.3mf` project. |
| **Object summary** | The first object on the plate, such as `3DBenchy`, or `3DBenchy +2` when more objects share the plate. |
| **Filament swatches** | Up to four small colour dots for the filaments on that plate. |
| **Telemetry pill** | A compact `time · weight` summary, for example `39m 4s · 10.8g`. |
| **Hide button** | The eye-off icon at the right (tooltip **Collapse**) hides the dock to a compact restore pill. |
Tapping the plate-and-object area switches straight to the **Objects** tab, so
you can jump from print statistics to the plate hierarchy with one click.

## G-code Preview and Objects in one dock

The dock keeps both things you need side by side — without losing either:

- **G-code Preview** (default tab): the print summary, Color Show modes, the
  filament table, the 4-column **Line type** legend (described below), the
  G-code line inspector and the layer / move controls.
- **Objects (N)**: the full object hierarchy for every plate. The badge shows
  the total number of objects. Inside you can search, rename plates, expand an
  object into its parts and modifiers, toggle visibility with the checkbox / eye
  control, and switch an item's filament colour.
- **Switching tabs never reloads or clears the object tree.** Flip to
  **G-code Preview** to read a number, then back to **Objects** to hide or show
  a part — your hierarchy stays exactly as you left it.

## Hiding the panel for an unobstructed 3D view

When you want the whole window for rotating and zooming the model:

1. Tap the **Hide** button (the eye-off icon, tooltip **Collapse**) in the
   pinned plate bar.
2. The full dock disappears and is replaced by a small frosted **restore pill**
   at the same left edge. It keeps the plate name, object summary and the
   `time · weight` telemetry, for example `Plate 1 · 3DBenchy   39m 4s · 10.8g`.
3. Tap the pill — or its right-hand chevron — to bring the full dock back on the
   tab you were using.

The **Objects hierarchy** button in the top bar also drives the dock while you
are in Preview:

| Current state | What the top-bar hierarchy button does |
| --- | --- |
| Dock hidden to the pill | Restores the dock and switches to the **Objects** tab. |
| Dock open on **G-code Preview** | Switches to the **Objects** tab. |
| Dock open on **Objects** | Hides the dock to the pill. |

> **Tip:** hide the dock while you orbit around the print to inspect a seam or
> an overhang; the layer slider on the right edge and the bottom move scrubber
> stay available.

## The 4-column Line type legend

The **G-code Preview** tab includes a compact legend table with four numeric
columns. Every row is one printed line type, with its colour chip, name and a
checkbox to show or hide that line type in the 3D toolpath.

| Column | Meaning |
| --- | --- |
| **Line type** | The name of the extrusion role, for example Outer wall or Sparse infill. |
| **Time** | Print time spent on that line type (for example `1m 20s`). |
| **%** | Share of the total print time (for example `42.0%`). |
| **Length** | Filament length used by that line type (for example `1.00 m`). |
| **Weight** | Filament weight used by that line type (for example `3.01 g`). |

The numbers are right-aligned in fixed columns, so digits line up cleanly as you
scan down the table.

### Line types you can see

Only the line types present in the current G-code are listed. Depending on the
model, profile and features enabled, you may see:

- **Walls:** Outer wall, Inner wall, Overhang wall
- **Infill and surfaces:** Sparse infill, Internal solid infill, Top surface,
  Bottom surface, Gap infill, Ironing
- **Bridges and supports:** Bridge, Internal bridge, Support, Support interface,
  Support transition
- **Plate helpers:** Skirt, Brim, Prime tower
- **Other:** Custom (for any extrusion role not covered above)

### Showing and hiding a line type

- **Uncheck** a row's checkbox to hide that line type in the 3D view — ideal
  for isolating supports, bridges or top surfaces while you inspect the layer
  around them.
- **Check** it again to bring the toolpath back. Visibility toggles are
  independent for every line type and do not change the slice.

- **On narrow windows** (when the panel content is narrower than about 280 px)
  the table collapses gracefully to **Line type · Time · %** only, so rows
  never overflow. Widen the window (or use the desktop/tablet dock) to see the
  **Length** and **Weight** columns as well.
- The per-line-type numbers are calculated from the G-code itself, so the
  four-column breakdown still appears even when no external statistics report
  is available.

## Step by step: reading a sliced print

1. Slice the model and tap **Preview** in the top workspace bar.
2. Read the **pinned plate bar** first: plate name, object summary, filament
   colours and the `time · weight` telemetry pill.
3. In the **Line type** table, compare **%** and **Weight** to see where the
   material and time go.

4. Uncheck a line type such as **Support** to strip it from the 3D view and
   inspect what sits underneath.
5. Tap the **Objects (N)** tab to verify that each part is visible and assigned
   the right filament — or tap the plate chip in the top bar to jump there.
6. Hide the dock with the eye-off button to inspect the model, then tap the
   floating pill to restore it.

## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| The **Preview** tab will not open | The model has not been sliced yet, or a slice/load is still running | Wait for loading to finish, slice the model, or open a `.gcode` file |
| Length and Weight columns are missing | The panel is narrower than about 280 px | Widen the window or use a larger screen |
| A line type I expect is not in the table | That role does not occur in the current G-code | Check the profile and supports/bridges settings, then re-slice |

| The dock disappeared | It was collapsed to the floating restore pill | Tap the pill, or press the top-bar **Objects hierarchy** button |
| Switching tabs seemed to change my object list | The dock switched between **G-code Preview** and **Objects** | Both tabs stay loaded; click the other tab to return |
| Tapping **Objects** hides the dock instead | The top-bar hierarchy button cycles: open Objects → hide → restore | Tap the floating restore pill to bring the dock back |
