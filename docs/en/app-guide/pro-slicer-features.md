# Pro Slicer Features: Surface, Quality and Adhesion Fine-Tuning

The **Pro Slicer Features** panel collects the advanced slicing settings that
usually send you hunting through a desktop slicer's dialog boxes. It lives right
next to your build plate, so you can change how a model is printed, slice it and
see the result without leaving the viewer.

Everything you apply here flows into the next slice and into your hybrid
project file automatically. There is no separate save step to remember.

## Opening the panel

1. Open a model in the 3D viewer so the plate toolbar is visible.
2. Press the **Pro Slicer Features** button on the plate toolbar. It carries a
   small texture icon with an accent colour.
3. The panel opens over the scene, grouped into **Surface & Special Modes**,
   **Quality & Bridging** and **Adhesion & Calibration**.
4. Change what you need, then press **Apply**.

Two helpers sit in the panel:

| Control | What it does |
| --- | --- |
| **Active changes badge** | The number in the corner of the button and panel header counts how many settings currently differ from their defaults. Zero means everything is stock. |
| **Reset to defaults** | Puts every control in the panel back to its default value. Nothing is sliced until you press Apply. |
| **Apply** | Writes the settings into the current project, so the next slice and the next project export both use them. |

> **Tip:** the badge counts *applied* values that differ from defaults, not
> unsaved edits. After you press Apply, a badge of 4 means four settings are
> still customised; press Reset and Apply to return to a clean profile.

### The panel and the Smart Tool Dock

This panel opens in the **Smart Tool Dock**, so it never covers your model.
It can float beside the build plate or dock to the side of the screen while
you keep rotating and zooming the scene. Drag it by its title bar to move it,
or pull it to an edge to dock it. See
[Pro Slicer Smart Tool Dock](smart-tool-dock.md) for how floating and docked
panels work on desktop, tablet and phone.

---

## Surface & Special Modes

These three change the *look and feel* of the printed surface.

### Fuzzy skin (dokulu yüzey)

Fuzzy skin makes the nozzle jitter slightly while it prints a wall, producing a
matte, grainy texture. It is the fastest way to hide layer lines and to give a
part a grippy, fabric-like finish.

- **What you choose:** **None**, **External walls**, **All walls** or **All
  surfaces**.
- **Fuzzy skin thickness:** how far the texture sticks out, 0.05 to 2.0 mm.
- **Fuzzy skin point distance:** how far apart the texture points are, 0.1 to
  5.0 mm. Small values mean a denser, finer grain.

| When to use it | Why |
| --- | --- |
| Tool handles, knobs, grips | Pleasant to hold and less slippery |
| Cosplay props, terrain, planters | Hides layer lines and looks organic |
| A part with a visible seam or blemish | The texture masks small imperfections |

1. Pick **External walls** for a textured outside and a clean inside.
2. Start with a thickness around 0.2 mm and a point distance around 0.8 mm.
3. Slice and preview. Increase the point distance if the print time grows too
   much; decrease it if the texture looks too coarse.

> **Good to know:** fuzzy skin adds a lot of tiny moves, so the print takes
> longer and the file becomes bigger. That is normal. Use **All surfaces** only
> when the whole part should be textured.

### Spiral vase mode

Spiral vase mode prints the outer wall as one continuous spiral, rising layer by
layer with no seam and no retraction. The result is a smooth, watertight-looking
vase or lampshade.

- Use it with a **single wall**, no infill and no top layers.
- The model needs a solid base and an open top; a closed-top part will simply
  print its walls and leave the top open.
- Great for vases, lampshades, pen cups and decorative shells.

1. Turn on **Spiral vase mode**.
2. Set the wall count to one and remove top layers in your usual settings.
3. Slice and check the preview: you should see one unbroken spiral.

> **Tip:** spiral mode is not a repair tool. If the model has overhangs or
> bridges, print it normally instead.

### Iron support interface (destek ütüleme)

When a support touches a visible surface, the underside of your model can come
out rough. **Iron support interface** runs a hot, flat pass over the top of the
support so the part releases smoothly and the supported face looks clean.

- Use it when supports touch a face you will show or assemble.
- It costs a little extra time, only on the support interface.
- It is different from ordinary top-surface ironing: this one polishes the
  support, not your model.

---

## Quality & Bridging

These settings control how material is laid down in the tricky places: bridges,
tiny tops, gaps between walls and seams.

### Thick bridges and bridge density

A bridge is a line printed in mid-air between two supported points. By default
the slicer prints it thin, so long bridges can sag.

- **Thick bridges** gives bridge lines more material and a wider footprint, so
  they anchor to both sides and hold their shape.
- **Bridge density** is the spacing of those lines as a percentage, from 50 to
  150. Higher density means a stronger, heavier bridge; lower density is lighter
  but sags more.

| When to use it | Why |
| --- | --- |
| Long spans, holes, arches | The first layer over empty space stays flat |
| A part with a big top opening | Reduces drooping into the cavity |

> **Tip:** change one of the two at a time. If a bridge still sags, raise the
> density first; if it curls at the edges, lower it and slow the bridge speed
> instead.

### Small area flow compensation

On very small top surfaces the nozzle tends to over-extrude, leaving a blob or a
raised bump. **Small area flow compensation** reduces the flow exactly there,
so tiny features, letters and pins come out crisp.

- Leave it on for most prints; it only acts on small areas.
- Turn it off only if you see gaps in tiny details, which is rare.

### Gap fill target

The slicer fills the thin gaps between walls and infill. This option decides
where that fill happens:

| Option | Behaviour | Pick it when |
| --- | --- | --- |
| **Everywhere** | Fills every gap it finds | Default; strongest parts |
| **Top & bottom** | Fills gaps only on top and bottom surfaces | You want a cleaner outer wall without blobs |
| **Nowhere** | Skips gap filling entirely | You want the cleanest possible surface and can accept small voids |

