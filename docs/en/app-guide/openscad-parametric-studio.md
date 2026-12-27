# OpenSCAD Parametric Studio: Customize, Render and Send to Slicer

OpenSCAD is a free, open-source modeling tool that builds 3D shapes from
parameters — widths, heights, wall thicknesses and dozens of other numbers you
can change with a slider. The **OpenSCAD Studio** inside MakerSpell gives those
parameters a friendly Customizer panel, renders the result straight into the 3D
viewport, and lets you push the finished model into Slicer with one click.

You do not need to write or understand any code to use the starter templates.
If you already have your own `.scad` designs, you can open them too.

## Before you start: install OpenSCAD separately

OpenSCAD Studio does not ship its own copy of OpenSCAD. It runs the OpenSCAD
command-line tool that you install on your computer, as a separate process, so
you stay in control of the version you use.

1. Download the free installer from [openscad.org](https://openscad.org) for
   Windows, macOS or Linux.
2. Install it with the normal installer for your system. The default install
   location is the easiest to use because MakerSpell looks there automatically.
3. Open MakerSpell and go to **Preferences → OpenSCAD** (see the configuration
   section below) to point at the tool if it was installed somewhere custom.

> **Tip:** OpenSCAD is completely free and open source. You only need the
> regular desktop install — no license purchase and no account are required.

## Opening a design

You can start from a blank studio with a starter template, or open one of your
own `.scad` files:

- **Open a `.scad` file** — use **Open .scad file** in the studio toolbar and
  pick the file from your computer.
- **Save your work** — use **Save .scad file** to write the current parameters
  back to a `.scad` file you can reopen later.
- **Pick a starter template** — choose one from the **Preset** dropdown in the
  studio. Six ready-made templates are included:

| Starter template | Best for | What you can adjust |
| --- | --- | --- |
| **Enclosure Box** | Electronics and parts enclosures | Width, depth, height, wall thickness, corner radius, lid clearance, lid thickness, ventilation slots, curve quality |
| **L-Bracket** | Mounting brackets and shelf supports | Arm lengths, width, thickness, hole positions and diameters |
| **Spur Gear / Pulley** | Motor adapters, drive parts | Tooth count, module, bore size, thickness, hub style |
| **Cable Clip** | Desk and cable management | Cable diameter, clip opening, base width, mounting holes |
| **Gridfinity Bin** | Workshop and drawer organisation | Grid units, height units, wall thickness, label lip, magnet holes |
| **Name Keychain** | Personalised tags and gifts | Text, text size, relief height, base size, keyring hole |

After choosing a template, its parameters appear immediately in the Customizer
panel.

## Customizer, Code and Split views

The studio has three view modes across the top of the panel:

| View | What it shows | When to use it |
| --- | --- | --- |
| **Customizer** | Friendly controls grouped by section, such as Dimensions, Lid and Quality | Everyday use — adjust the model without seeing the script |
| **Code** | The plain-text OpenSCAD source of the current model | Advanced users who want to edit the script directly |
| **Split** | Customizer and Code side by side | Compare a parameter change with the script line that controls it |

**Reset Defaults** puts every parameter back to the template's original values.
Use it whenever an experiment gets too far from the starting point.

> **Good to know:** if a file has no editable parameters, the Customizer shows
> **"No editable parameters found"**. You can still use the **Code** view or
> switch to one of the starter templates.

## Adjusting parameters

Parameters are organised into labelled sections so you can find what matters:

- **Sliders** — drag a slider to change a numeric value. Each slider has a safe
  minimum, maximum and step size so the model stays printable.
- **Dropdowns** — choose one option from a list, for example a lid style or a
  hub type.
- **Toggles** — switch an option on or off, such as ventilation slots or a
  keyring hole.
- **Text fields** — type text for name keychains or other personalised parts.

Values are checked against the parameter's allowed range as you change them. If
a number is outside the range or does not match the step, the Customizer tells
you and keeps the last valid value.

## Rendering into the 3D viewport

1. Adjust the parameters you need in the **Customizer**.
2. Press **Render Preview**.
3. While the model is being generated, the button shows **Rendering**.
4. When it finishes, the generated model appears in the 3D viewport and a
   **"Rendered STL"** confirmation appears.

You can keep rotating and zooming the viewport while you check the result.

### One-click Send to Slicer

Once the render completes, press **Send to Slicer**. The generated mesh is
handed straight to the Slicer workspace as a ready-to-prepare model — no
download, no manual file import. From there you can position it on the plate,
choose your filament profile and slice as usual.

> **Safety note:** Send to Slicer only prepares the model for slicing. Starting
> a print still follows MakerSpell's normal Safe-Mode rules: verified printers
> (Creality K1 series, Snapmaker U1, Creality Hi Combo) can start automatically,
> while other printers stay in **Upload Only** mode and wait for you to start
> the job on the machine.

## Configuring the OpenSCAD path and timeout

Open **Preferences → OpenSCAD** to control how the studio finds and runs
OpenSCAD:

- **Executable path** — leave it empty to let MakerSpell search the standard
  install locations automatically. If you installed OpenSCAD in a custom folder
  or use a portable build, enter or browse to the OpenSCAD executable here.
- **Locate CLI** — use this button to pick the executable file directly.
- **Test CLI** — runs a quick check. A successful result shows **"OpenSCAD CLI
  found"**; if not, you get a clear message to check the path.
- **Render timeout** — how long a single render may run before it is stopped.
  The default is **60 seconds**, and you can set anything from **10 to 300
  seconds**. Raise it for large or highly detailed models.

Your settings are remembered between sessions.

## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| **"OpenSCAD CLI not found"** | MakerSpell could not find an installed OpenSCAD executable | Install OpenSCAD from openscad.org, open **Preferences → OpenSCAD**, press **Locate CLI** and point to the executable, then press **Test CLI** |
| Render fails with an error and the **Diagnostics** panel appears | The script has a syntax or geometry problem | Read the diagnostics message, use **Copy** to keep a copy, fix the script in **Code** view, or press **Reset Defaults** to restore a working template |
| **"Render timed out"** | The model took longer than the allowed time | Increase the render timeout in **Preferences → OpenSCAD** (up to 300 seconds), lower the quality/curve detail in the Customizer, or simplify the design |
| **"OpenSCAD finished without producing an STL"** | The script ran but generated no visible geometry | Check that the script renders a shape; if you were experimenting in **Code** view, press **Reset Defaults** or choose a template again |
| **"No editable parameters found"** | The file has no Customizer annotations | Use the **Code** view for manual edits, or pick one of the six starter templates |
| Send to Slicer is greyed out | There is no successful render yet | Press **Render Preview** and wait for the **"Rendered STL"** confirmation first |
| Rendering is very slow | High detail values or a large model | Reduce curve quality/segment settings, lower the size, or allow a longer timeout |

## Tips

- Start from a template, change one section at a time, and press **Render
  Preview** to see the effect.
- Keep **Split** view open when you are learning how a parameter maps to the
  script.
- Use **Reset Defaults** freely — it only restores the template values.
- Save a copy with **Save .scad file** before trying big changes, so you can
  always return to a known-good version.
- If you share a design with a friend, send the `.scad` file — they can open it
  in their own OpenSCAD Studio and adjust the same sliders.
