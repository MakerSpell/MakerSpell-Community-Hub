# Device Control Panel (Camera, Temperatures & Motion)

Opening a printer from the fleet list reveals the **Two-Column Desktop Dashboard**, optimized for 1100px+ displays (and responsive single-column on mobile).

### Device Control Panel on Every Screen

The same control cockpit rearranges itself for your device. Pick a form factor to compare:

<div class="device-viewer">
<input class="dv-input" type="radio" name="dv-controls" id="dv-controls-desktop" checked>
<input class="dv-input" type="radio" name="dv-controls" id="dv-controls-tablet">
<input class="dv-input" type="radio" name="dv-controls" id="dv-controls-mobile">
<div class="dv-tabs">
<label for="dv-controls-desktop"><svg width="16" height="16" aria-hidden="true" focusable="false" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8"/><path d="M12 17v4"/></svg><span class="dv-label">Desktop</span><span class="dv-size">1280 px</span></label>
<label for="dv-controls-tablet"><svg width="16" height="16" aria-hidden="true" focusable="false" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="4" y="2" width="16" height="20" rx="2"/><path d="M12 18h.01"/></svg><span class="dv-label">Tablet</span><span class="dv-size">768 px</span></label>
<label for="dv-controls-mobile"><svg width="16" height="16" aria-hidden="true" focusable="false" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="7" y="2" width="10" height="20" rx="2.5"/><path d="M11 18h2"/></svg><span class="dv-label">Mobile</span><span class="dv-size">412 px</span></label>
</div>
<div class="dv-panels">
<figure class="dv-panel">
<img src="../../assets/screenshots/app/app-printer-controls-desktop.png" alt="Device Control Panel — Desktop" loading="lazy">
<figcaption><strong>Desktop</strong> — The live camera and the motion pad sit side by side on a wide monitor.</figcaption>
</figure>
<figure class="dv-panel">
<img src="../../assets/screenshots/app/app-printer-controls-tablet.png" alt="Device Control Panel — Tablet" loading="lazy">
<figcaption><strong>Tablet</strong> — Both halves stay visible but stack into a taller, touch-first arrangement.</figcaption>
</figure>
<figure class="dv-panel">
<img src="../../assets/screenshots/app/app-printer-controls-mobile.png" alt="Device Control Panel — Mobile" loading="lazy">
<figcaption><strong>Mobile</strong> — The panels become a single column you can scroll with one thumb.</figcaption>
</figure>
</div>
<div class="dv-hint">Layouts captured at 1280 px, 768 px and 412 px width.</div>
</div>

---

## 1. Left Column: Telemetry & Visual Monitoring

- **Live Camera Stream:**
  Automatic camera discovery finds your printer's camera in seconds (Creality, Snapmaker, Klipper/Moonraker/Crowsnest, Elegoo, FlashForge, QIDI, Anycubic, OctoPrint and Bambu), then shows a low-latency live preview so you can inspect the critical first layer without walking across your workshop. See section 3 below.
- **Active Job Card:**
  Displays current layer (`120 / 450`), remaining print time, progress bar, and model thumbnail.
- **Filament Slot Matrix:**
  Visual palette indicating every filament bay in your CFS or AMS unit, including color swatches and material types.

---

## 2. Right Column: Manual Overrides & Hardware Commands

- **Thermal Controls:**
  - **Hotend:** Quick presets (PLA 200°C, PETG 240°C, ABS 260°C) or custom target input.
  - **Heated Bed:** Bed preheating and cool-down toggles.
  - **Chamber Light:** On/off toggle for onboard LED bars.
- **Cooling Fans:**
  - Fine-tune Model Fan, Auxiliary Fan, and Rear Exhaust Fan speeds (0–100%).
- **XYZ Jog & Homing:**
  - Circular jog wheel for X/Y movements and vertical Z buttons.
  - Step distance selectors: `0.1 mm`, `1 mm`, `10 mm`, and `100 mm`.
  - Center **Home All** or axis-specific homing commands.
  - *Safety Lock:* Motion controls are automatically disabled while printing to avoid toolhead collisions.
