# Integrated CAD Mode: Top Workspace Bar and Side Tool Rail

CAD Mode no longer lives in a separate place. It sits right inside your normal
workspace, only a tap away from the slicer. At the top of the screen a
segmented workspace bar switches you between **Slicer** and **CAD Mode**. On
the side, a dark vertical rail holds your CAD tools, and each tool opens in a
small flyout panel right beside the rail — always fully on screen, never
spilling off the edge.

This guide walks you through finding your way around: the top bar, the side
rail, and the flyout panels.

## What you get

- **One-tap switching:** move between slicing and CAD design from the top bar,
  without exporting or re-importing your model.
- **A dark vertical tool rail:** your CAD tools stay in one calm column on the
  side, easy to find with the mouse or a fingertip.
- **Flyouts that stay on screen:** when you open a tool, its panel slides out
  next to the rail and shifts automatically so it always fits inside the
  window — on desktop, tablet and phone alike.
- **Your model stays in view:** with a flyout open you can still rotate and
  zoom the model to judge the result before you confirm.

---

## The top segmented workspace bar

The segmented bar at the top of the workspace is your home switch:

| Segment | What it opens |
| --- | --- |
| **Slicer** | The normal preparation view: build plate, slicing settings and printing tools. |
| **CAD Mode** | The integrated CAD workspace for designing and editing parts. |

1. Open any model in the 3D viewer, or start on an empty plate.
2. Tap **CAD Mode** in the top segmented workspace bar.
3. The CAD workspace appears with your model loaded, ready to edit.
4. Tap **Slicer** whenever you want to go back. Your model, its position and
   your settings come with you — there is nothing to re-import.

> **Tip:** think of the top bar as a light switch between two rooms in the
> same house. The model never moves house; only the tools around it change.

## The dark vertical rail

Inside CAD Mode, a dark vertical rail runs down one side of the screen. Its
tools are collected into six groups, so every command has a home on a short,
scannable list:

| Group | Tools inside the flyout |
| --- | --- |
| **Sketch** | Line, Circle, Rectangle |
| **Create** | Extrude, Revolve, Loft |
| **Modify** | Fillet, Chamfer, Shell, Press Pull, Boolean, Split Body |
| **Arrange** | Move, Copy, Mirror |
| **Construct** | Offset Plane, Axis, Point |
| **Inspect & Convert** | Measure, Section, Send to Slicer |

How the rail works:

- **Group buttons:** tap a group button to open its cascading flyout beside the
  rail. The active group stays highlighted, so you always know where you are.
- **Flyout rows:** the flyout lists each tool in that group with its icon and
  name. Tap a tool to start it; its options open in the side panel while the
  model stays in view.
- **Labels and hints:** on desktop, rest the pointer on a button to see its
  name and shortcut. On touch screens, tap the button once to open its flyout.
- **One group at a time:** opening another group closes the current flyout, so
  the rail never piles panels on top of each other.
- **Scroll for more:** if the window is short, scroll the rail to reach the
  remaining groups.

The rail stays slim on purpose. It takes only a narrow strip at the edge, so
most of the screen belongs to your model. A tap outside the flyout, or `Esc`,
closes it and returns you to the full model view.

See [CAD Mode & Pro Measurement Guide](cad-mode-and-pro-measure.md) for the
sketching and modelling tools themselves, and
[Native CAD Workspace](native-cad-workspace.md) for the full desktop CAD
workspace.

## Floating sub-mode action pills

Just above the model, a compact floating pill keeps the main sub-modes one tap
away. It reads **Model · Sketch · Surface · Sheet Metal · Plastic**, and the
active sub-mode is highlighted.

- **Model** and **Sketch** also line up the ribbon with that tab, so the tools
  you see match the mode you picked.
- Choosing **Sketch** begins a sketch session for you right away.
- **Surface**, **Sheet Metal** and **Plastic** keep the rail and flyouts focused
  on that kind of work.
- The pill stays floating over the viewport, so you can switch sub-modes without
  closing your tool panel or losing your place on the model.

## The bottom History strip

Every modelling step you apply appears as a chip along the bottom **History**
strip, in the order it happened — sketch, extrude, cut, fillet, plane and so
on. The strip is your timeline:

- **Step arrows:** the undo and redo arrows at the left of the strip step back
  and forward through the history, one feature at a time.
