# Camera Controls & Keyboard Shortcuts

Navigating a 3D model should feel the same whether you are preparing a print in
Slicer or building a part in CAD. MakerSpell uses **one shared set of mouse
camera controls** for both modes, and lets you choose a familiar preset or
build your own. Keyboard shortcuts can also be customised across all six
workspace tabs.

This guide covers mouse navigation, camera preferences, the shortcut editor and
the pro CAD keys that save the most time.

## Unified mouse camera controls

The default layout follows **OrcaSlicer** conventions, so if you already use a
desktop slicer you can start immediately. The same bindings work in Slicer and
CAD:

| Mouse action | Default result | Notes |
| --- | --- | --- |
| **Left drag** | Orbit around the model | In Slicer, **Shift + left drag** or **Alt + left drag** starts a marquee selection; while painting, left drag paints instead |
| **Middle drag** | Pan | **Shift + middle drag** orbits |
| **Right drag** | Pan | A quick right-click opens the context menu; while painting, right drag orbits |
| **Mouse wheel** | Zoom in and out | Direction can be reversed in camera preferences |

In CAD, **Shift + left drag** swaps the left-drag action — so with the default
layout it pans instead of orbiting, and with a setup where left drag does
nothing it orbits. This lets you move around the model without changing your
saved preferences.

> **Touch screens:** orbit by dragging with one finger, pan with two fingers,
> and zoom by pinching. Shortcuts pause while you are typing in a text field.

## Choosing a mouse preset

Open the camera section in **Preferences** (Camera & Navigation) and pick the
preset that matches the software you already know:

| Preset | Left drag | Middle drag | Right drag |
| --- | --- | --- | --- |
| **OrcaSlicer Default** | Orbit | Pan | Pan |
| **Fusion 360** | (none) | Pan | Orbit |
| **Blender** | (none) | Orbit | Pan |
| **Custom** | Your own choice | Your own choice | Your own choice |

Changing any of the three drag bindings switches the preset automatically to the
matching built-in preset, or to **Custom** when your combination is unique. Your
choice is saved and applied to both Slicer and CAD immediately.

## Camera behaviour and graphics options

The same preferences page has fine-tuning switches:

- **Orbit sensitivity** — how far the view turns for a given mouse movement. The
  scale runs from **0.2** (slow and precise) to **3.0** (fast), with **1.0** as
  the default. Lower it for detailed inspection, raise it to spin quickly.
- **Zoom to cursor** — zooms toward the point under your mouse pointer instead
  of the centre of the screen. Great for getting close to a tiny feature.
- **Free camera** — lets the orbit move freely around the model rather than
  staying locked to a fixed pivot. Turn it off for predictable turntable-style
  orbiting.
- **Invert zoom** — reverses the scroll-wheel direction if zooming feels
  backwards to you.
- **Orthographic default** — starts the viewport in orthographic (parallel)
  projection instead of perspective. Orthographic is ideal for checking exact
  dimensions and alignment; switch to perspective when you want a natural
  sense of depth.
- **FPS overlay** — shows a small frames-per-second counter in the viewport to
  help diagnose graphics performance.
- **ViewCube** — shows or hides the orientation cube in the corner of the
  viewport. Click its faces, edges and corners to snap to standard views, or
  use the Home button to return to the default three-quarter view.

## Customising keyboard shortcuts

Open the **Keyboard Shortcuts** dialog from the app's shortcut settings. It has
six tabs, one for each part of the workspace:

| Tab | What it controls |
| --- | --- |
| **General** | Window-wide actions such as file, undo/redo and the Command Palette — available anywhere in the window |
| **Preparation** | Move, Rotate, Scale, Lay on Face, Arrange and other plate tools |
| **Paint** | Colour, support and seam painting tools |
| **Object List** | Navigation and actions for the object hierarchy |
| **Preview** | G-code preview and playback controls |
| **CAD** | Sketch, extrude, fillet, selection filters, view and export tools |

### Editing a shortcut

1. Find the action in its tab, or type in the **Search shortcuts** box to filter
   across the list. Use the clear button to reset the search.
