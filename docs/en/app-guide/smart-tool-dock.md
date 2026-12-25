# Pro Slicer Smart Tool Dock: Floating and Docked Tool Panels

Editing a 3D model used to mean a trade-off: open a tool panel and it covered
the very part of the model you were trying to look at. The **Smart Tool Dock**
removes that trade-off. Tool inspector panels now float beside your model or
dock neatly to the edge of the screen, so the model always stays in view while
you work. Nothing hides behind a panel, and you can keep rotating and zooming
the scene with a panel open.

This guide is about the dock itself: how panels float, how they dock, and how
to move between the two on desktop, tablet and phone.

## What you get

- **Zero-occlusion editing:** panels step aside instead of covering your model.
  The build plate and the part you selected stay visible at all times.
- **Floating panels:** a panel can hover over the edge of the 3D view, like a
  small sticky note you can slide to a comfortable spot.
- **Docked panels:** a panel can lock to the left or right edge of the screen,
  where it stays put while you work.
- **Live scene underneath:** you can orbit, zoom and change your selection
  while a panel is open, so you can check the result before you apply it.
- **Small screens included:** on tablets and phones the same panels collapse
  to the edge and expand on tap, instead of taking over the whole screen.

## Floating or docked: which one when?

| Style | How it behaves | Pick it when |
| --- | --- | --- |
| **Floating** | The panel hovers near where you opened it and can be dragged to a new spot. Only the panel itself covers a small corner of the view. | You want to glance at one tool and then get back to the model quickly. |
| **Docked** | The panel locks to the screen edge and stays there. The 3D view shrinks slightly to make room, so nothing is hidden. | You are using a tool for a while, for example adjusting settings step by step. |

> **Tip:** if you are only checking one value, leave the panel floating. If
> you are working through a longer set of options, dock it so it stops moving
> around while you work.

---

## Opening a panel in the dock

1. Open a model in the 3D viewer so the plate toolbar is visible.
2. Tap the tool you need — for example **Move**, **Rotate**, **Scale**, or the
   **Pro Slicer Features** button.
3. The tool panel opens in the Smart Tool Dock. On a wide desktop screen it
   opens docked to the side; on a small screen it opens floating near the edge
   so your model keeps most of the screen.
4. Change what you need, then confirm with the panel's own button, such as
   **Apply** or **OK**.

The dock remembers where you left each panel while the project stays open.
Close a panel and reopen it later, and it returns to the same place.

See [Pro Slicer Features: Surface, Quality and Adhesion](pro-slicer-features.md)
for the settings panel itself, and [3D Model Viewer, Plate Layout & Color Painting](model-viewer.md)
for the move, rotate and scale tools.

## Moving a floating panel

1. With a floating panel open, press and hold its title bar.
2. Drag it to a new spot along the edge of the 3D view.
3. Let go. The panel stays where you dropped it.

A floating panel always stays fully inside the screen. Drag it toward a
corner and it stops at the edge instead of sliding off, so a panel can never
get lost off-screen.

## Docking and undocking a panel

**To dock a panel:**

1. Drag the floating panel toward the left or right edge of the screen.
2. When a docking outline appears at the edge, let go.
3. The panel locks to that edge and the 3D view makes room for it.

**To undock a panel:**

1. Press and hold the docked panel's title bar.
2. Drag it away from the edge, back into the 3D view.
3. Let go. The panel is floating again, wherever you dropped it.

> **Good to know:** docking never changes your model or your settings. It only
> changes where the panel sits. The same tool works exactly the same way,
> floating or docked.

## Working with a panel open

- **Rotate and zoom freely:** while a panel is open you can still drag to
  orbit the model, scroll or pinch to zoom, and pan how you like.
- **Selection stays live:** click another part of the model and the panel
  follows your new selection, instead of staying stuck on the old one.
- **Panels step aside, they do not cover:** if you drag the model behind a
  floating panel, simply slide the panel a little further to the edge — there
  is always room, because the dock keeps panels at the edges.
- **One tool at a time:** opening a second tool panel replaces the first one
  in the dock, so the dock never stacks panels on top of each other. Confirm
  or close the current panel before opening the next one.

## On tablets and phones

The dock works the same way, sized for touch:

- Panels open as compact floating cards near the screen edge.
- Drag a card by its title bar with one finger, just like on desktop.
- Drag a card to an edge to dock it; the 3D view keeps the remaining space.
- Expand a collapsed panel by tapping its title, and tuck it away again with
  the same tap when you need the full view back.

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
how printers are found and confirmed.

---

## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| A panel covers part of my model | The panel is floating over the middle of the view | Drag it by its title bar toward an edge, or dock it so the view makes room |
| The panel will not dock | It was not dragged far enough to the edge | Drag it fully to the left or right edge until the docking outline appears, then let go |
| A docked panel disappeared | It was collapsed, not closed | Tap its title tab at the screen edge to bring it back |
| A panel followed me to a new selection | This is normal: the dock tracks what you select | Click the part you want to work on, or close the panel when you are done |
| Opening another tool closed the first panel | Only one tool panel lives in the dock at a time | Confirm or close the current panel first, then open the next tool |
| The panel is small on my phone | Space-saving layout for small screens | Drag it to an edge to dock it, or tap its title to expand it |

## Tips

- Dock panels you will use repeatedly, and leave one-off checks floating.
- Keep the panel near the part you are editing, then slide it along the edge
  as you move around the model.
- Rotate the model with a panel open to compare the result from several
  angles before you press **Apply**.
- On a phone, collapse panels when you only need to look at the model; the
  full 3D view comes straight back.
