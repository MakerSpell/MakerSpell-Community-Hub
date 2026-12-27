# Built-in Calibration Tools: Six Prints That Tune Your Printer

Every filament spool behaves a little differently, and every hotend wears in over time. The six built-in calibration prints let you measure how *your* machine prints with *your* material, and then change one setting at a time until the result looks right.

All six are generated inside MakerSpell as clean, printable models with sensible starting settings attached, so you do not need to download test files from anywhere.

---

## Opening the Calibration window

1. Open a model in the 3D editor (or start with an empty plate).
2. **Right-click** anywhere on the build plate or on the model.
3. Choose **Calibration** from the context menu.
4. Pick one of the six tools, review the parameters, and press **Add to scene**.
5. The calibration model appears on the plate with a "calibration" prefix in its name, and the recommended slicer settings are applied for you.
6. Slice and print it, then read the result using the sections below.

> **Tip:** Print calibrations one at a time on a clean plate. Two test objects on the same plate can hide each other's symptoms.

**Before you start:** dry your filament, level the bed, and use the material profile you actually plan to print with. A calibration done with wet filament will tune your settings to the wrong behaviour.

---

## 1. Temperature Tower

**What it answers:** *At which nozzle temperature does this filament print best?*

The tower is a stack of small sections, each printed at a different temperature, ramping down from **220 °C to 190 °C**. Because every section uses the same everything else, the differences you see come from temperature alone.

**How to read it:**

- Look for the section with the smoothest walls, the cleanest bridging, and the sharpest overhang edges.
- **Too hot:** glossy, droopy overhangs, stringing between sections, and a rough, "gooey" surface.
- **Too cold:** matte and pale layers, weak layer bonding, and easy peeling between layers.
- Snap the tower at the weakest point if you want to test layer adhesion with your fingers.

**What to do next:** set your nozzle temperature to the winning section's value, then move on to the flow rate test.

---

## 2. Flow Rate (Pass 1 and Pass 2)

**What it answers:** *Am I extruding exactly as much plastic as the slicer thinks?*

- **Pass 1** prints a set of flat walls at several flow multipliers. You compare them by eye and by touch.
- **Pass 2** refines the winner from pass 1 with a narrower set of multipliers, so you can land on the exact value.

**How to read it:**

- Look at the top surface of each wall under a light. Gaps, "combing" lines, or a see-through surface mean **under-extrusion**.
- Bulging corners, raised ridges, or a rough, over-filled top mean **over-extrusion**.
- Choose the wall that is the most even and the most solid.

**What to do next:** enter the chosen multiplier as the flow ratio in your material profile, then re-run pass 2 to confirm.

---

## 3. Pressure Advance

**What it answers:** *How much should the printer compensate for the pressure built up inside the nozzle?*

The tower changes pressure advance per section. The right value is what makes corners sharp instead of rounded or bulging.

**How to read it:**

- **Too low:** corners bulge outward, and the start of each line is fatter than the end.
- **Too high:** corners are hollow or rounded inward, and lines thin out or stop before the corner.
- **Just right:** the wall keeps an even thickness and the corner is a crisp edge.

**What to do next:** enter the value in your printer's pressure advance setting (both Klipper and Marlin style firmwares accept a decimal value). Re-print the tower to confirm.

---

## 4. Retraction Test

**What it answers:** *How do I stop stringing and oozing between parts?*

The model is a set of separated pillars, so every hop between them is a travel move that either pulls a string or does not.

**How to read it:**

- Look at the fine hairs between the pillars. None, or a few that brush away easily, is the goal.
- **Too little retraction:** thick webs and blobs on the pillar sides.
- **Too much retraction:** the filament is ground or chewed flat, and the print under-extrudes after each hop.

**What to do next:** adjust retraction distance first, then speed, then temperature. If the results are still messy, dry the filament before tuning any further.

---

## 5. Max Volumetric Speed

**What it answers:** *How fast can this hotend melt plastic before it starts skipping?*

The test prints a stepped ramp of increasing flow. Each step asks the hotend for more material than the last.

**How to read it:**

- Find the step where the extrusion becomes thin, glossy, or starts skipping.
- The step just **before** that one is your safe ceiling.
- Listen while it prints: a clicking extruder is the most reliable sign that you have passed the limit.

**What to do next:** enter the ceiling as the maximum volumetric speed in your filament profile. Slicing will then slow down automatically on dense layers instead of grinding the filament.

---

## 6. Tolerance Test

**What it answers:** *How much clearance do my parts need so they fit together?*

The test has a row of gaps from **0.10 mm to 0.40 mm** in small steps. Each gap is a pin-and-hole pair.

**How to read it:**

- Try each pair by hand. The first gap where the pin slides in without force is your working clearance.
- **Snug or stuck:** the printer is over-extruding, or the material expands a lot.
- **Loose and rattling:** the printer is under-extruding, or the clearance is larger than the joint needs.

**What to do next:** write the working clearance down. When you design or arrange multi-part prints, add exactly that value to the fit you want. If the test is very inconsistent, go back to the flow rate and pressure advance calibrations first.

---

## Recommended Order

Calibrations affect each other, so do them in this order:

1. **Temperature tower** — everything else depends on a correct temperature.
2. **Flow rate (pass 1, then pass 2)**.
3. **Pressure advance**.
4. **Retraction test**.
5. **Max volumetric speed**.
6. **Tolerance test** — last, because it shows the combined result of all the others.

Repeat the whole sequence whenever you change filament brand, nozzle diameter, or hotend.

---

## Safety Tips

- Keep the printer on a stable surface and watch the first layer of every calibration print.
- Do not touch the nozzle or the bed while they are heated.
- Let the print cool fully before you snap or measure it.
- If a calibration print shows burnt or brittle plastic, stop and check the temperature before printing anything else.

---

## Related guides

- [Slicing settings & preferences](../app-guide/slicing-and-preferences.md) — where the profile values you tune here are stored.
- [Pre-Flight diagnostics & safety gate](../app-guide/preflight-and-safety-gate.md) — what the app checks before it lets you send a print.