2. Press the edit (pencil) icon on the row you want to change. The row changes
   to **"Press a key combination"**.
3. Press the keys you want to assign. Modifiers such as **Ctrl**, **Shift** and
   **Alt** are captured together with the main key.
4. The new binding is saved as soon as the combination is accepted. A changed
   row shows a **Customized** badge.

While the capture prompt is active:

- **Escape** cancels the capture and leaves the old binding unchanged.
- **Backspace** clears the binding, leaving the action **Unassigned**.

### Conflict warning

If the combination you press is already used by another action, the dialog shows
a **Shortcut conflict** message naming the action that currently owns it and
offers two choices:

- **Replace** — takes the combination for the action you are editing and clears
  the previous owner's binding.
- **Cancel** — keeps both bindings as they were and returns to capture.

### Resetting shortcuts

- **Reset to default** (per row) — hover the reset icon on a single row to
  restore just that action's factory binding.
- **Reset All** — restores every shortcut in every tab to the default layout.
- **Close** — dismisses the dialog once you are happy with your changes.

If a search returns nothing, the dialog shows **"No shortcuts match your
search."**

## Pro CAD shortcuts

CAD Mode has a handful of power-user keys that make modeling much faster. They
are part of the **CAD** tab and can be remapped like any other shortcut:

| Shortcut | Action |
| --- | --- |
| **Ctrl + K** | Open or close the **Command Palette** — search any command, tool or shortcut by name |
| **/** | Toggle the Command Palette while the CAD canvas is focused |
| **1** | Selection filter: **All / Auto** — choose whatever is under the pointer |
| **2** | Selection filter: **Body** — select whole solids only |
| **3** | Selection filter: **Face** — select individual faces |
| **4** | Selection filter: **Edge** — select edges and curves |
| **H** | Camera **Home** — return to the default orientation and framing |
| **F** | **Fit** the model to the view |
| **X** | Toggle the **section plane** cut to inspect the inside of a body |

The Command Palette is especially useful: press **Ctrl + K** or **/**, type part
of a command name or a shortcut hint, use the arrow keys to move through the
list and **Enter** to run it. **Esc** closes the palette without running
anything. Selection filters **1–4** are ignored while the Command Palette or an
active tool is open, so you can safely type numbers.

## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| Left drag paints instead of orbiting | You are in a paint tool | Switch back to the select tool, or orbit with right drag while painting |
| Right drag orbits instead of panning | A Fusion 360 or Blender preset is active | Open **Preferences → Camera & Navigation** and pick **OrcaSlicer Default** or **Custom** |
| The camera spins too fast or too slow | Orbit sensitivity is not comfortable for you | Adjust the **Orbit sensitivity** slider between 0.2 and 3.0 |
| Scrolling zooms the wrong way | Zoom direction does not match your habit | Turn on **Invert zoom** |
| A shortcut does not fire | Focus is inside a text field, or the binding is Unassigned | Click the 3D viewport first, then press the key; check the shortcut editor for conflicts or an empty binding |
| My new shortcut is not accepted | Another action already uses it | Choose **Replace** in the conflict dialog, or pick a different combination |
| The view looks flat with no depth | Orthographic projection is active | Turn **Orthographic default** off for perspective, or use the ViewCube to change the viewing angle |
| ViewCube disappeared | It is hidden in graphics options | Turn **ViewCube** back on in camera preferences |
| Frame rate feels low | Complex model or heavy graphics load | Switch on the **FPS overlay** to measure it, and reduce model detail or close other graphics-heavy apps |

## Tips

- Learn one preset well before building a **Custom** layout; most problems are
  simply the wrong preset for your muscle memory.
- Leave **Zoom to cursor** on when inspecting small gaps or hole edges.
- Keep **Orthographic default** on for CAD dimension work and switch it off for
  presentation views.
- Use **1–4** while CAD modeling to lock your clicks to the right level — edges
  and faces become much easier to pick.
- Press **H** when you get lost, **F** to frame the selection, and **Ctrl + K**
  when you forget where a command lives.
