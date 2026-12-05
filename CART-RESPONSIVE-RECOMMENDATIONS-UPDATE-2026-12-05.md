# Cart responsive recommendations update — 2026-12-05

## Changes
- Reduced cart recommendation product cards to compact fixed widths: 158px desktop, 146px narrow desktop/tablet, and 132px mobile.
- Reduced shelf spacing, card gaps, image height, typography and action-button height.
- Enabled the same four recommendation shelves on mobile/tablet and desktop.
- Enabled compact previous/next carousel controls on mobile as well as desktop.
- Kept the existing shared product-card renderer, product detail navigation, Add to Bag and Choose Size handlers.
- Fixed the desktop order-summary sticky boundary: the sidebar now stretches to the cart content grid height, while the summary itself sticks below the site header and naturally stops at the final cart/recommendation section.
- Mobile cart drawer structure and coupon/checkout flow remain unchanged.

## Database
No database or SQL migration required.

## Validation
- `node --check app.js` passed.
- ZIP integrity checked after packaging.
- Live browser/device testing still recommended before production deployment.
