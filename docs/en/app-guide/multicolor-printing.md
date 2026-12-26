# Multi-Color Printing & Material Management (CFS / AMS)

MakerSpell delivers first-class support for multi-color, multi-material extrusion systems including Creality CFS and Snapmaker AMS.

---

## 1. Filament Slot Visualization

The device dashboard and print dialog display every loaded spool:
- **Color Swatches:** Accurate hex color representations for each loaded spool.
- **Material Classification:** Automatically identifies PLA, PETG, ABS, TPU, PA-CF, etc.
- **Empty Slot Detection:** Unloaded bays are greyed out to prevent accidental extrusion commands.

---

## 2. Sliced Model to Physical Slot Mapping

When preparing a multi-material print:
1. The G-code sender analyzes the model's required filaments.
2. It automatically matches each model color to the closest slot on your printer.
3. If a required color is missing from the machine, a visual mapping picker prompts you to remap that color to an existing spool.
4. Once verified, the job initiates with correct toolchange macros.

---

## 3. External Spool Mode

For single-material prints using a generic side-mounted spool holder:
- The system automatically transitions to **"External Spool"** mode.
- Prints proceed without multi-slot checks or unnecessary purge tower overhead.

---

## 4. Automatic Color Detection from Multi-Color `.3mf` Projects

When you open a multi-color `.3mf` project, MakerSpell reads the filament colors stored in the project, so you do not have to assign them by hand:

- **Multi-object assignments:** each object keeps its own filament color, so models built from several colored parts are recognized correctly.
- **Color groups:** objects that share a color group are treated as using the same filament.
- **Painted regions:** colors painted directly onto the surface of a model are preserved as part of the design.

When you slice, each color is separated into its own extruder tool change, so the print head switches filament wherever the model changes color. After slicing, the 3D G-code Preview opens in **Filament** color mode on the very first frame, making it easy to confirm that every color uses the intended filament before you send the job.

---

## 5. Unified Paint V2: Painting Channels, Tools & Shortcuts

Paint V2 brings color painting, support painting, and seam placement into one unified workspace inside the 3D editor.

### Painting channels

Switch between channels from the paint toolbar; each channel keeps its own painted areas independent of the others:

- **Color:** paints filament colors onto the model surface for multi-color printing.
- **Support — Enforcer / Blocker:** marks spots where supports must always be added (**Enforcer**) or must never be placed (**Blocker**).
- **Seam — Enforcer / Blocker:** guides where layer seams start (**Enforcer**) or steers them away from visible faces (**Blocker**).

### The 6 painting tools

1. **Circle brush:** a flat circular brush for clean surface strokes; adjust brush radius with the size slider.
2. **Sphere 3D brush:** paints evenly around curved edges and corners in all directions.
3. **Triangle pick:** clicks an exact individual triangle to fill or color single facets precisely.
4. **Smart Fill:** flood-fills a connected region up to a chosen **crease angle**, so one click stops cleanly at sharp edges.
5. **Gap Fill:** fills tiny unpainted gaps and holes between already painted areas.
6. **Height Range:** paints only within a minimum-to-maximum height band on the model.

### Detail refinement, mirroring and editing controls

- **Auto-Subdivide:** subdivides surface triangles under your brush automatically so detailed strokes stay crisp even on coarse models.
- **X-Symmetry:** mirrors every stroke live across the model's left–right symmetry plane — handy for painting two sides identically.
- **Lazy-Mouse:** smooths shaky hand movements by trailing the brush slightly behind the pointer, producing cleaner long curves.
- **Right-click orbit while painting:** hold the right mouse button and drag to rotate the camera without leaving paint mode; scroll to zoom.
- **Alt-click erase:** hold **Alt** while clicking or dragging to erase paint from the active channel.
- **Undo / Redo / Clear:** step backward or forward through your paint strokes, or use **Clear** to reset the active channel.
