# Filament Vault & Smart Spool Inventory

The **Filament Vault** is your filament reference library and your spool
cupboard in one place. It helps you pick the right starting settings for a
brand before you slice, then keeps track of how much filament is left on every
spool at home or in the shop.

Open the Filament Vault from the app’s tools menu. It has two main tabs:

- **Filament Catalog** — a searchable library of ready filament profiles
- **My Spools** — the spools you actually own, with weight, value and moisture
  status

## Searching the Filament Catalog

The catalog ships with **316+ filament profiles** from global brands and
Turkish local brands — including **Porima, Uzaras, ABG Filament, Filameon,
Microzey, Valment, FK Filament** and **Elas 3D**, plus well-known international
brands such as Bambu Lab, eSUN, Polymaker, SUNLU, Overture, Elegoo, COEX 3D, FusRock, GreenGate3D and more.

Use the search box to look up a profile by brand, material, colour name or
barcode. Quick filter buttons let you narrow the list:

| Filter | Shows |
| --- | --- |
| **All** | Every profile in the catalog |
| **TR Brands** | Turkish local brands only |
| **PLA** | PLA and PLA-based profiles |
| **PETG** | PETG profiles |
| **ABS/ASA** | ABS and ASA profiles |
| **TPU** | Flexible TPU/TPE profiles |
| **PA/CF** | Nylon and carbon-fibre-reinforced materials |
| **Other** | Everything else, such as PVA or specialty materials |

Each card shows the brand, material, colour, nozzle and bed temperatures,
maximum volumetric speed and drying advice. Verified brands carry a verified
badge so you can see who published the profile.

### One-click Apply to Slicer

When you find the filament you are holding, press **Apply to Slicer** on its
card. The profile values are copied straight into the Slicer’s filament
settings:

- Nozzle temperature (and first-layer nozzle temperature)
- Bed temperature for hot and textured plates
- Flow ratio
- Maximum volumetric speed
- Fan minimum and maximum percentage
- Pressure advance, where the profile provides it
- Filament density and diameter

Values are checked against safe physical limits before they can be applied, so
a typo in a profile cannot push your printer to an unsafe temperature.

> **Tip:** catalog values are a strong starting point, not a calibration.
> Every printer and nozzle is slightly different — run a temperature tower or
> flow test when you switch to a new brand for the best surface finish.

## Building your Smart Spool Inventory

The **My Spools** tab tracks the spools you own. At the top you can see four
summary numbers at a glance: **Spools** (count), **Remaining** (total filament
left), **Total Value** (what is left in money) and **Alerts** (spools that need
attention).

### Adding a spool

- **Add to Stock** — start from a catalog profile. Choose the filament, colour,
  initial net weight (usually 1 kg), empty spool tare weight, purchase price
  and storage location. The spool is created with the catalog’s print settings
  attached.
- **Add Custom Spool** — for a filament that is not in the catalog. Enter the
  brand, material, colour, weight and tare yourself.

You can filter your own spools with the same quick buttons (All, TR Brands,
PLA, PETG, ABS/ASA, TPU, PA/CF, Other) or search by brand, material or colour.

### Kitchen-scale weighing with Tare

You do not have to guess how much is left. Use a normal kitchen scale:

1. Place the spool on the scale and note the **gross weight** shown.
2. In your spool’s menu choose **Weigh (Tare)** and enter that gross weight.
3. The app subtracts the spool’s **empty spool tare** (the weight of the empty
   plastic reel) and updates the remaining net filament weight.

The result is always kept between zero and the spool’s original net weight, so
a mistyped number cannot create impossible amounts.

> **Good to know:** for the most accurate tare, weigh one empty reel of the same
> brand once and use that number. Tare values vary between cardboard and
> plastic reels, typically around 190–250 g.

### Remaining metres, value and usage

Each spool shows:

- **Remaining weight** in grams and a fill percentage
- **Remaining length** in metres, calculated from the remaining weight using
  the filament’s diameter and density
- **Remaining value** in your purchase currency, calculated from the price you
  paid and the grams still on the reel

When you finish a print, use **Use / Deduct** to subtract the grams used. The
deduction is capped at what is actually left and is saved to that spool’s usage
history, so you can see where your filament went.

### Low-stock warnings

Each spool has a low-stock threshold, defaulting to **100 g**. When the
remaining weight drops to or below that threshold, the spool triggers a
low-stock alert and appears in the **Alerts** summary so you know it is time to
reorder before a big job.

## Moisture risk and drying guide

Moisture is the enemy of clean prints: wet filament pops, strings and loses
strength. The Vault watches how long each spool has been open and warns you
when its risk rises.

