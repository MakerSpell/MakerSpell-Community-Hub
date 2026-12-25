# Fast Local Network Printer Discovery: Watching the Scan Happen

Finding your printers should take seconds, not guesswork. When you start a
scan, MakerSpell listens on your local network, checks every device that
answers, and shows you live progress as each scan stage completes. Printers
appear in your list as soon as they are found and confirmed — there is no long
wait for the whole scan to finish first.

This guide explains how to start a scan, how to read the live progress, and
what the result means for verified and community printers.

## Before you scan

1. Switch your 3D printer on and let it finish starting up.
2. Make sure the printer is connected to the **same Wi-Fi or Ethernet network**
   as this computer or phone.
3. On the printer's own screen, check that the network connection looks
   healthy — a steady connection icon, not an error message.

---

## Starting a scan

1. Open the **Network Printers** screen from the navigation menu.
2. Press **Scan / Refresh**.
3. Watch the scan-stage progress under the button. Each stage lights up as it
   completes, and each printer that is found joins the list right away.
4. When the progress finishes, every printer found on your network is listed
   with its connection indicator. A green indicator means the printer is
   online and ready.

> **Tip:** you can use the app while a scan runs. Printers already in your
> list stay available, and new finds simply appear alongside them.

## Reading the live scan stages

The progress is split into plain stages, so you always know what is
happening. You do not need to understand how discovery works under the hood —
just watch the stages move:

| Stage | What you see | What it means |
| --- | --- | --- |
| **Listening** | The first stage lights up and the scan begins | MakerSpell is asking your local network which printers are awake and reachable. |
| **Checking devices** | Found devices start appearing in the list one by one | Each device that answers is being checked and matched to your saved printers, so a printer keeps its identity even if its network address changed. |
| **Confirming ready printers** | Connection indicators turn green as printers are confirmed | A printer has answered and is ready to use. Verified printers are fully ready; community printers are listed in safe upload-only handling (see below). |
| **Done** | The progress completes and the scan button is free again | The scan is finished. Anything not in the list was not reachable on this network right now. |

If your network is quiet, the whole scan is usually over in a few seconds. On
a busy network with many devices it can take a little longer — the stages
still show you exactly where things stand.

For adding a printer manually by network address, and for what happens when
addresses change after a restart, see
[Connecting & Discovering Network Printers](connecting-printers.md).

## Verified printers and community printers

MakerSpell treats printers in two groups, to protect your hardware:

| Group | Examples | What happens after discovery |
| --- | --- | --- |
| **Verified printers** | Creality K1 series, Snapmaker U1, Creality Hi Combo | Fully supported. Once connected, sending a print can start directly from MakerSpell. |
| **Community printers** | All other local network printers | Found and listed just the same, but kept in **Upload Only** safe mode (see below). |

## Safe-Mode Upload Only, explained

For every printer outside the verified group, MakerSpell works in
**Upload Only** safe mode:

1. Your sliced file is transferred to the printer's own storage, wirelessly,
   exactly as usual.
2. Nothing starts on the printer by itself.
3. You walk to the machine and start the print on its own screen, as you
   normally would.

This is deliberate. A new or community printer has not been verified in the
field, so the final start always stays in your hands at the machine. The
file transfer itself works the same way for every printer — only the final
start step differs. See
[Safe-Mode Hardware Safety Protocol](../printers/safe-mode-protocol.md) for
the full safety rules.

> **Good to know:** discovery speed never changes this behaviour. A community
> printer found in the first second of a scan is still upload-only until you
> start the print on the machine.

## If a printer does not appear

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| The list stays empty after the scan | The printer is off, asleep, or on a different network | Switch the printer on, wake it, and confirm it shares the same Wi-Fi or Ethernet network as this device |
| Some printers appear, one does not | That printer is reachable only intermittently, or its network replies are being blocked | Move it closer to the router, keep it awake during the scan, and run the scan again |
| The scan seems stuck on a stage | A busy network, or a device answering very slowly | Wait until the stages finish — a slow device does not block the stages for the others |
| A printer appears, then disappears | It went to sleep or lost its connection | Wake the printer and let it reconnect, then scan again; your saved settings are kept |
| A previously saved printer is missing | Its network address changed and it has not answered yet | Make sure it is on and on the same network, then scan again — MakerSpell matches it back to your saved printer automatically |
| Nothing is found on a guest or isolated network | Guest networks usually keep devices apart from each other | Join the printer's normal network (not the guest network), then scan again; or add the printer manually — see the connecting guide linked above |

## Tips

- Run a scan whenever a printer seems missing; it is fast, and your saved
  printers are matched automatically.
- Keep printers awake during the scan for the quickest result.
- If a community printer is listed but does not start by itself, that is
  safe mode working as intended — start the print on the machine.
- Add a friendly name to each printer the first time you save it, so a long
  list stays easy to read.