- **Feature chips:** each chip names a step. Chips are colour-coded by state
  (active, rolled back or suppressed), and tapping a chip opens that step so
  you can look at or edit it.
- **Rollback, never delete:** stepping back shows the model exactly as it was
  at that moment without removing anything. Step forward again to bring the
  later features back.
- **Model summary:** a small status pill on the right summarises the current
  result (solid count and working tolerance) at a glance.

The History strip stays slim along the bottom edge, so the model keeps most of
the screen while you move between steps.

## Flyout panels that stay on screen

Tapping a tool on the rail opens its options in a flyout panel beside the
rail. Flyouts are built to behave the same way everywhere:

1. **They open next to the rail** and stay attached to it, so you never lose
   track of which tool you opened.
2. **They always fit inside the screen.** If a panel would run off the edge —
  for example near the bottom of a small window or on a phone — it shifts up
  or back automatically and stays fully visible.
3. **They never cover the model completely.** The flyout sits at the edge,
   and the model remains visible behind and beside it.
4. **They close cleanly.** Press the tool button again, choose another tool,
   or close the panel, and you are back to the full model view.

Because flyouts adjust themselves to the window, you never need to resize the
app window just to reach a tool's buttons.

## Step by step: your first tool from the rail

1. Tap **CAD Mode** in the top segmented workspace bar.
2. Tap a tool button on the dark vertical rail, for example the sketch or
   extrude tool you need.
3. The tool's flyout panel opens beside the rail, fully on screen.
4. Use the options in the flyout, and rotate or zoom the model to check the
   result.
5. Confirm the tool from the panel, or close it to leave the model unchanged.
6. Tap **Slicer** in the top bar when your design is ready to slice.

## On tablets and phones

- The top segmented bar still switches between Slicer and CAD Mode with one
  tap, sized for thumbs.
- The dark rail becomes a touch-friendly strip; buttons are large enough to
  tap without zooming in first.
- Flyouts open as compact panels beside the rail and stay inside the screen,
  even in portrait orientation.
- If a flyout ever feels in the way, close it with one tap — the full model
  view returns immediately.

## Hardware safety note

MakerSpell only starts a print automatically on hardware that has been
verified in the field:

- Creality K1 series
- Snapmaker U1
- Creality Hi Combo

For every other printer, MakerSpell stays in **Upload Only** safe mode: the
file is transferred to the printer's storage and you start the print yourself
on the machine. Never expect an unverified printer to start printing on its
own. See [Fast Local Network Printer Discovery](fast-network-discovery.md) for
how printers are found and confirmed before you send a file.

---

## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| I cannot find CAD Mode | You are in the Slicer view | Tap **CAD Mode** in the top segmented workspace bar |
| The side rail is missing | You are back in the Slicer view | Switch to CAD Mode from the top bar; the rail appears there |
| A flyout panel looks cut off at an edge | The window is small or the panel opened near a corner | The panel adjusts itself on the next open; try the tool again, or make the window a little wider |
| Opening a tool closed my previous panel | Only one flyout is open at a time, by design | Finish or close the current tool, then open the next one |
| The model jumped when I switched views | The view made room for the rail and panel | This is expected; your model and settings are unchanged, and you can zoom back in |
| I lost my place after returning to the Slicer | The workspace switched views, not projects | Your model and plate layout are still there; only the tools changed |
| The ribbon changed when I tapped a sub-mode | **Model** and **Sketch** also switch the ribbon tab | That is expected: the pill keeps the ribbon aligned with the sub-mode |
| I stepped back in History and a later step vanished | The model is rolled back in time, not deleted | Use the redo arrow (or step forward) to bring the later features back |
| A History chip is not my latest action | Chips list steps in the order they were applied | Scroll the strip left or right to see older or newer steps |

## Tips

- Use the top bar whenever you are unsure where you are: the highlighted
  segment always shows the current workspace.
- Keep one tool open at a time and confirm it before opening the next; the
  rail swaps panels cleanly for you.
- Rotate the model while a flyout is open to judge the result from a better
  angle before confirming.
- On small screens, close the flyout when you only need to look at the model;
  the rail stays available for the next tool.
- Use the floating pill to jump between Model and Sketch without hunting for the
  ribbon.
- Scroll the History strip to see the whole story of the part; the step arrows
  let you inspect any moment without losing later work.
