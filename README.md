# QuickBite POS

QuickBite POS is a modern fast-food Point of Sale UI/UX demo built with:

- React
- Vite
- Tailwind CSS

## Interface mockups

### Cashier POS

![QuickBite cashier screen](./public/mockups/quickbite-cashier.svg)

### Kitchen display

![QuickBite kitchen queue](./public/mockups/quickbite-kitchen.svg)

### Admin dashboard

![QuickBite admin dashboard](./public/mockups/quickbite-admin.svg)

### Receipt summary

![QuickBite receipt summary](./public/mockups/quickbite-receipt.svg)

## Scope

This version is frontend-only and focused on user experience:

- Cashier ordering flow
- Kitchen display queue
- Admin dashboard
- Combo meals and add-ons
- Cart, checkout, and receipt simulation
- Inventory and sales metrics simulation

No backend or database is required in this current version. Orders, stock movement, and reports are simulated locally in the browser and persisted with local storage.

## Demo behavior

- Demo data is preloaded for products, sales, and kitchen queue states
- Cart, stock changes, and reports persist in the browser with local storage
- The project is intentionally UI-first for portfolio presentation and workflow demonstration

## Run locally

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
```

## GitHub Pages

This repository is configured for GitHub Pages deployment through GitHub Actions.

Expected live URL:

`https://larrydelacruzjrnia10.github.io/QuickBite-POS/`

## Future roadmap

- Add a real Node.js + Express backend
- Add MongoDB or SQL persistence
- Add authentication and role-based access
- Add printable receipt and transaction history
