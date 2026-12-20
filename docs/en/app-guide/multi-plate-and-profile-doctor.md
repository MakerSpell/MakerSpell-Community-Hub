# Multiple build plates and the profile doctor

This page explains how to prepare several build plates in one project and how the profile doctor checks a print profile before you slice it.

## Working with several plates

A project can hold more than one build plate. Each plate keeps its own settings, so you can prepare a different surface or a different material for each one.

- **Plate bar**: the bar above the viewer lists every plate. The highlighted entry is the active plate; everything you change applies to it.
- **Add a plate**: press the plus button. The new plate becomes active.
- **Duplicate a plate**: copy the active plate when you want the same settings on a second plate.
- **Rename a plate**: give each plate a name that means something to you, such as the material or the model it holds.
- **Lock a plate**: a locked plate keeps its settings and is not changed by accident. Unlock it to edit it again.
- **Remove a plate**: only available while at least two plates exist; the last plate can never be removed.

## Plate settings

Open the plate settings from the plate bar (gear button) or from the right-click menu on the model.

| Setting | What it does |
|---|---|
| Bed surface | Tells the slicer which surface you print on (cool plate, textured PEI, smooth PEI, engineering). It changes first-layer behaviour and adhesion. |
| Print sequence | Choose layer by layer for a safer print, or object by object when you want each object finished before the next starts. |
| First layer bed temperature | The bed temperature for the first layer, which drives adhesion. |
| Layer height | How thick each layer is. Thinner layers are smoother but slower. |
| Infill density | How much material is placed inside the part. |
| Enable support | Turns support generation on or off for this plate. |
| Brim width | Extra material around the base that helps tall or narrow parts stay attached. |

Every value is limited to a safe range; anything outside it is clamped when you save. **Save** applies the settings, **Reset** restores the defaults and **Cancel** leaves the plate unchanged.

Plate settings are combined with your printer, process and filament settings. Your own choices for the current print always win over the plate values.

## The profile doctor

The profile doctor checks the active profile and tells you whether it is safe and sensible before you slice. Open it from the right-click menu on the model.

The badge at the top shows one of three levels:

- **Ready**: nothing to fix.
- **Caution**: something is unusual and worth reviewing, but the print can still run.
- **High risk**: at least one problem could damage the print or the printer; fix it first.

The doctor checks six things:

1. **Hardware safety**: whether the printer is verified for automatic start, and whether the profile contains keys that could start the printer on their own.
2. **Temperature limits**: nozzle and bed temperatures outside the safe band for the material (for example PLA above 240 °C on the nozzle or above 75 °C on the bed), and the general limits of 300 °C nozzle and 115 °C bed.
3. **Volumetric flow**: whether line width × layer height × wall speed exceeds the material's flow limit, which causes under-extrusion and weak walls.
4. **Layer height against nozzle size**: layers that are too thick (poor adhesion, clogs) or too thin (very slow prints).
5. **Retraction and Z-hop**: retraction that is too long or missing, and a zero Z-hop that lets the nozzle hit the printed part.
6. **Printable volume**: a missing or zero printable height or area, which means the slicer cannot place the model.

Each finding names the problem and, where possible, a recommended value.

### Applying safe fixes

**Apply safe fixes** writes only the safe process corrections into the active plate and shows a short confirmation. It never turns on automatic printing and never weakens the hardware safety lock; anything of that kind is removed, not added.

## Unverified printers

For printers that are not verified for automatic start, the doctor shows an information notice: the print stays in **Upload Only** mode and never starts by itself. This is intentional. If a profile contains a key that could start the printer automatically, the doctor reports it as high risk and removes it.
