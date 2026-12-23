# Mesh Editing Tools

The model editor includes a set of mesh tools that work directly on the model
you have open, without leaving the app. Every tool keeps your original file
untouched: the edited result is loaded as a new object in the scene, so you can
compare it with the original and undo by simply deleting the new one.

## Where to find the tools

- **Right-click menu** on a model in the 3D view: repair, drop to bed, simplify,
  and the full mesh tools window.
- **Editor menu** in the toolbar: the same actions, grouped under the model
  section.
- **Plate toolbar** above the build plate: quick access to repair, simplify and
  the mesh tools window while a model is selected.

The tools act on the selected object. If nothing is selected, the actions are
disabled.

## Simplify

Simplify reduces the number of triangles while keeping the overall shape. It
is useful for very detailed models that make the editor slow or that produce
huge G-code files.

- **Keep detail** controls how much of the original geometry survives. A higher
  value keeps more detail and removes fewer triangles.
- The window shows a live estimate of how many triangles will be removed.
- The bounding box of the model is preserved, so the size does not change.

Use it when a model is far more detailed than your printer can resolve, for
example a scanned sculpture at a 0.2 mm layer height.

## Text emboss

Text emboss raises text on the surface of the model, for name tags, labels and
part numbers.

- **Text**: up to 24 characters. Upper and lower case are both accepted, and
  Turkish letters (ç, ğ, ı, ö, ş, ü) are printed as their closest plain Latin
  form because the built-in font covers the Latin alphabet, digits and a small
  set of punctuation.
- **Character height**: the height of one character in millimetres.
- **Raise**: how far the text stands out from the surface.
- **Face**: choose **Top** to raise the text on the upper face, or **Front** to
  raise it on the front face.

The text is scaled automatically to stay inside the model, so a long label on a
small part becomes smaller rather than sticking out.

## Hollow and drain hole

Hollowing replaces a solid model with a shell, which saves a lot of filament
and printing time on decorative or large parts.

- **Wall thickness**: the thickness of the remaining shell. Very thin models
  are protected automatically: the wall never grows so large that the inside
  collapses.
- **Drain hole**: when greater than zero, a round opening is added at the
  centre of the bottom face so that unused material can drain out and so that
  the trapped air can escape.

The window reports the wall thickness actually used and the estimated material
saving. A hollow model with no drain hole is closed, which is fine for display
parts but not recommended for prints that will be washed or filled with resin.

## Repair, drop to bed and merge

- **Repair mesh** removes broken triangles (zero area, invalid coordinates) and
  recalculates the surface normals. Use it when a downloaded model slices with
  warnings.
- **Drop to bed** moves the model down so that its lowest point touches the
  build plate exactly. This is the quickest way to fix a model that floats
  above the plate or sinks into it.
- **Merge selected** combines several selected objects into one mesh, keeping
  their relative positions. Use it when a multi-part model should be treated as
  a single printable object.

## Hiding objects and per-object settings

The scene tree lists every object on the plate with an eye icon.

- **Hide / show**: click the eye to hide an object in the view. Hidden objects
  are remembered; if every object is hidden, slicing stops with a clear warning
  instead of producing an empty result.
- **Object settings**: select an object and open its settings card to override,
  just for that object:
  - wall loops,
  - infill density,
  - fuzzy skin (off, outer wall, all walls),
  - spiral vase mode.

Per-object settings always win over the global print settings but can never
enable automatic printer start: the hardware safety guard stays active. They
are cleared when you open a different file.

## Cut tool and live preview

When you use the **Cut** tool, a translucent cyan cutting plane moves live with the **Z-height** slider. You can see the exact split position on the model before you apply the cut, so there is no guesswork about where the two halves will be separated.

## Lay on face

The **Lay on face** tool highlights flat candidate faces with clean rounded outlines. Pick the face you want to rest on the build plate from these highlighted candidates to rotate the model into the correct orientation quickly and confidently.

## Seams and window title in G-code Preview

- In the **G-code Preview**, print seams are shown as crisp 3D white beads along the extrusion path, so you can find where each layer starts and inspect your seam settings at a glance.
- On Windows, the title bar displays the filename of the model currently open, so you can always tell which file you are working on.

## Tips

- Apply one tool at a time and check the result in the view before the next one.
- For a hollow print that will be filled later, keep the drain hole open.
- If simplify removes too much, reopen the tool and raise **Keep detail**.
