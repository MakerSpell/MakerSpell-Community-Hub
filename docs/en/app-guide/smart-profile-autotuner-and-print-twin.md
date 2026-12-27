# Virtual Print Twin & Smart Profile Auto-Tuner

Every 3D printer owner knows the feeling: you adjust a few settings, hit print, and only find out after two hours and half a spool that the overhangs sagged, the corners rang, or the tower melted. MakerSpell now lets you check the result **before** you spend a single gram of filament, and then offers a safer, faster, better-finished profile for your exact printer in one click.

This guide covers two features that work together:

- **Virtual Print Twin** — a physics preview of your sliced print that scores its quality and lists every predicted defect with a fix.
- **Smart Profile Auto-Tuner & 3-Tier Printer Physics Passport** — a personalised profile advisor that proposes **MakerSpell Tuned** presets (Quality, Balanced, Turbo) based on what MakerSpell knows about your machine.

---

## 1. What the Virtual Print Twin Does

The Virtual Print Twin reads your sliced toolpaths and simulates how the print would really behave on the bed. Instead of guessing from a line preview, you get a plain-language report that answers one question: **is this print safe and clean, or should I fix something first?**

### Opening the report

1. Slice your model as usual.
2. Open **Preview** mode (or the pre-flight check panel).
3. Find the **Virtual Print Twin** card. It runs in seconds and starts no physical print.

### Reading the score and safety badge

At the top of the card you see:

- **Overall Quality Score (0–100)** inside a colour ring:
  - **Green (80–100):** ready for a clean print.
  - **Amber (55–79):** printable, but worth reviewing the warnings.
  - **Red (below 55):** several issues need attention.
- **Safety badge:**
  - **SAFE TO PRINT** (green) — no blocking problem was detected.
  - **BLOCKED — CRITICAL DEFECT** (red) — something would likely ruin the print or stress the machine. Fix it before printing.

### The eight sub-scores

Each sub-score has its own bar and number so you can see exactly where quality is being lost:

| Sub-score | What it measures |
|---|---|
| **Firmware Safety** | Whether the toolpath contains commands a printer should not receive as written (unexpected pauses, probing on a hot nozzle, out-of-bed moves). |
| **Over-Extrusion** | Places where too much plastic is pushed into a tight space, which causes blobs and surface overflow. |
| **Overhang Droop** | Unsupported ledges and bridges that are likely to sag before they cool. |
| **Stringing** | Travel moves that are likely to leave fine threads or ooze between parts. |
| **Thermal Cooling** | Small layers printed too hot and too fast, which can curl edges or melt narrow towers. |
| **Ringing** | Sharp direction changes at speed that create ghosting and ripples on visible walls. |
| **Seam Hiding** | Whether layer seams land on corners or hidden areas instead of smooth visible faces. |
| **STL Fidelity** | How closely the simulated bead shape matches your original model, exposing gaps or bulges. |

### Detected defects

Below the bars is the **Detected Defects** list.

- Use the severity chips **All**, **CRIT** and **WARN** to filter. Each chip shows its count.
- Every row tells you the severity, the category, the **layer** and **line**, and the approximate **X / Y / Z** position.
- A short plain-language explanation tells you what will happen, and a **Fix:** line suggests the parameter change that usually resolves it.
- **Tap any defect** to jump the Preview straight to that layer and spot on the model.
- If the print looks clean, the card says **"No defects detected in the simulated print."**

> **Tip:** Fix red **CRIT** items first, then re-slice and let the Virtual Print Twin run again. Watching the score rise before you print is the fastest way to learn which setting matters on your machine.

---

## 2. Smart Profile Auto-Tuner & 3-Tier Printer Physics Passport

The Smart Profile Auto-Tuner uses a **Printer Physics Passport** — a profile of how your printer actually behaves. The better the passport, the more accurate the recommended settings. It has three tiers, and you only ever provide effort for the last one.

### The three tiers

| Tier | Where the information comes from | Effort | Fidelity |
|---|---|---|---|
| **Tier 1 — Stock Profile** | Built-in printer profile plus safe assumptions about its motion system, extruder type, enclosure and cooling fans. | None — works on every printer. | ~78% |
| **Tier 2 — Live Telemetry** | When your printer is reachable on the local network, MakerSpell reads the tuning data your printer's firmware already reports (such as vibration compensation, pressure advance, acceleration limits, fans and chamber capability). This read is **strictly read-only**. | None — automatic on connection. | ~90% |
| **Tier 3 — Calibrated** | Optional one-time mini calibration print (overhang, bridge, ringing and flow sections) plus four simple visual sliders where you pick the best-looking result. | About 10 minutes, once per printer. | ~95% |

