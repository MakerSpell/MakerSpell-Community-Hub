# STEP Import, Boolean Operations & Connector Plane Cutting

Real engineering parts rarely start as a printable mesh. They arrive as a STEP file from a CAD program, they need two bodies merged, or they are simply too tall for your build plate. This guide covers the three tools that turn such a part into something your printer can actually handle.

> **In short:** open the STEP file, combine or carve the bodies you need, cut the result to fit your plate with an alignment pin, then slice and send.

---

## 1. Opening STEP / STP Files Directly

You do not need a separate converter. MakerSpell reads STEP and STP files natively and turns them into a ready-to-print model.

### How to open one

1. Choose **Open** (or drag the file onto the window).
2. Select your file. STEP files use `.step` or `.stp`.
3. Wait for the import to finish. A progress indicator appears while the geometry is converted.
4. The converted model appears on the build plate, ready to move, scale, rotate, paint and slice.

### Supported formats

| Format | Extensions | Notes |
| --- | --- | --- |
| 3MF | `.3mf` | Project or model archive, keeps colours and plate layout. |
| STL | `.stl` | Plain mesh, both text and binary. |
| OBJ | `.obj` | Mesh, often with no colour information. |
| STEP | `.step`, `.stp` | Exact CAD geometry, converted to a printable mesh on import. |
| G-code | `.gcode` | Toolpaths only, no model — useful for inspecting a file before printing. |

### What can go wrong

- **Unsupported file type** — the extension is not on the list above. Re-export it from your CAD program in one of the supported formats.
- **Corrupt or truncated file** — the import stops with an error. Check that the file downloads completely, or re-export it from the source program.
- **Empty geometry** — the STEP file contains only sketches, construction planes or annotations, with no solid body. Open it in your CAD tool, make sure a solid body exists, and export again.
- **Very large assemblies** — the import takes longer and uses more memory. Consider exporting only the part you want to print.

> **Tip:** STEP keeps exact curves, so a cylindrical hole stays round after conversion. If a converted part looks faceted, increase the quality setting in the import dialog before confirming.

---

## 2. Boolean Operations: Union, Cut & Intersect

Boolean operations combine two bodies the way you would in any CAD program, but they run on the native kernel inside the app, so even complex shapes finish quickly.

### Before you start

You need **two or more objects** on the plate, overlapping where you want them to interact.

### Union (merge two models into one body)

1. Place the two objects so they overlap.
2. Select both of them on the plate.
3. Right-click and choose **Boolean → Union**.
4. The result is a single solid body that keeps the outside surface of both.

**Use it for:** welding a lettered nameplate onto a base, joining a lid to a hinge, or fixing a model that was exported as several loose shells.

### Cut (carve one part out of another)

1. Place the **tool** object where the material should be removed.
2. Select the **base** object first, then the tool (multi-select).
3. Right-click and choose **Boolean → Cut** (sometimes called *subtract* or *difference*).
4. The tool is removed from the base and disappears from the plate.

**Use it for:** drilling holes, making a slot, hollowing a pocket, or stamping text into a surface.

> **Tip:** If the cut looks wrong, the tool probably is not fully overlapping the base. Move it slightly deeper, then run the operation again.

### Intersect (keep only the shared volume)

1. Overlap the two objects.
2. Select both.
3. Right-click and choose **Boolean → Intersect**.

**Use it for:** trimming a large model to a smaller bounding shape, or finding the exact shared volume between two parts.

### After a boolean

- The result is one object. Undo is your friend if you wanted the originals back.
- Check the result in the Pre-Flight card before slicing; booleans can occasionally produce very thin walls or non-manifold edges.
- Re-paint the colours of the new body if the original objects had different materials.

---

## 3. Connector Plane Cutting (Pin / Dowel)

A model that is taller than your printer cannot be printed in one piece. Plane cutting splits it at a chosen height, and the connector options keep the two halves aligned when you glue them back together.

### How to cut

1. Select the object.
2. Right-click and choose **Plane Cut**.
3. Set the **Z height** where the cut should happen. The preview shows a plane across the model.
4. Choose which half stays: **Keep upper**, **Keep lower**, or **Keep both**.
5. Choose the connector type (see below).
6. Confirm. Both halves are dropped onto the plate automatically, each sitting flat at Z = 0.

### Connector types

| Type | What you get | Best for |
| --- | --- | --- |
| **None** | Two flat faces. | Gluing with a clamp, or parts with a natural flat mating surface. |
| **Pin** | A peg on the lower half and a matching socket in the upper half. | Most parts: it aligns the halves while the glue sets. |
| **Dowel** | A separate cylindrical peg that fits sockets in **both** halves. | Very large parts, or when you want to print the peg in a different material. |

You can set the **connector diameter** and **height**. As a rule of thumb, use at least 3–4 mm for small parts and 6–8 mm for large ones.

### Tips for a strong joint

- Cut through a region with thick, solid walls, not through a thin shell.
- Give the pin at least 0.2 mm of clearance so it slides in; the Tolerance Test calibration print tells you your printer's real clearance.
- Glue both halves, insert the pin, then press them together and hold for the full glue setting time.
- Print the upper half with supports under its socket if the socket is a hole facing down.

---

## 4. Safety Note: Upload Only

Starting a print remotely is only allowed on printers MakerSpell has physically verified. On every other printer the app deliberately locks **Upload & Print** and offers **Upload Only** instead: the file is transferred, and you confirm the job on the printer's own screen after checking the bed.

This matters most for cut and boolean results, because a badly aligned half can drive the nozzle into the plate. If your printer is not on the verified list, expect to walk over and press start yourself. See [G-code transfer & slicing integration](gcode-sending.md) for the verified models and the full explanation.

---

## 5. Recommended Workflow

1. **Open** the STEP file.
2. **Clean up** the model: remove bodies you do not need.
3. **Boolean**: union the parts that belong together, cut the holes you need.
4. **Plane cut** with a **Pin** if the model is too tall.
5. **Slice** and read the Pre-Flight card.
6. **Send** with Upload Only unless your printer is verified.

---

## Related guides

- [Native CAD workspace](native-cad-workspace.md) — the full CAD toolset, including STEP/STL export.
- [G-code transfer & slicing integration](gcode-sending.md) — verified printers and the Upload Only guard.
- [Pre-Flight diagnostics & safety gate](preflight-and-safety-gate.md) — how to read the risk score before sending.
- [Calibration tools](../../guides/calibration-tools.md) — the tolerance test that tells you your pin clearance.
