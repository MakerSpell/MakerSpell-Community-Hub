# Launch Readiness Checklist (Developer Tools)

The Launch Readiness Checklist is a built-in sign-off screen for developers and testers preparing a build for release. It gathers every check that must pass before launch into one list, runs the automated ones for you, and keeps your manual notes in one place.

> [!IMPORTANT]
> The checklist lives under **Settings → Developer Tools** and is intended for **debug and internal builds**. It is not part of the everyday editing experience, so do not expect to find it in a store-installed copy of the app.

---

## 1. Opening the Checklist

1. Run a **debug or internal build** of the app.
2. Open **Settings**.
3. Go to **Developer Tools** and click or tap the **bug icon**.
4. Choose **Launch Readiness Checklist**.

The checklist opens full screen. Close it with the back action to return to Settings exactly where you left it.

---

## 2. What Is Inside

The checklist contains **14 verification items**, split into two kinds:

- **8 automated checks** — run for you by a single command, and report real pass/fail.
- **6 manual sign-off checks** — behaviour that needs a person to confirm it.

### Automated checks

These are exercised for real when you run them; their result comes from an actual execution, not from someone ticking a box.

- **CAD parity & ABI**
- **Rust unit suite**
- **Aider orchestrator suite**
- **Flutter static analysis**
- **CAD & printer hardware safety suite**
- **Editor Debug Hub wiring**
- **Wiki sitemap SEO**
- **22-language translations parity**

### Manual sign-off checks

These need eyes and hands on the build. Mark each one yourself once you have verified it.

- **Lemon Squeezy / Polar checkout & entitlement sync**
- **Creality K1 / Snapmaker U1 verified print lifecycle**
- **Unverified printers strict UPLOAD_ONLY Safe-Mode**
- **Android cold boot**
- **Marketplace order sync**
- **EN/TR docs parity**

Every item carries the same information:

- **Expected result** — what correct behaviour looks like.
- **Steps** — the short sequence to perform, in order.
- **Status chips** — **Untested**, **Pass**, **Fail**, **Blocked**.
- **Note** — a free-text field for anything the formal fields do not capture.

---

## 3. Running the Automated Checks

On **desktop**, press **Run Auto Checks** at the top of the checklist. Every automated item is executed in turn and reports back its own pass or fail.

If you prefer a terminal, run the same set with:

> `node tools/launch-readiness-runner.mjs`

What this means for you as a tester:

- **Automated items** have already been exercised on this build. Their pass/fail is trustworthy because it comes from an actual execution.
- **Manual items** are the remainder — behaviour that needs a person to judge it. These are the ones worth your time.
- If an automated item fails, it is a real defect: do not re-classify it by hand, report it.

> [!TIP]
> **Run Auto Checks** only touches the automated items. Any comments or statuses you have written on manual items are **preserved**, so you can re-run the automated set as often as you like without losing your sign-off work.

---

## 4. Working Through the Items

### Filter the list
Use the filter chips at the top to narrow the list to what you need:

- **All** — every item.
- **Failed** — items currently marked *Fail*.
- **Untested** — items with no status yet.
- **Passed** — items currently marked *Pass*.
- **Manual** — only the manual sign-off items.

### Record a result
For each item: read the expected result, follow the steps, then tap the status chip that matches what you saw. Changing a chip overwrites the previous status.

Use **Blocked** when you cannot judge an item — for example a printer is offline, or a dependency is unavailable. Blocked items count as tested but are not counted as passes.

### Add a note
Use the **Note** field under any item to record a hunch, a screenshot reference, or a reproduction detail. Notes **autosave locally** as you type, so you can close the checklist, restart the app, or continue the next morning without losing them.

---

## 5. The Action Buttons

**Run Auto Checks** — described above; runs the automated items and leaves your manual work untouched.

**Copy Markdown Report** — copies a **markdown table** to the clipboard containing every item with its title, status and note. Paste it straight into a ticket, a pull request description, or a chat message. This is the fastest way to hand a tester's result to a developer.

**Reset** — clears every status and every note. A confirmation prompt appears first, because the reset cannot be undone. Use it when starting a fresh pass on a new build.

> [!TIP]
> Copy the report to the clipboard *before* resetting. The checklist keeps a single session, so a reset discards the evidence of the previous pass.

---

## 6. Session Persistence

Your progress is saved **on your device only**, so you can close the checklist, restart the app, or continue later without losing statuses or notes.

- A single session is kept; there is no history of previous runs.
- Nothing is uploaded — the report exists only in your clipboard once you copy it.
- **Reset** is the only way to clear progress early. Clearing the app's local data also removes it.

---

## 7. Troubleshooting

**The bug icon is missing.**
You are almost certainly running a release build, or an app installed from a store. The checklist is debug-only by design.

**Run Auto Checks did nothing.**
The automated set runs on desktop. On other platforms, use the terminal command instead, or mark the automated items as *Blocked* and explain why in the note.

**My manual notes disappeared.**
Notes are preserved across **Run Auto Checks**, but a **Reset** or a manual data reset clears them. Copy the report from the previous pass beforehand if you need the record.

**Copy Markdown Report did nothing.**
Some desktop environments silently refuse clipboard writes when the app is not focused. Click inside the checklist first, then press the button again. If the report is long, confirm the paste succeeded before closing the checklist.

**An item does not apply to my setup.**
Mark it **Blocked** and explain why in the note — that is exactly what the chip and the note field are for.
