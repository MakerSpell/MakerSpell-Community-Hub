# Paint & Multi-Material: Color, Support, Seam & Multi-Plate

Paint mode is the fastest way to decide **where colors, supports and seams go**
without changing the model itself. All three painting channels live in one
editor workspace, so you can switch between them without leaving the 3D view.

---

## 1. Opening Paint mode

1. Load a model onto the build plate and open the 3D editor.
2. Select the object you want to paint (painting always belongs to one model).
3. From the editor action list, choose **Color**, **Support** or **Seam** —
   whichever channel you need.
4. The paint toolbar opens over the viewport with the active channel pill
   highlighted. Use the channel switch at the top to jump between **Color**,
   **Support** and **Seam** at any time.

> **Tip:** Each channel keeps its own painted areas. Painting supports never
> overwrites your colors, and painting seams never touches either of them.

---

## 2. The three painting channels

| Channel | Modes | What it controls |
| --- | --- | --- |
| **Color** | Add color | Assigns filament colors to the model surface for multi-color printing. |
| **Support** | **Enforcer** / **Blocker** | Places supports where you mark **Enforcer**, and forbids supports where you mark **Blocker**. |
| **Seam** | **Enforcer** / **Blocker** | Starts layer seams where you mark **Enforcer**, and keeps seams away from visible faces where you mark **Blocker**. |

### Multi-color painting

- Pick a filament from the color swatches in the paint toolbar, then paint.
- After painting, slice the model. Each painted color becomes its own filament
  change, and the **Preview** opens in **Filament** color mode so you can verify
  the assignment before sending.
- Painted colors are saved with the design and reopen with `.3mf` projects.

### Support painting

- Choose **Support** and switch to **Enforcer** to force supports under an
  overhang that auto-support would miss.
- Switch to **Blocker** to keep supports out of a cavity, a bore, or a surface
  you want to stay clean.
- Combine painting with automatic support generation: your painted choices
  win over the automatic result.

### Seam painting

- Choose **Seam** and paint **Enforcer** where you want the layer seam to start
  (for example, the back of a figure).
- Use **Blocker** on visible fronts, faces and curves to push the seam away.
- Toggle the seam display in Preview to confirm the result after slicing.

---

## 3. The painting tools

Every channel shares the same brush tools:

| Tool | Best for |
| --- | --- |
| **Circle brush** | Flat, clean strokes on a face you are looking at straight on. Adjust the size slider to change the brush radius. |
| **Sphere 3D brush** | Wrapping evenly around curved edges, corners and cylindrical parts in every direction. |
| **Triangle pick** | Clicking one exact facet for precise single-triangle painting or clean-up. |
| **Smart Fill** | Flood-filling a connected region in one click; it stops at the **crease angle** you set so it does not spill over sharp edges. |
| **Gap Fill** | Filling tiny unpainted gaps and holes between already-painted areas. |
| **Height Range** | Painting only within a minimum-to-maximum height band, useful for painting a specific Z slice of the model. |

### Refinement and editing controls

- **Auto-Subdivide** splits surface triangles under the brush automatically, so
  detailed strokes stay crisp even on a coarse model.
- **X-Symmetry** mirrors every stroke live across the left–right symmetry plane
  — perfect for painting both sides identically.
- **Lazy-Mouse** smooths shaky strokes by trailing the brush slightly behind the
  pointer, producing cleaner long curves.
- **Right-click orbit** while painting: hold the right mouse button and drag to
  rotate the camera without leaving paint mode; scroll to zoom.
- **Alt-click erase** removes paint from the active channel when you hold
  **Alt** and click or drag.
- **Undo / Redo / Clear** steps through your strokes or resets the active
  channel only.

---

## 4. Multi-plate tips

Working with more than one plate? Keep these habits:

1. **One material per plate.** Group models that use the same filament set on
   the same plate so tool changes and purge waste stay low.
2. **Copy a plate for a variant.** Duplicate a plate, then change its settings
   or painted colors when you need the same layout with a different finish.
3. **Name your plates.** Use names like `PLA body`, `PETG base` or `Gift set`
   so you always know what is loaded where.
4. **Lock finished plates.** Lock a plate you are done with so later edits do
   not change it by accident; unlock when you want to edit again.
5. **Set plate settings first.** Open the gear button in the plate bar to
   choose bed surface, print sequence, layer height, infill, supports and brim
   before painting — then paint with those settings in mind.
6. **Check each plate in Preview.** After slicing, tap each plate in the plate
   bar and confirm the filament swatches, the **Line type** legend and the
   object hierarchy show the colors and parts you expect.
7. **Use the plate bar to switch.** The highlighted plate in the plate bar is
   the active one; everything you paint or change applies only to it.

---

## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| A stroke does nothing | You are painting on the wrong channel or an empty area | Check the active channel pill and try again on the model surface |
| Smart Fill spills over an edge | The crease angle is too high | Lower the crease angle, undo, and fill again |
| Colors and supports interfere | Painted areas look different from the intent | Remember each channel is independent; switch channel and inspect only that layer of paint |
| A second plate changed my first plate | Edits apply to the active plate | Select the plate you want in the plate bar before editing |
| A locked plate will not change | The plate is locked | Unlock it from the plate bar, then edit |
