# nook. — Everyday Essentials Store

A responsive React storefront demo with 40 sample products across Fashion, Home, Electronics, Accessories and Lifestyle.

## Features
- Browse 40 sample products and filter by category
- Search products and sort by price or rating
- Add products to bag, update quantities and remove items
- Cart persists in browser localStorage
- Demo checkout with delivery details and Cash on Delivery display (no real payment is collected)
- Responsive desktop and mobile layout
- Image fallback when an external product image cannot load

## Requirements
- Node.js (LTS recommended)
- npm
- Internet connection for externally hosted Unsplash product images and Google Fonts

## Run locally (Windows / VS Code PowerShell)
1. Extract the ZIP.
2. Open the extracted `eCommerce-website-main` folder in VS Code.
3. Open **Terminal → New Terminal**.
4. Run:

```powershell
npm install
npm run dev
```

5. Open `http://localhost:3000` in your browser.

To create a production build:

```powershell
npm run build
```

## Important demo limitations
This is a frontend-only demo. It does not include a backend, database, user authentication, order storage, shipment tracking, or a real payment gateway. Checkout only displays a demo order confirmation in the browser. Product images are loaded from Unsplash and require internet access.
