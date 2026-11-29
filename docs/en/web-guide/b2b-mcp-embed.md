# MCP & E-Commerce Storefront Integration Guide

Connect AI assistants to MakerSpell through the **Model Context Protocol (MCP)** or embed a **commercial-licensed 3D print catalog with automatic weight-based pricing** directly into your own e-commerce store.

## 1. Create Your API Key

1. Sign in to your MakerSpell account and open **Profile → Security & API**.
2. Enter a **Store / Integration Label** (for example, `Hivestin Store`).
3. Optionally enter your **Allowed Domains** (comma-separated, e.g., `hivestin.com, www.hivestin.com`) so browser requests are restricted exclusively to your storefront.
4. Configure your **Price per Gram**, **Base Setup Fee**, and **Currency** (`TRY`, `USD`, `EUR`).
5. Click **Create API Key** and copy your key (`ms_live_...`). For security, the full key is only shown once.

> **Commercial License Protection:** By default, B2B storefront keys filter out non-commercial and personal-use-only designs so your customers only see models whose license permits commercial printing and resale (such as CC0, Public Domain, CC-BY, MIT, or explicit commercial licenses).

---

## 2. Connect AI Assistants via MCP

MakerSpell exposes a Streamable HTTP MCP endpoint at:

```text
https://www.makerspell.com/api/mcp
```

Authenticate every request with:

```text
Authorization: Bearer ms_live_YOUR_API_KEY
```

Available MCP capabilities:
- **Search Commercial Models:** Discover 3D models filtered by commercial license eligibility, with automatic filament weight and print price estimates.
- **Model Details:** Retrieve full model metadata, creator attribution, and license details.
- **Commercial License Check:** Verify whether a specific license allows commercial 3D printing.
- **Print Price Estimation:** Calculate estimated filament weight (grams) and total price from model volume or dimensions, material (`PLA`, `PETG`, `ABS`, `ASA`, `TPU`, `RESIN`), and infill percentage.

---

## 3. Embed on Your E-Commerce Store (`<script>` Widget)

Add a single container and script tag to any HTML, Next.js, React, or custom storefront page:

```html
<div id="makerspell-store-widget"></div>
<script
  src="https://www.makerspell.com/api/b2b/embed.js"
  data-api-key="ms_live_YOUR_API_KEY"
  data-target="makerspell-store-widget"
  data-order-endpoint="/api/makerspell/order"
  data-currency="TRY"
></script>
```

### How the Order Flow Works
1. Your customer browses commercial-licensed 3D models, picks filament material and infill percentage, and sees the automatic gram weight and instant price.
2. When the customer clicks **Request Print Order**, the widget dispatches a `makerspell:order` browser event and optionally sends the order details to your `data-order-endpoint`.
3. The order enters your store admin panel in **Pending Approval** state. Once you review and approve it, production begins and you ship the finished print to the customer.

---

## 4. Platform-Specific Integration Options

| Storefront Platform | Recommended Integration Method |
|---|---|
| **Custom Web / Next.js / React** (e.g. Hivestin) | Drop-in `<script>` widget or direct server-to-server MCP API calls |
| **Shopify** | Add a **Custom Liquid** section in your theme editor with the `<script>` snippet, or install via a Shopify Theme App Extension |
| **WooCommerce / WordPress** | Paste the `<script>` snippet into a **Custom HTML** block on any product or custom-print page |
| **Webflow / Wix / Squarespace** | Embed using the platform's built-in **Custom Code / Embed** element |

---

## 5. Security & Rate Limits

- API keys are stored hashed and can be revoked at any time from your Profile page.
- Setting **Allowed Domains** blocks unauthorized third-party websites from calling your key from a browser.
- Every API key includes automatic per-minute rate limiting to keep your storefront fast and reliable.