Each spool shows a moisture risk of **Low**, **Medium** or **High**. Sealed
spools and spools stored in a dry box always stay **Low**. For an open spool,
the risk grows with time since it was opened or last dried, depending on how
hygroscopic the material is:

| Material group | Risk becomes Medium after | Risk becomes High after |
| --- | --- | --- |
| **PA / Nylon, PVA, TPU / TPE** (highly hygroscopic) | 7 days | 14 days |
| **PETG, ABS, ASA** (moderately hygroscopic) | 14 days | 30 days |
| **PLA** | 60 days | — |
| **Other materials** | 45 days | 90 days |

When you dry a spool, press **Mark Dried** to record it. The moisture clock
resets to today and the risk returns to Low, so the status stays accurate.

### Drying reference

Use the drying values saved with each spool as a starting point. Always follow
the filament manufacturer’s own datasheet if it gives different numbers.

| Material | Suggested drying temperature | Suggested drying time |
| --- | --- | --- |
| **PVA** | 80 °C | 8 hours |
| **PA / Nylon** | 70 °C | 8 hours |
| **PETG, ABS, ASA** | 65 °C | 4 hours |
| **TPU / TPE** | 60 °C | 4 hours |
| **PLA and other materials** | 45 °C | 4 hours |

> **Important:** never dry above the material’s safe temperature and never put
> filament in a kitchen oven you also cook food in. Use a dedicated filament
> dryer or a heat-controlled dry box.

## Print feasibility for the active job

Before you commit a long print, the Vault can compare the active job’s
filament requirement with a spool’s remaining weight:

- If the spool has enough filament, the job is marked **feasible** — go ahead.
- If it is short, the Vault shows a warning with the **shortfall** in grams, so
  you can pick a fuller spool or add stock before the printer stops halfway.

This is especially useful for large orders and overnight prints where running
out mid-print would waste both filament and time.

## Backing up and importing with Spoolman

Use **Import / Export** on the My Spools tab to move your inventory:

- **Export JSON** — saves all your spools, usage history and settings as a
  backup file you can keep safe or move to another computer.
- **Import Spoolman JSON** — reads a Spoolman export file and turns its spools
  into MakerSpell inventory. It understands Spoolman’s remaining and used
  weights, spool tare, dry-box status, purchase data, barcode and low-stock
  threshold, and fills in sensible drying defaults by material when they are
  missing.

Your inventory stays on your own device; importing is a deliberate action you
start yourself.

## Brands publishing official settings

Filament makers can now publish their official print profiles directly to the
Vault:

- **For brands and suppliers:** visit
  [makerspell.com/filament-partners](https://www.makerspell.com/filament-partners),
  register a supplier profile and publish profiles one at a time or in bulk.
  Publishing is instant, but every profile is checked against **physical safety
  bounds** first — nozzle, bed and chamber temperatures, flow ratio, maximum
  volumetric speed, density, diameter, net weight, tare and drying values that
  fall outside safe limits are rejected before they go live. Registered brands
  receive a verified badge and direct attribution on every profile card.
- **Community reporting:** if a published profile looks wrong for your printer
  or material, report it from its card. Reports are reviewed and help keep the
  catalog trustworthy.
- **For makers:** browse the public directory at
  [makerspell.com/filaments](https://www.makerspell.com/filaments) to compare
  profiles, check temperatures, tare and drying guides, and copy a ready profile
  for Orca or MakerSpell.

## Troubleshooting

| Symptom | What it means | What to do |
| --- | --- | --- |
| My filament brand is not in the catalog | No profile has been published for it yet | Use **Add Custom Spool** and enter its settings yourself, or check the public directory at makerspell.com/filaments |
| Weighed weight looks too high or too low | The empty spool tare does not match your reel | Weigh an empty reel of the same brand and update the spool’s tare, then weigh again |
| Remaining length in metres seems off | Diameter or density is different from the catalog | Edit the spool and correct the diameter or density |
| Spool is marked High moisture but I just opened it | The opened date or last-dried date is old or missing | Edit the spool dates or press **Mark Dried** after drying it |
| Apply to Slicer did not change anything | No filament slot was selected or the values are already in use | Open the Slicer filament settings, select the right filament slot and apply again |
| Imported Spoolman file is empty | The file has no spool entries in a supported layout | Export fresh JSON from Spoolman and import it again |
| Low-stock alert fires too early | The threshold is higher than you want | Lower the spool’s low-stock threshold |

## Tips

- Weigh spools every few prints instead of trusting the slicer’s estimate; it
  keeps your remaining metres and value figures honest.
- Keep open PETG, TPU, ABS, ASA and Nylon in a dry box and press **Mark Dried**
  whenever you take one out of the dryer.
- Use **Export JSON** before a big reorganisation so you can always restore
  your inventory.
- Apply a catalog profile first, then fine-tune with your own temperature tower
  results.
