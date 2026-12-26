# Shop Operations Command Center & Shipping Label Studio

If you sell 3D prints across marketplaces, your day has two halves: keeping every store, order and customer question under control, and getting finished parcels out the door correctly. The **Shop Operations Command Center** gives you one desktop-style cockpit for the first half, and the **Shipping Label Studio** turns the second half into a few clicks — including printing four separate orders on a single A4 sheet.

This guide is written for print-on-demand sellers and 3D printing service providers. You do not need any technical knowledge to follow it.

---

## 1. Opening the Command Center

Open the **Shop Hub** from the main navigation. On desktop, tablet and phone you land on the **Shop Command Center**, with a clear overview of everything that needs attention.

The desktop layout has three areas:

- **Left navigation rail:** **Overview**, **Orders**, **Products & Catalog**, **Price Formulas**, **Stores**, and **Team & Vault**. Tap any entry to jump straight to that workspace.
- **Centre command column:** the KPI bar, the order command card, store health, price formulas, shared drafts and the Drive Vault card.
- **Top bar actions:** **Sync All** to refresh every connected store, plus quick shortcuts for orders, price formulas, listing a model and help.

On phone, the same information is condensed into a horizontal KPI strip, quick actions and the Team & Vault card, with the same navigation reachable through the menu.

---

## 2. Reading the KPI Bar

The KPI bar is the health check for your whole shop. It has four cards in one row:

| KPI card | What it shows | What to do with it |
|---|---|---|
| **Connected Stores** | How many stores are linked, and how many marketplaces are supported. | Tap to manage connections. Add a store to widen your reach. |
| **Store Orders** | The live number of orders in your queue, with the caption *Live order queue*. When empty it shows *No orders yet*. | Tap to open the order queue and start fulfilling. |
| **Customer Inbox** | Customer questions and return requests waiting for an answer. It shows *All caught up* when nothing is pending. | Tap to review the inbox and reply before a buyer escalates. |
| **Drafts & Quota** | Shared listing drafts and your publishing allowance, shown as *X of Y slots left*, *Unlimited publishing* or *Sign in to publish*. | Tap to continue drafts or check your remaining publishing room. |

> **Tip:** glance at the KPI bar every morning after Sync All. A green inbox and a clear order count tell you the shop is healthy before you start the printers.

---

## 3. Multi-Marketplace Order Queue & Urgent Alerts

The Command Center pulls orders from every connected store into one queue, so you are not logging into a different seller panel for each marketplace.

### Syncing orders

- Press **Sync All** (or **Sync All Stores**) in the top bar or order card to fetch the latest orders from all connected stores at once.
- Individual store cards also offer their own **Sync** action.
- Order cards show the customer, product variants, quantity, material preferences, due dates and status.

### Order stages

Orders move through clear production stages:

**Pending → Printing → Quality Check → Shipped**

When a saved print job exists for a product, **Dispatch to Printer** routes it to an idle machine in your farm. When the print finishes, the order status updates automatically and you receive a completion notification.

### Urgent alerts

The Command Center is designed to surface what needs action first:

- **Store health:** a store that loses its connection or needs new credentials is flagged **Needs attention** in the Connected Stores / Store health area.
- **Pending inbox:** an open customer question or return request keeps the Customer Inbox KPI highlighted and tappable.
- **Quota warnings:** when publishing slots are running low, the Drafts & Quota card shows the remaining count instead of *Unlimited publishing*.
- **Urgent orders:** orders with the nearest due dates and unstarted production appear at the top of the queue card and order list so they are handled first.

---

## 4. Store Vault Sync & Team Sharing

Your shop data is precious, and a single laptop failure should never take your store connections or pricing formulas with it.

### Drive Vault

The **Drive Vault** card manages an encrypted archive of your shop data:

- It stores your connected stores, their connection credentials, your price formulas and your shared drafts in an encrypted vault.
- When connected, the card confirms that the encrypted archive is synced to Google Drive.
- When offline, it shows **Connect Google Drive to sync your encrypted Shop vault** and offers a **Sync vault to Drive** action.
- Press **Sync vault to Drive** after making important changes to push the latest encrypted copy to your Drive.

### Team & Vault

Open **Team & Vault** from the left rail to work with a team:

- Invite teammates so they can see the same stores, encrypted credentials, pricing and drafts.
- Share by QR invite: anyone who scans it while signed in can join your shop team, and credentials and pricing sync through the encrypted vault.
- Model files stay in your visible MakerSpell Library folder on Drive; only your vault data is shared.
- Backup and recovery: the vault shows your latest backup. Restoring a backup merges back stores and products that were deleted since that recovery point and syncs them to your team. If a backup was made on another device, MakerSpell warns you to recover the device key first so nothing recoverable is overwritten.

---

## 5. Profit Calculator & Price Formulas

The **Price Formulas** workspace is your margin calculator. You can keep a separate formula for each marketplace because fees and commissions differ from store to store.

- **Default formula:** the classic Trendyol-style calculation. It starts with filament cost, packaging, shipping, platform fee and commission, then adds your target profit to reach a final sale price.
- **Per-store formulas:** create or duplicate a formula for a marketplace, adjust the costs, commission and target margin, and the final sale price recalculates.
- **Apply scope:** a formula card tells you how many connected stores it applies to. Set up a formula before connecting stores if you want consistent pricing from day one.
- **Manage formulas:** open **Price Formulas** from the left rail, the top bar or the formula card to edit, select or review all your formulas.
- **Draft pricing:** when you list a model or continue a draft, select which formula should price it so every published product already carries a healthy margin.

