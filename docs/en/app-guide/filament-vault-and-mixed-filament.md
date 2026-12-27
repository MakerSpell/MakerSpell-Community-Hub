# Filament Vault & Mixed Filament: From Spool to Print

This guide connects two features that work best together: the **Filament Vault**
with its spool inventory, and **Mixed Filament** recipes with Z-height color
gradients. It shows how to pick the right loaded spools, build a safe mix and
understand exactly which mixing method your printer is allowed to use.

For the full reference of every field, see the dedicated guides linked at the
end of this page.

---

## 1. Choose and Track Spools in the Filament Vault

The Filament Vault is both your filament reference library and your spool
cupboard.

- **Filament Catalog:** search 316+ profiles from global brands and Turkish
  local brands by brand, material, color or barcode. Each card shows nozzle and
  bed temperatures, maximum volumetric speed and drying advice.
- **My Spools:** record the spools you actually own, including brand, material,
  color, initial net weight, empty spool tare, purchase price and storage
  location.
- **Kitchen-scale weighing:** enter the gross weight shown on a scale after
  placing the spool on it. The app subtracts the tare and updates the remaining
  net weight, remaining length in meters and remaining value.
- **Moisture and drying:** each spool shows a moisture risk of Low, Medium or
  High based on how long it has been open and how hygroscopic the material is.
  Press **Mark Dried** after drying to reset the clock.
- **Feasibility check:** before a long job, compare the job's filament need
  with a spool's remaining weight. A shortfall is shown in grams so you can
  switch spools before the printer runs out halfway.

Values applied from the catalog are checked against safe physical limits before
they reach the Slicer.

---

## 2. Build a Mixed Filament Recipe

A mixed filament combines **2 to 4 filament slots** from the same printer into
one virtual filament.

1. Open the filament list for your printer.
2. Choose **Add Mixed Filament**.
3. Select two to four loaded spools. Each component must come from a different
   loaded slot.
4. Enter a **Ratio** for each component. Ratios are relative and normalized, so
   60 / 40 and 3 / 2 describe the same blend. Setting a ratio to zero keeps the
   slot listed but inactive, and the remaining ratios re-normalize.
5. Check the **Effect Preview** color while you tune the numbers.
6. Optionally turn on **Gradient Effect** and enter **Start Z (mm)** and
   **End Z (mm)**. **End Z** must be greater than **Start Z**.
7. Confirm with **OK**. The mix appears in your filament list as a normal
   selectable filament.

### How a Z-height gradient behaves

- Below **Start Z**, the first component dominates.
- Between **Start Z** and **End Z**, the mix moves steadily from the first
  component to the last, following the order shown in the dialog.
- Above **End Z**, the last component dominates.
- Reordering the components changes the direction of the transition.
- A gradient requires at least two components; removing down to one hides the
  gradient controls.

**Mixing Suggestions** can fill the recipe with ready-made combinations of the
colors you already have loaded. Suggestions never use a slot that is not loaded
and never add a fifth material.

---

## 3. How the Mix Is Produced: Hardware Mixing vs Safe Optical Mode

The badge at the top of the mixed filament dialog tells you which method your
printer will use. MakerSpell decides this from your hardware profile, not from
a preference.

### Hardware Mixing (M163/M164)

- Requires a real **mixing hotend** that blends two or more filaments inside
  the nozzle.
- Only printers that report both a mixing hotend and a supported firmware path
  receive hardware mixing commands.
- The target filament is printed as a virtual tool after the firmware receives
  the blend command.

### Safe Optical Layer / Gradient Mode (T0/T1)

- Used on standard single-nozzle printers with an AMS or CFS unit, including
  the **Creality K1 series** and **Creality Hi Combo**.
- MakerSpell assigns one real filament per layer and alternates ordinary tool
  changes, so the color changes from layer to layer instead of inside the
  nozzle.
- **No mixing commands are sent.** The firmware only sees normal tool changes
  it already supports.
- The blend is optical: at normal layer heights the eye combines the layers
  and the transition reads as a smooth gradient.

**Hardware safety rule:** mixing commands (M163/M164) are **never** emitted to
a single-nozzle printer without a mixing hotend, even when its firmware might
accept them. Such printers always stay in the safe optical layer transition /
Z-gradient mode. If you expected hardware mixing but see the optical badge,
your printer profile has no mixing hotend, so true in-nozzle blending is not
possible.

---

## 4. Safety Mode by Printer

MakerSpell separates verified hardware from everything else:

### Verified printers

Only these printer families are verified:

- **Creality K1 series**
- **Creality Hi Combo**
- **Snapmaker U1**

They use their validated profile and flow.

### Unverified and community printers

All other printers, including unverified or community profiles such as
**Anycubic**, **Bambu**, **Voron** and **Elegoo**, stay in **Safe-Mode** with
**Upload Only** as the default:

- Automatic print start stays **off**.
- The file can be transferred to the printer, but the physical print is started
  on the machine itself.
- No unverified automatic start command is ever sent.

---

## 5. Recommended Workflow

1. **Pick and verify spools.** Dry hygroscopic materials and press **Mark
   Dried**. Weigh the spool so remaining weight and value are honest.
2. **Stay within one material family.** Mixing different materials such as PLA
   and PETG in one recipe usually gives unreliable layer adhesion. Use
   components that share a compatible temperature range.
3. **Create the mixed filament.** Choose 2 to 4 loaded slots, set ratios, and
   add a gradient range only when the model is taller than **Start Z**.
4. **Confirm the mode badge.** On a single-nozzle AMS or CFS printer, expect
   **Safe Optical Layer / Gradient Mode** and ordinary layer transitions.
5. **Slice and check the Preview.** Let the **Virtual Print Twin** review the
   sliced toolpath for firmware safety, thermal, cooling and surface warnings.
   Fix critical defects and re-slice.
6. **Send the job.** On verified printers use the normal flow; on any other
   printer the job stays **Upload Only** and you start it on the printer.

> **Tip:** expect purge waste at the first tool change and print a small test
> piece before a long gradient job. The app plans the tool changes, not the
> purge volume.

---

## 6. Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| The dialog says at least two slots are required | Your printer profile reports fewer than two loaded spools. | Load a second spool and reopen the dialog. |
| The badge shows Safe Optical Layer / Gradient Mode, not Hardware Mixing | The selected printer has no mixing hotend. | Use the optical mode as intended; only printers with a true mixing hotend can blend inside the nozzle. |
| A gradient looks like a hard color change | The transition spans too few layers. | Widen the distance between **Start Z** and **End Z**, or use a taller model. |
| The preview color does not match the print | The preview is a ratio-based estimate; real spools differ in opacity. | Use the preview as a guide and print a small sample first. |
| The mode badge is missing or wrong | The printer profile may not be selected correctly. | Select the exact printer model and profile, then reopen the mixed filament dialog. |
| Automatic start is unavailable on my printer | The printer is not one of the verified models. | This is expected Safe-Mode behavior: the file uploads and you start the print on the machine. |
| A spool shows high moisture risk right after opening | The opened date or last-dried date is old or empty. | Correct the dates or press **Mark Dried** after drying the spool. |

---

## 7. Related Guides

- [Filament Vault and Smart Spool Inventory](filament-vault-and-inventory.md)
  — full catalog, spool weighing, moisture, drying and Spoolman backup.
- [Mixed Filament and Color Gradients](mixed-filament-and-gradients.md)
  — detailed ratio, gradient, suggestion and mode reference.
- [Virtual Print Twin and Smart Profile Auto-Tuner](smart-profile-autotuner-and-print-twin.md)
  — preview print safety and quality before you print.
