# Multiple projects in tabs and the 3D camera scanner

This page shows how to keep several projects open at the same time with tabs, and how to turn photos or a short orbit video from your phone into a ready-to-print 3D model with the 3D camera scanner.

## Working with several projects in tabs

You can open more than one project at once. Each project stays in its own tab, so you can jump between two models or two versions of the same idea without closing your work.

### Open a project in a new tab

1. Open the project from your library or from the workspace menu.
2. Choose **Open in new tab**. The project opens in a new tab next to the tabs you already have open.
3. Each tab shows a short name for the project and a dot when there are changes you have not saved yet.

### Switch between tabs

- Tap the tab you want. The view, the selected plate and the tool you were using in that tab are restored.
- You can also switch with the tab bar above the workspace.
- Only the active tab reacts to your mouse, touch and keyboard.

### Save, close and protect your work

- **Save:** press **Save** in the active tab to keep your changes. The unsaved dot disappears when the save is complete.
- **Close a tab:** press the small close mark on the tab. If the project has unsaved changes, you are asked whether to save first.
- **Close other tabs:** use the tab menu to close all other tabs and keep only the active one. You are warned first if another tab has unsaved changes.
- **Reopen:** a closed project is not deleted. You can open it again from your library at any time.

### Limits and safety

- A project that is slicing, uploading or printing keeps a status mark on its tab so you do not close it by accident while a job is running.
- Closing a tab never stops a print that has already started. Use the print monitor to control an active job.
- The number of tabs that can stay open at once may be limited on small screens; the oldest inactive tab is closed first and its work remains safe in your library.

## 3D camera scanner

The 3D camera scanner turns a set of overlapping photos, or one smooth orbit video, from your phone into a solid 3D model. Everything happens on your own devices on your local network. Nothing is uploaded to a cloud service.

### Before you start

- Find the **3D Camera Scan** tool in the **AI Tools** tab of the workspace.
- Choose a small object with a matte, non-shiny surface and plenty of visible detail.
- Print the calibration sheet on A4 paper at **100% / actual size**. Do not choose "fit to page".
- Place the object on the sheet so the printed markers stay visible around it from every side.

### Capture the object

1. Choose how to capture:
   - **Connect phone over local Wi-Fi** for guided live capture, or
   - **Add photos or a 4K video** if you already have them.
2. Walk around the object in three slow, steady rings:
   - a low ring around the base,
   - a middle ring around the sides,
   - a high ring looking slightly down at the top and overhangs.
3. Keep the whole object and the calibration markers inside the frame. Avoid moving the object while you capture.
4. Watch the coverage guide on your phone. Take more photos where a ring shows less than full coverage.
5. Press **Finish capture** when all three rings are well covered.

### Build and clean the model

1. Review the captured frames, remove any that are blurred or show only the background.
2. Press **Build model**. The scan is turned into a closed 3D mesh and its size is set from the calibration markers.
3. Check the result from all sides. Use the cleanup tools to remove stray pieces, fill small holes and smooth rough areas.
4. If the object looks too large or too small, adjust the scale and confirm the real width or height in millimetres.

### Send the model to print

1. Press **Send to plate** to place the finished model in your current project.
2. The model appears on the active plate, ready to move, scale and rotate like any other model.
3. Continue with preview and slicing, or save the project so you can return to it later.

### Tips for better scans

- Soft, even light helps. Hard shadows and reflections confuse the scanner.
- Objects that are very thin, transparent or mirror-like are harder to scan; dust them with a matte spray or add small markers nearby when possible.
- Capture at least three rings and overlap each photo by about two thirds with the next one.
