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
