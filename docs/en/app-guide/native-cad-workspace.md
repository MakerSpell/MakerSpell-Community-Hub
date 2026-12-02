# Native CAD Workspace (GPU renderer)

The CAD editor in the MakerSpell desktop app can run on a native GPU renderer
instead of the embedded browser. The native renderer draws the model with the
graphics card directly, so large multi-body assemblies stay smooth and use far
less memory than the browser-based workspace.

## What you get

- Direct GPU drawing (no browser engine, no per-tab memory overhead).
- Multicolor 3MF and STL models open with their original colors and materials.
- The same ribbon, sketch tools and history timeline you already know.
- Files you export keep their color assignments.

## When the native renderer starts

The app checks three things automatically when you press **CAD Mode**:

1. Your platform supports it (Windows, Linux, macOS desktop builds).
2. The native CAD library is present next to the application.
3. You have not switched it off in your preferences.

If all three are true, the native CAD window opens in its own frame. If any of
them fails, MakerSpell quietly opens the familiar in-app CAD workspace instead,
so you never lose access to the editor.

## Opening the native CAD window

1. Open any model in the 3D viewer.
2. Open the object tools grid and tap **CAD Mode**.
3. The native CAD window appears with your model loaded.

Closing that window returns you to the main app. You can reopen it whenever you
like; only one native CAD window can be open at a time.

## Working with colored models

1. Import a 3MF or STL file into the viewer.
2. Enter **CAD Mode**.
3. Use the appearance tools to assign a color to a body.
4. Export with **File → Export 3MF**.

The exported file keeps the colors you assigned, so slicers show the same result
you saw on screen.

## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| CAD Mode opens the in-app workspace | The native library was not found | Reinstall the app, or check that the native CAD component was included in your build |
| The native window does not appear | A window is already open | Close the existing CAD window and try again |
| The window closes immediately | The graphics driver could not create a surface | Update your GPU driver and retry |

## Tips

- Use the native window for large models; it handles millions of triangles with
  much lower memory use.
- Colors are preserved end to end: viewer → CAD → 3MF export.
- Your existing shortcuts work the same way in both renderers.
