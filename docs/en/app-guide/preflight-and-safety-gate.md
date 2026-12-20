# Pre-Flight Diagnostics, Physical Safety Gate & Multi-Material Purge

Before a single gram of filament melts, MakerSpell reads your sliced file the way a careful operator would: it looks for geometry that will fail, temperatures that could damage the machine, and wasted material in multi-colour prints. This guide explains what each card tells you and what to do when it turns amber or red.

> **In short:** slice, read the Pre-Flight card, apply the safe suggestions when offered, and only send the job when the Safety Gate says **Safe to Print**.

---

## 1. The Pre-Flight Risk Score

After every slice, the diagnostics panel opens with a **Pre-Flight Check** card. It shows a score out of 100 and one of three badges:

| Badge | What it means | What to do |
| --- | --- | --- |
| **Ready** | The model is well supported, sits flat, and stays inside normal flow limits. | Send it. Give the first layer a quick look in the preview. |
| **Caution** | Something is likely to reduce quality — a thin wall, a long bridge, or a cooling bottleneck. | Read the advisories, then decide whether the print is worth the risk. |
| **High Risk** | The print may fail, tip over, or clog the nozzle. | Fix the model or the settings before sending. |

The score is a summary, not a verdict on its own. A dense miniature with heavy supports can score lower than a simple bracket and still print perfectly.

### Reading the advisories

Each advisory names a real print problem in plain language:

- **Unsupported overhang needs support** — a surface starts in mid-air. Turn on supports for that angle.
- **Long unsupported bridge span** — the nozzle will cross open air. Shorten the span, add support, or rotate the model.
- **Tall and narrow tipping risk** — the print is tall relative to its base. Add a brim or lay it down.
- **Low bed adhesion area** — very little contact with the plate. Add a brim or a raft.
- **Thin wall detail risk** — features thinner than one extrusion line. They may vanish or break.
- **Non-manifold mesh detected** — the model has holes or duplicated faces. Repair it in the editor first.
- **High travel stringing risk** and **Minimum layer cooling bottleneck** — the filament has no time to cool. Lower the speed or raise the fan for that region.
- **Volumetric flow cap reached** — the hotend cannot melt filament that fast. Lower the speed or the layer height.

### Jumping from a warning to the G-code line

Click any advisory row. The preview scrolls to the first affected G-code line and highlights it, so you can see exactly where the problem starts instead of guessing. From there you can decide whether it is a one-off detail or a repeated pattern.

---

## 2. Apply Safe Fixes & Reslice

When the app can improve the result without changing your intent, the card shows **Apply Safe Fixes & Reslice**.

1. Read the advisories first — the button fixes what is safe to fix, not everything.
2. Press **Apply Safe Fixes & Reslice**.
3. MakerSpell adjusts only conservative values (for example enabling supports where an overhang floats, or lowering a flow cap that is physically unreachable), then slices again automatically.
4. Compare the new score with the old one. If it went up, send the print. If it did not, open the settings panel and change the model orientation or the profile yourself.

Safe fixes never touch your temperatures, your material profile, or your printer's limits. If you want to keep the original values, simply slice again without pressing the button.

---

## 3. The Automatic Physical Safety Gate

The Safety Gate is a hard stop, not a suggestion. It reads the final G-code and refuses to send anything that could physically harm the machine or the people around it. The card shows **Safe to Print** in green, or **Safety Blocked** with a warning count in red.

The gate checks four families of problems:

- **Temperature limits** — nozzle or bed targets above what the machine can safely reach, or negative values.
- **Z below the bed** — any move that would drive the nozzle into the plate or under it.
- **Extruder hygiene** — absurd extrusion volumes, deep retracts at the start of a file, or a cold extrude that would grind filament.
- **Unexpanded macros** — a start or end block that still contains a placeholder instead of a real value. Printing it would send garbage commands to the printer.

When the gate blocks a file:

1. Read the listed findings. Each one names the reason in plain language.
2. Fix the cause in the settings or in your printer profile — correct the temperature, choose a profile that matches your machine, or regenerate the start macro.
3. Slice again. The gate re-runs on the new file automatically.
4. If you believe the finding is wrong, do not bypass the gate. Change one setting at a time and reslice, so you can see which change clears it.

> **Safety tip:** A blocked file is always cheaper than a crashed hotend. Never try to send a blocked job by renaming it or by starting it from another tool.

---

## 4. Multi-Material Purge Savings

Multi-colour prints waste filament twice: once when purging between colours, and once for every unnecessary tool change. MakerSpell analyses both and shows a short summary under the Pre-Flight card:

- **Purge saved** — how much of the purge volume the optimiser removed by grouping colours that appear in the same layer.
- **Tool changes** — how many swaps were avoided compared with a naive order.

The optimiser never changes the order in which your colours appear on the model, so the result looks identical. It only removes transitions that were not needed.

**To get the most out of it:**

1. Assign colours to the model with the painting tools before slicing.
2. Keep each colour in one filament slot of your multi-material system.
3. Slice once and read the summary. A saving of `0%` usually means every layer really does use every colour.
4. If a colour is only used for a few details, consider moving it to a later layer range so it does not force a purge in every layer.

> **Tip:** On single-colour prints the summary is simply hidden — there is nothing to optimise.

---

## 5. Recommended Workflow

1. **Orient and support** the model in the editor.
2. **Slice** with your usual profile.
3. **Read the Pre-Flight card** top to bottom.
4. **Apply safe fixes** if the button is offered, then compare the score.
5. **Fix anything still red** in the settings.
6. **Check the Safety Gate** shows *Safe to Print*.
7. **Send** the job, and start the print on the printer itself unless your machine is one of the verified models.

---

## Related guides

- [Sending G-code to your printer](gcode-sending.md) — delivery modes and which printers can start a print automatically.
- [Slicing settings & preferences](slicing-and-preferences.md) — the profile, infill and support options these diagnostics refer to.