- **Local Storage Browser:**
  - View stored G-code files on the printer eMMC/SD card, delete old prints, or start reprints.

---

## 3. Universal Printer Camera Auto-Discovery & Retry

You do not need to type a camera address. As soon as you open a printer's
control panel, MakerSpell looks for its camera automatically and shows how the
search is going:

- **Works across printer families:** Creality K1 / K2 / Hi series, Snapmaker U1,
  Klipper / Moonraker / Crowsnest, Elegoo, FlashForge, QIDI, Anycubic, OctoPrint
  and Bambu Lab printers. Different camera formats (streams, snapshots and web
  cameras) are tried for you in turn.
- **Live progress:** while it works, the camera card says *"We're trying to
  connect to the printer camera. Testing method X of Y."* so you can see the
  search is active.
- **Remembers the working camera:** once a camera connects, MakerSpell remembers
  it. Next time you open the app or restart it, the same camera reconnects
  without starting a fresh search from scratch. A brief network hiccup during a
  print does not erase the remembered camera; only repeated failures trigger a
  new search.
- **One-click Retry:** if the printer temporarily disconnects or the camera
  cannot be loaded, a **Retry** button appears in the camera card and error
  overlay. Press it to start a fresh search without leaving the screen.
- **Manual fallback:** choose **Stop and enter manually** while searching, or
  **Enter camera address** afterward. Enter an HTTP/HTTPS address (for example
  `http://192.168.1.50:8080/?action=stream`) and press **Test address**.
- **Something still wrong?** Use **Report problem** to send the camera details
  to the MakerSpell team.

> **Good to know:** camera discovery only looks for a video feed. It never
> starts a print and does not change Safe-Mode rules.

### Camera troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| Camera card says "Testing method X of Y" for a while | MakerSpell is trying the known camera methods for this printer | Wait for the search to finish; it usually takes a few seconds |
| "Camera could not be loaded." | The printer camera answered but the feed failed | Press **Retry**; if the printer was off, switch it on and retry |
| "None of the known camera methods worked." | No automatic method matched this printer | Press **Retry** once the printer is awake, or choose **Enter camera address** |
| Camera worked before, now it is missing | The printer was disconnected or its camera address changed | Wake the printer, then press **Retry** to search again |
| Want to use a different camera address | You have a custom camera URL | Choose **Enter camera address**, type the address and press **Test address** |

---

## 4. Redesigned Single-Row Header, Fleet Strip, Live Camera HUD & Z-UP Thumbnails

### Single-row Printer Control header and fleet sidebar strip

- **Single-row header:** printer name, connection state, and primary status actions now sit on one clean horizontal row at the top of Printer Control, freeing vertical space for the camera and temperature cards.
- **Quick fleet sidebar action strip:** the fleet sidebar on the left includes a compact **quick action strip** so you can switch between printers or run common fleet actions (such as refresh status or open controls) with one click without losing your place.

### Live Camera HUD

A compact heads-up overlay (**HUD**) sits on the camera feed for at-a-glance status and controls:

- **LIVE badge:** a colored live indicator shows when the video stream is actively playing versus reconnecting or offline.
- **Quick reconnect:** use the HUD reconnect control to re-establish a stalled camera stream in one click without closing the panel.
- **Fullscreen view:** press the HUD fullscreen button to expand the camera to a large view while inspecting a critical first layer, and exit fullscreen to return to the dashboard.

### Automatic camera memory and single-discovery

- **Remembers the best camera:** once a working camera address is confirmed, MakerSpell saves it for that printer and reconnects directly on the next visit.
- **Single discovery pass:** instead of running overlapping searches, the app runs **one** clean discovery pass per printer session. Manual **Retry** simply starts a fresh single pass when you ask for it.

### Z-UP 3/4 isometric G-code thumbnails on printer screens

G-code files sliced and sent from MakerSpell now include **Z-UP 3/4 isometric thumbnails** oriented upright (Z-up) in three-quarter view. When you browse files on your printer's own screen (or in its local storage list), the embedded preview shows the model standing in its real print orientation rather than a flat top-down outline, making it much easier to identify the right file on the machine.