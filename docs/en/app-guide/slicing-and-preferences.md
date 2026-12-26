# Slicing Settings & Slicer Preferences

MakerSpell integrates the industry-standard open-source **OrcaSlicer** engine directly into the desktop workspace.

---

## 1. Preset Quality Profiles

Choose from curated quality presets in the right sidebar:
- **Fine Detail (0.12 mm / 0.16 mm):** Ideal for tabletop miniatures and high-tolerance mechanical assemblies.
- **Standard (0.20 mm):** Balanced speed and surface finish for functional prototypes and everyday prints.
- **Draft / Rapid (0.28 mm):** Optimized for high-speed rough drafts and large architectural volumes.

---

## 2. Infill Density & Patterns

- **Density:** Adjust internal structure volume from `10%` to `100%` (`15%` is recommended for general aesthetic prints).
- **Patterns:**
  - **Gyroid:** Excellent omnidirectional strength, non-crossing nozzle path, and low vibration.
  - **Grid / Rectilinear:** Fast, classic patterns with low calculation overhead.
  - **Honeycomb:** Exceptional compressive strength-to-weight ratio.

---

## 3. Support Structures

For steep overhangs exceeding 45°:
- **Tree Supports:** Organic branches that wrap around models, minimize contact scarring, and snap off cleanly.
- **Normal Supports:** Vertical rectilinear scaffolding for wide horizontal overhangs.
- **Build Plate Only:** Prevents supports from standing directly on delicate model details.

---

## 4. Desktop Docked Print Settings (Live Apply)

On desktop, the Print Settings panel opens side-docked next to the model instead
of as a pop-up sheet. In this docked layout **every change applies live** — there
is no Apply button to press:

- Change a value such as layer height, wall count, infill, support or a
  temperature, and the result takes effect straight away in the viewport and the
  weight/slice preview.
- Switching a preset, printer profile or filament, or pressing Reset, is also
  applied immediately, so the next **Slice** always uses exactly what you see.
- The panel header hides the Apply button on purpose in docked mode. The modal
  sheet on small screens still uses an explicit **Apply** button.

> **Tip:** because docked edits apply in real time, you can tweak a setting and
> keep watching the model and filament estimate change beside it. Press Reset to
> return a setting to its default.

## 5. Inline Visual Help Hints: The `(?)` Button

Every parameter label carries a small circular **`(?)`** help icon right beside
it — for example `Layer height (?)`. It explains the setting without changing
anything:

- **On desktop:** hover over the `(?)` to open a help card with a short
  explanation and, where available, a clean diagram of the setting.
- **Click or tap:** opens the same card as a dialog, handy for touch screens or
  when you want to read it comfortably.
- **Many topics covered:** diagrams are available for layer height, line width,
  seam position, wall loops, top/bottom shells, infill, supports, speed,
  acceleration, brim, fuzzy skin, spiral vase mode and more.
- **Close it** with the X, by clicking outside, or by moving the pointer away
  from the hover card.

The hint only guides you — your values stay exactly as you set them until you
change them yourself.

## 6. Role-Based G-code Preview Legend

After slicing, the G-code preview colours every toolpath by its **role**. Next to each role you see how much filament it used and how much time it took, so you can tell instantly where your material is going.

| Role | What it is | Why the number matters |
| --- | --- | --- |
| **Outer wall** | The visible outside surface. | The biggest driver of surface finish and print time. |
| **Inner wall** | Walls just inside the outer one. | Adds strength; a very high share means thick perimeters. |
| **Sparse infill** | Low-density internal lattice. | Usually cheap; raise the density only where strength is needed. |
| **Solid infill** | Fully dense layers near top and bottom surfaces. | Can quietly dominate filament use on flat models. |
| **Bridge** | Lines printed across open air. | Short spans print clean; long spans sag and need support. |
| **Support** | Removable scaffolding under overhangs. | Pure waste after the print ends — reduce angle or use tree supports. |
| **Travel** | Non-printing moves between features. | Long travel times hint at stringing and wasted seconds. |

**How to use it:**

1. Slice your model.
2. Open the G-code preview and read the role table.
3. If **Support** is unexpectedly large, lower the support angle or switch to tree supports.
4. If **Travel** is large, use "Order by layer" or reduce the number of islands on the plate.
5. If **Solid infill** is high, reduce the top/bottom shell layers before lowering overall infill density.

> **Tip:** The same print can be checked for risk before you send it. See [Pre-Flight diagnostics & safety gate](preflight-and-safety-gate.md) for the risk score, the physical safety gate, and the multi-material purge summary.

## 7. Full FDM Parameter Coverage & Midnight / Indigo Themes

### 100% real FDM parameter coverage across four tabs

The Print Settings panel now covers the full set of real FDM slicing parameters — every field maps to an actual slicer setting and affects the generated toolpaths — organized into four clear tabs:

1. **Print tab:** quality (layer heights, line widths), strength (walls, shells, infill), speed, acceleration, cooling, support structures, and surface finishing options.
2. **Filament tab:** nozzle/bed temperatures, flow ratios, retraction and wipe settings, filament diameters, pressure/flow advance behavior, and multi-filament purge/volume values.
3. **Printer tab:** printer limits (max speeds and accelerations), travel and lift behavior, extruder hardware capabilities, nozzle size, and single-extruder multi-material settings.
4. **Plate tab:** build-plate adhesion options (brim types and widths, skirt loops and distances, draft shields and raft settings) along with bed temperature references.

Use the tab bar at the top of the settings panel to move between these four groups. On desktop docked mode, changes still apply live immediately.

### Midnight & Indigo dark/light themes

MakerSpell's appearance preferences include refreshed **Midnight** and **Indigo** theme palettes for both **dark** and **light** modes:

- **Midnight:** deep neutral dark tones for late-night workshop sessions (dark) and crisp, high-contrast slate accents on a light background (light).
- **Indigo:** rich indigo-blue accents and surfaces in dark mode (dark) or soft indigo-tinted highlights on a clean light canvas (light).

To switch themes, open **Settings → Appearance / Theme** (or use the theme button in the workspace header) and pick your preferred palette and light/dark mode. Your choice is saved automatically for future sessions.