The advisor card displays the active tier and a confidence percentage. If you later move the printer, add an enclosure or change its mainboard, run the quick calibration again to refresh the passport — the higher tier immediately sharpens the recommendations.

> **Note:** Reading live telemetry never changes your printer's configuration. MakerSpell only listens to the values the firmware already publishes.

---

## 3. Three MakerSpell Tuned Presets: Quality, Balanced, Turbo

When the advisor finds a better setup, a **Smart Profile Advisor** card appears in the Slicer / Preview workspace. It shows:

- Your printer's name and the passport tier with its confidence.
- A projected **Quality** change, for example **Score 74 → 91 (+17)**.
- A projected **Time** change when the tuned profile is also faster, for example **−21%**.
- A **Safe to Print** (or **Needs Safety Review**) badge.
- Three goal pills: **Quality**, **Balanced** and **Turbo**.

What each goal means in practice:

- **Quality** — favours surface finish, seam placement and dimension accuracy. Slower, but the cleanest result.
- **Balanced** — the everyday choice. It improves quality and trims time without pushing the machine.
- **Turbo** — the fastest profile that still passes safety checks and stays inside your printer's real limits. Best for drafts, jigs and high-volume shop orders.

### Non-destructive by design

- Your **stock printer profile is never edited or overwritten**.
- Every recommendation is saved as a separate preset named **MakerSpell Tuned** for that printer and goal.
- You can switch back to the original stock profile at any time.
- Only profiles that pass the safety checks and stay inside the printer's physical limits are offered.

### Creality K1: the pilot printer

The **Creality K1** is the first printer with a complete tuned set. For the K1, MakerSpell tries many candidate profiles in simulation and keeps the best safe one for each goal:

- **MakerSpell Tuned — Quality** for the cleanest surface and the best seam placement.
- **MakerSpell Tuned — Balanced** for everyday printing.
- **MakerSpell Tuned — Turbo** for the fastest profile that still passes the safety checks.

To try them on your K1:

1. Select your **Creality K1** printer profile and slice the model.
2. Open the **Smart Profile Advisor** card in the Slicer / Preview workspace.
3. Tap **Quality**, **Balanced** or **Turbo** to see the projected score and time for each goal.
4. Tap **Compare Settings** to review every change, then tap **Apply MakerSpell Tuned**.

The K1 stock profile is never changed: the result is saved as a separate **MakerSpell Tuned** preset you can pick again later. If you have the K1 on your local network, the higher passport tier sharpens the result automatically. Other verified printers, such as the Snapmaker U1 and the Creality Hi Combo, follow the same flow as their tuned sets become available.

---

## 4. Compare Before / After and Apply with One Click

### Selecting a goal

Tap **Quality**, **Balanced** or **Turbo** on the advisor card. The projected score and time numbers update straight away so you can compare the three directions before choosing.

### Comparing settings

Tap **Compare Settings** to open the **Before / After Comparison** sheet. It contains:

- A **Projected Print Quality** summary (before score, after score and the gain).
- A table with the columns **Parameter**, **Current → MakerSpell Tuned**, and **Why it improves quality/speed**, so every change is explained.
- The non-destructive guarantee: your original stock profile stays untouched and the result is saved as a separate **MakerSpell Tuned** preset.
- If nothing needs changing, the sheet says **"This profile is already optimal."**

### Applying

- Tap **Apply MakerSpell Tuned** on the card, or **Apply & Save Preset** inside the comparison sheet.
- The tuned preset is applied to your current project and saved under its own MakerSpell Tuned name for future prints.
- Tap the **X** on the advisor card to dismiss it if you prefer to keep your current settings.

---

## 5. Hardware Safety Notes

MakerSpell treats printer safety as non-negotiable:

- **No unverified automatic start.** MakerSpell never sends an automatic print command to a printer that has not been verified for it. On unverified hardware the workflow stays **Upload Only** — the file is transferred and you start the print on the machine yourself.
- **Physical limits are always respected.** A tuned preset can never exceed your printer's maximum speed, maximum acceleration, nozzle temperature limit or maximum flow rate.
- **Safety gate first.** Every recommended profile must pass the hardware safety checks before it can be offered. If a profile needs attention, the card says **Needs Safety Review** instead of claiming it is ready.
- **Simulation, not a print.** The Virtual Print Twin previews and scores your toolpath; it never moves the printer or starts a job.
- **Read-only telemetry.** Higher-tier passport data is read from the printer without writing anything back to its configuration.

Together, the Virtual Print Twin and the Smart Profile Auto-Tuner let you see the print, prove the quality improvement in simulation, and apply a safer profile with a single click — all before the first layer touches the bed.
