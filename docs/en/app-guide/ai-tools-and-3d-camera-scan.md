# AI Tools Hub & 3D Camera Scan (Zero-Cloud Local Photogrammetry)

The **AI Tools** tab opens a local creation and capture workbench right inside
MakerSpell. Its flagship tool — **3D Camera Scan** — turns photos or a 4K
orbit video from your phone into a watertight, millimetre-scaled 3D mesh using
only your own devices, with no cloud upload.

## Opening the AI Tools hub

1. Look at the top workspace bar:
   **Preparation | CAD Mode | AI Tools | Preview | Network Printers**.
2. Tap **AI Tools** (it is disabled while a slice is running).
3. The hub opens with the headline **Creation & Capture Workbench** and three
   tool cards:

| Tool | What it does | Badge |
| --- | --- | --- |
| **3D Camera Scan** | Phone guided capture (LAN / mobile) with an ArUco millimetre scale and watertight `.3mf` export. | Local · Free (No AI Cloud) |
| **AI Parametric CAD** | Turns text or a blueprint into an editable B-Rep CAD model and `.STEP` file (+2 free revisions). | +2 free revisions included |
| **Image to 3D (Relief / Lithophane)** | Converts a PNG/JPG into a 3D-printable relief or lithophane heightmap. | Local |

Below the cards:

- **Quick drop strip:** drag photos, video, a blueprint, or PNG/JPG files here —
  the hub routes them to the matching tool automatically — or press **Pick
  Files**.
- **Recent Scans & Generations:** successful runs from your tools appear here.
- **Workspace strip:** quickly switch back to **Preparation**, **CAD Mode**,
  **Preview** or **Network Printers** from the hub header.
- **Back arrow:** returns to the previous workspace.

All generated meshes are auto-repaired for manifold printing.

## 3D Camera Scan: overview

Choose **3D Camera Scan** from the hub. The workbench is a two-step flow:

- **Step 1 of 2 · Capture & Dataset QA** — pair a phone or import media, print
  the calibration mat, and review frame quality and orbital coverage.
- **Step 2 of 2 · Mesh Cleanup & Export** — run the reconstruction, clean up
  the mesh and send it to the build plate.

## Step 1 — Capture & Dataset QA

### Print the A4 ArUco calibration mat

The **Printable ArUco mm-Scale Mat** card generates an A4 PDF plus a small
calibration data file:

- Press **Print PDF** and print the mat on A4 paper at **100% / actual size**
  (do not use "fit to page").
- The mat uses 30 mm markers across a 160 mm calibration ring, which lets the
  scanner convert pixels into real millimetres (about ±0.3 mm calibration
  accuracy).
- Place the object directly on the mat so the markers stay visible around it in
  every frame.

### Choose a capture source

| Source | Best for | Steps |
| --- | --- | --- |
| **Connect Phone via LAN** | Live guided capture from your phone | Press **Start LAN Pairing**, then scan the QR code with your phone camera on the same local Wi-Fi. The status reads *Local LAN bridge active · zero cloud upload*. |
| **Drop Photos / 4K Video** | Captures taken earlier | Switch to **Drop Photos / 4K Video** and press **Import Photos or 4K Video**. Use 40–80 overlapping photos or one 4K orbit video around the object on the mat. |

Nothing leaves your local network: the phone sends frames directly to your
computer over Wi-Fi.

### Capture in three rings (guided)

Walk around the object on three orbits so every side is covered:

- **15° Base Ring** — low angle around the base
- **45° Mid Ring** — middle height around the sides
- **75° Top Ring** — higher angle looking down at the top and overhangs

On the phone, the **Live Guided Scan** screen shows live badges for **AE/AF
Locked**, **Sharpness OK** and **LAN Desktop Ready**, a dome coverage gauge and
a ring summary such as `Rings: 15° ✓ · 45° 83% · 75° 62%`. Use the shutter to
capture, watch the frame counter (`48 / 60`), switch between **Photo Orbit**
and **Live 3D Mesh**, and press **Finish Scan** when all three rings are well
covered.

