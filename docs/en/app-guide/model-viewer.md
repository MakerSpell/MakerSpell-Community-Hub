# 3D Model Viewer, Plate Layout & Color Painting

The MakerSpell desktop and mobile client features a high-performance 3D canvas supporting STL, 3MF, and OBJ files.

---

## 1. Navigation & Camera Controls

- **Orbit (Rotate):** Left-click and drag (or one-finger drag on mobile) to inspect your model from any angle.
- **Pan:** Right-click and drag to move the model across the virtual build plate.
- **Zoom:** Mouse scroll wheel or two-finger pinch to zoom in on intricate overhangs.
- **Build Plate Grid:** Visual millimeter grid matching your printer's physical dimensions.

---

## 2. Transforming & Plate Placement

- **Auto-Center:** Quickly centers the model on the build volume.
- **Precision Move & Rotate:** Use the responsive transform toolbar to translate (X, Y) and rotate (X, Y, Z). Input fields feature OrcaSlicer and CAD-standard color-coded axis badges (Red = X, Green = Y, Blue = Z) and auto-adapt to mobile, tablet, and desktop screens without horizontal clipping.
- **Scaling:** Scale uniformly with the lock toggle or enter exact millimeter dimensions for X, Y, or Z independently.
- **Lay Flat:** Click any planar surface of your model to immediately snap it flat against the print bed for optimal bed adhesion.

---

## 3. Multi-Color Painting Tool

For multi-material setups:
- Select the **"Paint"** brush from the top toolbar.
- Choose a target color matching your loaded filament slots.
- Use **Sphere Brush**, **Triangle Fill**, or **Angle Detection** to paint distinct features.
- Color designations are automatically preserved when slicing into multi-tool G-code.

---

## 4. Object Hierarchy & Filament Color Assignment

The persistent Object Hierarchy panel provides full inspection and organization of plates, objects, and individual assembly parts:
- **Dedicated Toggle:** Open or collapse the hierarchy sidebar from the top navigation bar at any time without squeezing the 3D scene.
- **Filament Badge & Color Picker:** Each object and part displays a numbered filament badge matching its assigned extruder slot and color swatch.
- **Selecting Filaments:** Click the filament badge next to any object or part to open the filament selection menu. Choose from your loaded project filaments (e.g. Filament 1, Filament 2) to instantly update the model's appearance and multi-material toolpath assignments.
- **Independent Part Customization:** In multi-part assemblies, each sub-part can be assigned a different filament slot independently for clean multi-color printing.
- **Visibility & Focus:** Toggle individual part visibility with the checkbox or click the focus button to center the camera on any model or plate.
- **Context Actions & Right-Click Menu:** Right-click anywhere on an object or sub-part row—or click the 3-dots menu button on the right—to open the full CAD action menu:
  - **Quick Operations:** Clone (`Ctrl+K`), Delete (`Del`), Copy (`Ctrl+C`), Paste (`Ctrl+V`), Center (`F3`), and Mirror along X, Y, or Z.
  - **Model Repair & Simplification:** Run automatic mesh diagnostics or decimate dense geometries directly from the list.
  - **Change Type:** Convert any geometry or sub-part into a **Part**, **Modifier**, **Negative Part**, **Support Blocker**, or **Support Enforcer**.
  - **Per-Object Modifier Settings:** When a modifier is added or assigned, an informative reminder prompts you to open the **Objects** tab in the Print Settings panel to configure custom infill, wall thickness, or speed overrides specifically for that volume.

---

## 5. Support & Seam Painting (Precision Brush Subdivision)

For custom support generation and seam placement:
- **Circle & Sphere Brushes:** Dynamic triangle subdivision splits mesh facets at the brush boundary down to your chosen pen size. This allows smooth, crisp circular brush strokes on low-poly and CAD models without selecting whole polygonal faces.
- **Support Enforcers (Green):** Mark critical overhangs, bridging areas, or complex details where support pillars must be generated.
- **Support Blockers (Red):** Exclude areas like internal channels, fine threads, or cosmetic faces where supports should be prevented.
- **Orientation Culling:** The Circle brush respects surface curvature and angle thresholds, painting only facets facing the camera without bleeding onto perpendicular walls.
- **Slicing Fidelity:** Subdivided paint facets serialize directly into standard 3MF support attributes (`paint_supports`), ensuring exact 1:1 support generation in OrcaSlicer, PrusaSlicer, or Bambu Studio.
