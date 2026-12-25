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

Inside CAD Mode, a dark vertical rail runs down one side of the screen. Every
CAD tool has its own button on the rail:

- **Tool buttons:** tap a button to open that tool's panel. The active tool
  stays highlighted, so you always know what is open.
- **Labels and hints:** on desktop, rest the pointer on a button to see its
  name. On touch screens, tap the button once to open its panel.
- **One panel at a time:** opening another tool closes the current flyout, so
  the rail never piles panels on top of each other.

The rail stays slim on purpose. It takes only a narrow strip at the edge, so
most of the screen belongs to your model.

See [CAD Mode & Pro Measurement Guide](cad-mode-and-pro-measure.md) for the
sketching and modelling tools themselves, and
[Native CAD Workspace](native-cad-workspace.md) for the full desktop CAD
workspace.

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

## Tips

- Use the top bar whenever you are unsure where you are: the highlighted
  segment always shows the current workspace.
- Keep one tool open at a time and confirm it before opening the next; the
  rail swaps panels cleanly for you.
- Rotate the model while a flyout is open to judge the result from a better
  angle before confirming.
- On small screens, close the flyout when you only need to look at the model;
  the rail stays available for the next tool.
