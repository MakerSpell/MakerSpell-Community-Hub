# Virtual Print Twin: Preview, Defects and Retry

The **Virtual Print Twin** is a physics preview of your sliced print. It reads
the sliced G-code and estimates how the job would behave on the bed before you
spend filament or machine time. It never moves the printer and never starts a
physical print.

Use this guide for the Preview experience itself: how the twin opens, what its
status states mean, how to read the report, and how to jump from a predicted
defect straight to the layer and G-code line that caused it.

---

## 1. Opening the Virtual Print Twin

1. Slice your model as usual.
2. Open **Preview** in the viewer.
3. Find the **Virtual Print Twin** section in the preview summary.

The section starts **expanded** as soon as a report is ready, so the score and
summary are visible without an extra tap. Use the section header to collapse or
expand it again at any time. While collapsed, the header still shows:

- The overall score as a number out of 100, colour-coded green, amber or red.
- A safety icon that indicates whether the simulated print passed the safety
  check.

The simulation runs locally on your device as soon as slicing finishes. It
does not call a remote service and it does not send anything to your printer.

---

## 2. Status States and Retry

While the analysis is in progress, or if the simulation could not run, the
section shows a compact status card instead of the full report:

| Status text | Meaning | What you can do |
| --- | --- | --- |
| **Running physical print simulation…** | The twin is still analysing the freshly sliced G-code. A small progress ring is shown. | Wait a few seconds; the report replaces the status card automatically. |
| **Simulation engine unavailable** | The analysis finished without producing a report, usually because the local simulation component could not start or the sliced output could not be read. | Tap **Retry** to run the analysis again for the current sliced model. |

If the sliced model changes, the twin resets and simulates the new output; an
old report is never shown against new G-code. If the retry still reports the
engine as unavailable, confirm the model finished slicing completely, then try
slicing again or restart the app.

---

## 3. Reading the Score and Safety Badge

At the top of the report you see:

- **Overall Quality Score (0–100)** inside a colour ring:
  - **Green (80–100):** ready for a clean print.
  - **Amber (55–79):** printable, but review the warnings first.
  - **Red (below 55):** several issues need attention.
- **Safety badge:**
  - **SAFE TO PRINT** (green) — no blocking problem was detected.
  - **BLOCKED — CRITICAL DEFECT** (red) — something would likely ruin the
    print or stress the machine. Fix it before printing.

The score is a simulation verdict, not a guarantee. It is most useful when you
compare two versions of the same model or watch the score rise after you apply
a fix.

---

## 4. The Eight Sub-Scores

Each sub-score has its own bar and number, so you can see exactly where quality
is being lost:

| Sub-score | What it measures |
| --- | --- |
| **Firmware Safety** | Whether the toolpath contains commands a printer should not receive as written, such as unexpected pauses, probing on a hot nozzle or moves outside the bed. |
| **Over-Extrusion** | Places where too much plastic is pushed into a tight space, which causes blobs and surface overflow. |
| **Overhang Droop** | Unsupported ledges and bridges that are likely to sag before they cool. |
| **Stringing** | Travel moves that are likely to leave fine threads or ooze between parts. |
| **Thermal Cooling** | Small layers printed too hot and too fast, which can curl edges or melt narrow towers. |
| **Ringing** | Sharp direction changes at speed that create ghosting and ripples on visible walls. |
| **Seam Hiding** | Whether layer seams land on corners or hidden areas instead of smooth visible faces. |
| **STL Fidelity** | How closely the simulated bead shape matches your original model, exposing gaps or bulges. |

---

## 5. Detected Defects and Jumping to the Problem

Below the sub-scores is the **Detected Defects** list.

- Filter with the severity chips **All**, **CRIT** and **WARN**. Each chip shows
  how many defects match it.
- Each row shows the severity, category, **Layer** and **Line**, and the
  approximate **X / Y / Z** position.
- A short explanation says what will happen, and a **Fix** line suggests the
  parameter change that usually resolves it.
- **Tap any defect row** to jump the Preview to that defect's layer and open
  the G-code inspector at its line. This is the fastest way to see the exact
  move that caused the warning.
- If a filter has no matches, the list says so; if the whole simulation is
  clean, the report says **"No defects detected in the simulated print."**

### G-code Defect Map

Alongside the list, the Preview shows a **G-code Defect Map**: a top-down map
of the build plate with colour-coded pins for predicted defects.

- Pins can be scoped to the **Current Layer** or **All Layers**.
- **Tap a pin** to inspect the defect, its coordinates, its category and its
  suggested fix, and to jump the Preview to that layer.
- Critical defects are shown in red, warnings in amber and informational notes
  in grey.

> **Tip:** fix red **CRIT** items first, then re-slice and let the Virtual Print
> Twin run again. Tapping a defect and checking the surrounding G-code line is
> usually enough to understand why the score dropped.

---

## 6. Hardware Safety Boundaries

The Virtual Print Twin is a read-only analysis feature, and MakerSpell keeps
printer safety non-negotiable:

- **No physical action.** Simulating never homes, heats, moves or prints on
  your printer, and it never starts a print automatically.
- **Verified hardware only for automatic start.** Automatic print start is
  supported only for verified printers: **Creality K1 series**, **Creality Hi
  Combo** and **Snapmaker U1**.
- **Safe-Mode for everything else.** Unverified and community printer profiles
  (for example Anycubic, Bambu, Voron and Elegoo) stay in **Safe-Mode** with
  **Upload Only** as the default. The file can be transferred, but the physical
  print is started on the machine itself and automatic print start remains off.
- **Hardware mixing is never forced.** The twin only reviews the toolpath that
  was sliced for your selected printer and filament setup.

---

## 7. Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| The section shows **Simulation engine unavailable** | The local simulation could not read the sliced output or failed to start. | Tap **Retry**. If it repeats, slice again and confirm slicing finished with no errors. |
| The status stays on **Running physical print simulation…** for a long time | A very large model takes longer to analyse. | Wait a little longer. If it never finishes, collapse and reopen Preview or slice again. |
| The score does not change after I edit a setting | The model has not been re-sliced yet. | Slice again; the twin always analyses the latest sliced G-code. |
| Tapping a defect jumps to the wrong place | The preview may be showing a different sliced result than the report. | Re-slice so the report and the preview come from the same output, then tap again. |
| The map shows no pins | No defects were predicted, or the current layer filter hides pins on other layers. | Switch the map scope to **All Layers** or read the defect list. |
| A warning says **Firmware Safety** | The toolpath contains a command that looks risky for the selected printer. | Review the suggested fix and re-slice before printing. |

For the wider profile advice and three-tier printer knowledge that powers the
twin, see
[Virtual Print Twin and Smart Profile Auto-Tuner](smart-profile-autotuner-and-print-twin.md).
