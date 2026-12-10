# The Rust Viewport: What Changed and What to Expect

MakerSpell's 3D editor now draws models with a native engine (Rust) instead of a web page inside the app. For you the important part is not the technology — it is that the editor behaves the same everywhere, and that when something goes wrong you are told about it instead of staring at a blank screen.

## What you will notice

- **The same editor on phone and computer.** Moving, rotating, scaling, cutting, measuring and arranging models work the same way on Android, Windows and desktop. The tool order follows the familiar desktop slicer layout, so muscle memory from OrcaSlicer carries over.
- **Faster, steadier previews.** The editor re-renders only when something actually changes, and very large windows are capped at a sensible resolution so the app stays responsive.
- **No more phantom toolbar clutter.** Debug-only buttons no longer appear in the released app, and toolbar labels are shown in your language.

## Which platforms are supported?

The native viewport has been verified on **Windows** and **Android**. Other platforms (macOS, Linux, iOS) are planned and will use the same engine; until they are verified, those builds may still open the legacy viewer.

## If the viewport cannot start

On some devices the native engine may fail to load (missing or outdated system components, no usable graphics device, or a version mismatch). In that case MakerSpell does **not** show a blank screen. Instead you see a short notice explaining what happened, with a **"Use legacy viewer"** button that switches you to the previous editor for that session. Nothing is lost: your models, plates and settings are untouched, and you can return to the native viewport by reopening the editor.

A setting from older versions ("use the experimental Rust viewport") is now obsolete. It is ignored: the app always tries the native engine first, and only falls back when the engine genuinely cannot run or when you explicitly choose the legacy viewer from the notice.

## Performance note

On a typical desktop the native editor renders a frame in well under a tenth of a second (about 11 ms at 1414×848 on the reference machine), which is comfortably inside a smooth 30 fps budget. Very dense models (millions of triangles) will still be heavier — that is a property of the model, not of the device.

## Known limitations (being worked on)

- Support and seam painting performed in the new editor is not yet carried into the sliced file. Until that lands, paint supports/seams in the slicer you slice with, or expect them to be regenerated from settings.
- A few arrangement options (auto-rotate while arranging, whole-plate auto-orient modes) are not yet available natively and are reported as unsupported instead of being silently ignored.
