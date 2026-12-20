# Shop Hub & E-Commerce Production Orders

Designed for print-on-demand sellers and 3D printing service providers managing orders from **Trendyol, N11, Hepsiburada, Çiçeksepeti, Pazarama, İdefix, Amazon, WooCommerce, Shopify, BigCommerce, eBay, PrestaShop, ikas, Gumroad, Ticimax, IdeaSoft, OpenCart, and Etsy**.

### Supported Store Connections
- **Trendyol, N11, Hepsiburada & İdefix:** Connect directly with your Seller Office API key and secret for automatic product publishing and order syncing.
- **Çiçeksepeti & Pazarama:** Connect directly using your seller API key or Client ID/Secret credentials to pull active orders.
- **WooCommerce & BigCommerce:** Connect directly using your store URL and seller API credentials to pull active orders.
- **Shopify:** Connect using your store's custom Dev Dashboard app credentials to publish products and sync orders.
- **eBay & Amazon:** Connect via secure OAuth sign-in to publish listings and view incoming orders.
- **PrestaShop, ikas & Gumroad (BETA):** Connect with your own store API key or client credentials — no central app required — to track orders and returns alongside your other stores.
- **Ticimax, IdeaSoft, OpenCart & Etsy (BETA):** Wave 2 BETA platforms. They display a BETA badge in Shop Hub and automatically report connection/sync errors for rapid stabilization.
  - **Etsy (BYOC):** 1) Create your own app in the Etsy Developer Portal. 2) Copy your API key (`keystring:shared_secret`) and OAuth access token with the `transactions_r` scope. 3) Enter them with your Shop ID in MakerSpell.

---

## 1. Centralized Order Pipeline

- **Automatic Store Sync:** Pulls active customer orders and required product variants straight into your dashboard.
- **Production Status:** Track progress across clear stages:
  - ⏳ *Pending* -> 🖨️ *Printing* -> ✅ *Quality Check* -> 📦 *Shipped*.
- **Specifications:** View material preferences, quantity, customer notes, and due dates at a glance.

---

## 2. One-Click Production Dispatch

When a product G-code is already saved:
- Click **"Dispatch to Printer"** on the order card to route the job to any idle machine in your print farm.
- When finished, MakerSpell automatically updates the order status and sends a completion notification.

---

## 3. Professional Shipping Labels, Notes & Brand Logos

Use the **"Print Shipping Label / Packing Slip"** action on any order detail card to generate high-quality labels:
- **Custom Shipping Notes:** Add instructions for the courier or a personalized message to the buyer. Type custom text or tap one of the instant quick-tag chips (`🎁 Free gift enclosed`, `⚠️ Fragile 3D Print`, `⭐️ 5-Star review appreciated`, `✨ Custom 3D design`).
- **Brand Logo Selection:** Enhance packaging presentation with preset vector logos or your own custom workshop branding:
  - *MakerSpell 3D Studio:* Official 3D printer emblem and clean studio typography.
  - *3D Print Lab:* High-precision nozzle & gear mark for technical manufacturing.
  - *Artisan 3D Handmade:* Geometric faceted emblem for artistic and boutique models.
  - *Verified 3D Seller Badge:* Corporate badge featuring your dynamic store name.
  - *Custom Store Logo:* Upload any PNG/JPG file from your device to display your custom brand.
- **Layout & Fold Standards:** Seamless support for A5 two-fold thermal formats or A6 four-fold quarter-page layouts that tuck neatly into transparent courier pouches, complete with packing slips and buyer unboxing guidance.

> **Note:** Shipping labels are now generated as a cross-platform A4 PDF, supporting both 4-Fold A6 and 2-Fold A5 layouts. You can preview the label before printing and share the PDF directly on Android, iOS, Windows, macOS, Linux, and Web.

---

## 4. Questions & Returns Inbox

Manage customer questions and return requests from a single place.

- **How to open it:** Tap the **Questions & Returns** card on the Shop Hub screen, or press the inbox icon in the top bar of the Orders screen.
- **Customer Questions:** Answer questions from your Trendyol, Çiçeksepeti, Hepsiburada, N11, Pazarama, and İdefix stores directly inside the app. Keep in mind that Trendyol requires answers to be at least 10 characters long.
- **Returns & Claims Tracking:** Follow return requests from Trendyol, Çiçeksepeti, Hepsiburada, N11, Pazarama, İdefix, WooCommerce, Shopify, BigCommerce, and eBay in one list. Approve returns from Trendyol, Çiçeksepeti, and Hepsiburada with a single tap.
- **Automatic Notifications:** The app periodically checks for new questions and open return requests on your device and alerts you with in-app notifications. The same alert is never shown twice. Your API keys never leave your device.
