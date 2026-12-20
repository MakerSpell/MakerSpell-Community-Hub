# Hybrid `.ms3mf` Projects: CAD and Slice Settings in One File

A MakerSpell hybrid project keeps your CAD design and your print settings
together with the printable model, in a single file. Open it later and you get
the mesh, the plates and the engineering model back.

> **In short:** use **Export** and pick the hybrid format when you want the CAD
> design and slice settings to travel with the model. Any other slicer can still
> open the same file as a normal project.

---

## 1. What a Hybrid Project Is

A normal project file only stores the finished mesh and some print settings.
A hybrid project stores those too, but also keeps:

- the **CAD document** that describes how the part was built, so you can reopen
  it and keep editing the design later;
- an **exact geometry copy** of the part, when the CAD workspace can provide it;
- the **slice settings** for the project, including the plate layout.

The model inside is a standard mesh, so nothing is locked in: another slicer can
open the file and print it, it just ignores the CAD part.

## 2. Saving a Hybrid Project

1. Finish your design in the CAD workspace and make sure the model is on the
   build plate.
2. Choose **Export** from the file menu.
3. MakerSpell suggests the hybrid format when the project has CAD data. Keep it,
   or pick the plain 3MF format if you only want the mesh.
4. Pick a name and a folder, then save. The file uses the `.ms3mf` extension.

> **Tip:** if you keep working on the CAD design after exporting, export again.
> The saved mesh does not update by itself.

## 3. Opening a Hybrid Project

1. Choose **Open** and select your `.ms3mf` file. It is listed together with the
   other 3MF projects.
2. The model, the plates and the slice settings are restored.
3. If the file carries a CAD document, MakerSpell rebuilds the design in the CAD
   workspace.

If the file is damaged, you see a plain error message and nothing is loaded, so
a broken file can never leave you with a half-open project.

## 4. When the Mesh Is Out of Date

A hybrid project warns you when the saved mesh no longer matches the CAD
design, for example because the design changed after the last export:

- **Re-export the mesh**: go back to the CAD workspace, export again, and reopen.
- **Slice anyway**: keep the mesh that is already inside the file. Choose this
  only if you know the saved mesh is the one you want to print.

## 5. Good to Know

- Only files you saved yourself are fully trusted. MakerSpell checks every
  project file before using it and refuses anything that looks unsafe.
- The plain 3MF export is still available, and it is the right choice when you
  only need the printable model.
- Print settings travel with the project, but the printer, filament and plate
  you select in MakerSpell still have the final word before printing.