> **Good to know:** "Nowhere" can leave tiny holes between the wall and infill.
> Use it for cosmetic parts, not for load-bearing ones.

### Wipe on loops

**Wipe on loops** wipes the nozzle along the end of a loop before it lifts, so
the seam has less chance to leave a blob. It is a small, cheap improvement to
outer-wall quality.

- Keep it on unless you are chasing the absolute shortest print time.
- It helps most on round parts, where the seam would otherwise stand out.

### Reduce infill retraction

Retraction pulls the filament back when the nozzle travels. Inside infill this
is often wasted motion, because nobody sees it.

- **Reduce infill retraction** skips those retractions, which shortens the print
  and reduces wear on the extruder.
- It can leave a little stringing *inside* the part. That is invisible in an
  opaque print, but avoid it with transparent filament or when the infill is
  exposed.

---

## Adhesion & Calibration

These settings help the print stay on the plate and the corners stay sharp.

### Draft shield (hava perdesi)

A draft shield prints a tall wall around your part to hold warm air in and keep
cold drafts out. It is the standard remedy for warping filaments.

- **Disabled**, **Enabled** or **Limited**. Limited prints a shorter shield and
  saves material.
- Best for ABS, ASA and other high-shrinkage materials.
- It uses extra filament and time, and the shield must be removed after the
  print.

| When to use it | Why |
| --- | --- |
| ABS/ASA enclosures, large flat parts | Prevents corners lifting |
| A printer in a draughty room | Stabilises the air around the part |
| PLA or PETG | Usually not needed; skip it |

### Raft layers

A raft prints a disposable platform under the part. It is the strongest
adhesion aid, and the messiest to remove.

- Range: 0 to 6 layers. 0 means no raft.
- Use it for small-footprint parts, tall thin models or a worn build plate.
- The bottom of the print will be rough, so keep the raft away from visible
  faces when you can.
- Remove the raft carefully with a scraper after printing.

> **Tip:** try a brim first. A raft is a last resort or a deliberate choice for
> awkward geometry.

### Pressure advance (basınç avansı)

Pressure advance compensates for the elasticity of molten filament: it pushes a
little more when a line starts and a little less when it ends. Calibrated
correctly, it sharpens corners and cleans up seams and start points.

- Turn it on, then enter the value your calibration print suggested, from 0.0
  to 0.5.
- Values that are too high cause gaps and thin corners; too low leaves bulging
  corners.
- The setting only works if your printer firmware understands pressure advance.
  If your machine ignores it, the print is unchanged.
- Run a calibration tower first and change the value in small steps, for
  example 0.01.

| Material / situation | Starting range |
| --- | --- |
| PLA, direct drive | 0.02 – 0.06 |
| PETG | 0.04 – 0.08 |
| ABS/ASA | 0.03 – 0.07 |
| After changing nozzle or filament brand | Recalibrate |

> **Good to know:** this value is printer-specific, not model-specific. Once
> you find a good number for a material, keep it in your notes.

---

## Hardware safety note

MakerSpell only starts a print automatically on hardware that has been verified
in the field:

- Creality K1 series
- Snapmaker U1
- Creality Hi Combo

For every other printer, MakerSpell stays in **Upload Only** safe mode: the file
is transferred to the printer's storage and you start the print yourself on the
machine. Never expect an unverified printer to start printing on its own.

---

## Quick recipes

| Goal | Suggested starting point |
| --- | --- |
| Decorative vase or lamp | Spiral vase mode, one wall, no top layers |
| Grippy tool handle | Fuzzy skin on external walls, 0.2 mm thickness, 0.8 mm point distance |
| Large ABS enclosure | Draft shield enabled, raft 3 layers if the base is small, pressure advance calibrated |
| Miniature with supports | Iron support interface on, thick bridges on, small area flow compensation on |
| Crisp text plaque | Small area flow compensation on, gap fill top & bottom, wipe on loops on |
| Fast draft print | Reduce infill retraction on, gap fill top & bottom, fuzzy skin off |

---

## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| The Pro button is not on the toolbar | The plate toolbar is hidden or the native viewport is closed | Open a model in the viewer and make sure the plate toolbar is visible |
| The badge shows a number after Reset | You have not pressed Apply yet, or other settings outside the panel are customised | Press Apply; the badge counts all active overrides |
| Fuzzy skin makes the print very slow | Thickness and point distance create many tiny moves | Raise the point distance, lower the thickness, or limit it to external walls |
| Spiral vase leaves a hole at the top | The model has top layers or more than one wall | Set one wall and zero top layers, then slice again |
| Bridge still droops | The span is too long for the density | Raise bridge density and lower bridge speed |
| Support surface is still rough | Ironing is off or the support interface is thin | Turn on iron support interface and preview the supported face |
| ABS corners still lift | The draft shield is not enough on its own | Enable the shield, add a brim or raft, and check for cold air |
| Raft is hard to remove | Too many raft layers or too much squish | Reduce raft layers, or switch to a brim |
| Pressure advance made corners worse | The value is outside the useful range for this material | Recalibrate and move in 0.01 steps |

## Tips

- Change one setting at a time and slice between changes; it is much easier to
  tell what helped.
- The active changes badge is your quick health check: zero means a stock
  profile.
- Fuzzy skin and spiral vase mode are cosmetic tools. Do not combine either with
  structural requirements you care about.
- Draft shields and rafts both cost material. Measure how much before a long
  print.
- Pressure advance is worth calibrating once per material and nozzle size; it
  improves every later print.
- Applied settings travel with your `.ms3mf` project, so a reopened project
  slices exactly the way you left it.
