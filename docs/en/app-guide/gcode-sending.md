# G-code Transfer & Slicing Integration

Sending sliced 3D models to your hardware in MakerSpell is fast, wireless, and protected by physical safety checks.

---

## 1. Sending Print Jobs Step-by-Step

1. Prepare your 3D model on the virtual build plate and click **"Slice"**.
2. Once slicing finishes, the **"Send G-code"** modal opens automatically.
3. Review your print statistics:
   - File name and estimated print time.
   - Material weight (grams) and filament length (meters).
   - Target nozzle and heated bed temperatures.
4. Select your target printer from the **"Select Printer"** dropdown.
5. If the printer has a multi-color system (CFS/AMS), verify the filament slot mappings.
6. Choose your delivery mode:
   - **"Upload Only":** Sends the G-code directly to printer storage without initiating heating.
   - **"Upload & Print":** Transfers the file and starts the print sequence immediately.

---

## 2. Hardware Safety: Verified Printers vs. Upload Only

MakerSpell only starts a print by itself, and only allows direct motion or heater controls, on hardware that our team has physically verified: **Creality K1 series**, **Creality Hi Combo**, and **Snapmaker U1**. Every other printer is protected by design.

**Verified for direct print start:**

| Brand | Verified models |
| --- | --- |
| Creality | **K1, K1C, K1 Max, K1 SE** |
| Creality | **Hi, Hi Combo** |
| Snapmaker | **U1** |

These physically verified models are the **only** ones that allow automatic print start and direct motion or heater controls. Printer profiles installed from the community do not unlock these controls.

**On every other printer** — including Bambu Lab, Anycubic, Voron, Elegoo, Creality Ender-3 and CR-10, and Snapmaker A250 or Artisan — the app deliberately forces **Upload Only**:

- The **"Upload & Print"** button is locked.
- Only **"Upload Only"** is enabled.
- Direct motion and heater controls are not available.
- The sliced file is transferred safely to the printer's storage. Walk over to the printer, inspect the build surface, check adhesion, and start the job physically from the printer's own screen.

For local network connections, MakerSpell enforces strict LAN security verification before a printer is accepted, so only trusted devices on your own network can receive jobs.

> **Why?** Starting a print remotely on a machine we have not tested could crash the nozzle into the bed, or worse, overheat unattended. One extra tap on the printer's screen is a small price for that safety.

---

## 2.1 Universal Macros Across 66 Printer Brands

MakerSpell ships printer profiles for **66 brands**, and each one is described in the language its firmware actually speaks:

- **Klipper** printers receive Klipper-style start, end and pause macros.
- **Marlin** printers receive Marlin-style command sequences.
- **RepRapFirmware** printers receive their own dialect.

Because of this, the same sliced file behaves correctly whether it lands on a Klipper K1, a Marlin Ender-3, or a RepRapFirmware Duet board. If your printer is not listed, choose the closest profile for your firmware family and board size, or create your own profile in the printer settings.

---

## 3. G-code Preview & Toolpath Inspection

After slicing completes (or when you open a `.gcode` file directly), the unified **G-code Preview** card displays full Orca-style print breakdown and interactive playback controls:

- **Summary Metrics & Display Toggles:** View estimated printing time, total filament weight, length, and cost at a glance. Toggle **Print Platform**, **Nozzle**, **Shells** (translucent model shell overlay), or **Lite Mode** (streamlined view hiding extra overlays), and use **Collapse** / expand to save workspace height.
- **Color Show (10 Visualization Modes) & Visibility Filters:** Switch between **Feature Type**, **Filament**, **Speed**, **Flow**, **Layer Height**, **Line Width**, **Layer Time**, **Layer Time (Log)**, **Fan Speed**, and **Temperature**. Use the checkboxes in the role and filament tables—and the **Travel**, **Retraction**, **Unretraction**, **Wipe**, **Z Hop**, and **Seams** move-type filters—to show or hide individual toolpath categories. Metric color legends show the live minimum-to-maximum scale for speed, flow, temperature, fan, or layer timing.
- **G-code Line Inspector:** Switch to the **G-code** tab inside the panel to inspect commands alongside line numbers, track the active move's command, or jump directly to a specific line.
- **Layer Slider, Single Layer & Move Scrubber:** Use the vertical slider on the right to inspect up to any layer, enable **Single layer** to isolate only the active slice plane, and drag the bottom horizontal move scrubber to step through nozzle moves step by step within the active layer.

---

## 4. Split-Hero Send G-code Preflight Modal & Automatic Printer Control Handoff

The redesigned **Send G-code** dialog uses a **Split-Hero** layout that separates visual model confirmation on one side from transfer options and safety checks on the other:

1. **Left hero panel:** review a clear preview of the sliced model together with print time, filament usage, and layer height so you can confirm you are sending the right job.
2. **Right preflight panel:**
   - Pick the target printer and review connection status and filament slot mapping (for CFS/AMS printers).
   - Check automatic **preflight** items before transfer; the verified-printer rules above still apply — non-verified printers stay locked to **Upload Only**.
   - Choose **Upload Only** or **Upload & Print** as usual and press the send button.
3. **Automatic switch to Printer Control after sending:** once the transfer completes, MakerSpell automatically opens the target printer's **Printer Control** screen so you can watch heating, homing, and the first layers on the live camera right away.
   - To turn this handoff off or on, open **Settings** and toggle the **Open Printer Control after sending** option under G-code sending preferences. When turned off, the app stays on the current screen after upload.