> **Tip:** connect your real filament price, packaging cost and shipping average once, then let the formula protect your profit on every order automatically.

---

## 6. Opening the Shipping Label Studio

You can generate labels for one order or for a whole batch.

1. Open **Store Orders** from the Command Center KPI bar, the order command card or the left rail.
2. **Single order:** open an order and choose **Print Shipping Label / Slip** (short button: **Shipping Label**).
3. **Batch:** switch the order list into selection mode, tick two or more orders, and choose **Batch Print Labels (N)**. The studio hint reminds you to select two or more orders for a batch sheet.

The **Print Shipping Label Studio** opens. It always produces crisp monochrome output ready for a thermal printer or an ordinary A4 printer, and you can preview before printing.

### Layout on desktop and phone

- **Desktop:** a two-pane split view — live paper preview on one side, the customization panel on the other. An order strip lets you switch which order is shown, with a caption such as **Previewing 3 of 5 · Order #TR-9003**.
- **Phone and tablet:** two tabs, **Preview** and **Customize**, so the paper stays large and readable.
- **Batch hint:** shows **X orders · Y A4 sheets (4 per page)** so you know exactly how much paper the batch will use.
- **Actions:** the main button reads **Print Label** for one order or **Print N Labels** for a batch; **Export PDF** saves the file, and the PDF can be shared on every platform.

---

## 7. The Four Label Templates

Choose the template that matches your printer and your packing style. All four are selectable from the **Label Template** section and update the live preview immediately.

| Template | Paper | Best for | What is on it |
|---|---|---|---|
| **100x150 Thermal Carrier Classic** | 100×150 mm thermal label | Everyday single parcels on a direct thermal printer. | Carrier-first layout with large routing, destination and ship-to blocks, compact product pick strip and essential order details. |
| **100x150 Compact Thermal Pro** | 100×150 mm thermal label | Fast packing lines that want a structured, scannable grid and packer checks. | Compact grid layout with sorting blocks, service details, 3D care icons and packer QC checkboxes. |
| **A4 Packing Slip + Label** | A4 sheet | Orders that travel with paperwork inside the box. | Shipping label on the top half, packing slip with 3D care guide, thank-you note and optional customer message on the bottom half. Folds cleanly as a 2-Fold A5 half page or a 4-Fold A6 pouch slip. |
| **A4 4-Up — 4 Separate Orders on 1 A4 Sheet** | A4 sheet | Batch fulfillment when you want to save paper. | A 2×2 grid of four complete, separate orders per page with clear cut guides. Five orders print as two A4 sheets; the remaining slot is marked as an empty slot. |

> **Note:** the three single-order templates print one page per order. The **A4 4-Up** template packs up to four orders onto every page, so select it whenever you are shipping several parcels on the same day.

---

## 8. Customizing Your Labels

Apply label settings once on the Customize side and they are used for the whole batch in this studio session.

### 3D Seller Options

Toggle any combination of 3D-specific extras:

- **3D Filament Pick Strip:** a dedicated strip that tells the packer exactly which filament is inside the parcel.
- **PLA Care Icons:** friendly handling icons and a note that PLA softens above 55 °C, so the buyer does not leave the print in a hot car.
- **Packer QC Checkboxes:** a short checklist the packer ticks before sealing, reducing wrong-item shipments.
- **Store Care / Review QR:** a QR code that leads buyers to your review or care page. Enter your **Store Review URL** so the code points to the right place.

### Sender Info

Fill in **Sender / Store Name** and **Return Address** so undeliverable parcels can come back to you.

### Brand Logo

Choose preset vector branding or upload your own:

- **MakerSpell 3D Studio**
- **3D Print Lab**
- **Artisan 3D**
- **Store Badge** — a verified seller badge featuring your store name
- **Custom Store Logo** — upload a PNG, JPG or SVG (a horizontal 200×50 image is recommended)
- **No Logo (Plain)** — store name typography only

### Customer & Courier Note

Add a personal or handling note that prints on the shipping label and the inner thank-you slip. Tap one of the quick-note chips to insert it instantly:

- Free gift enclosed.
- Fragile 3D Print — Handle with care.
- 5-Star review and feedback appreciated.
- Custom 3D Design — Enjoy your print.

### Fold layout

For A4 slip templates, switch between **4-Fold (A6)** for a small courier pouch and **2-Fold (A5)** for a half-page slip. Your chosen note prints on both the shipping label and the inner card.

---

## 9. A Fast Batch Fulfillment Workflow

1. Open the Command Center and press **Sync All** to refresh orders and the inbox.
2. Check the KPI bar and clear anything marked **Needs attention** or pending in the Customer Inbox.
3. Open **Store Orders**, select every order you are shipping today, and choose **Batch Print Labels**.
4. For four-parcel batches, pick **A4 4-Up — 4 Separate Orders on 1 A4 Sheet** to save paper.
5. In **Customize**, set the brand logo, sender info, seller options and note once.
6. In **Preview**, step through the order strip to confirm each order, then press **Print N Labels** or **Export PDF**.
7. Cut along the printed guides, pack each order with its matching label, and mark the orders as shipped.

> **Tip:** save your label preferences once — the studio remembers your template, seller toggles, sender details and notes for the next session, so repeat batches take only a couple of clicks.
