# Twisted Happiness — Desktop Cart Layout & Recommendations Fix

## What changed

- Desktop cart now uses explicit `.cart-desktop-columns` wrappers created by `setDesktopCartColumns()`: cart items and recommendation shelves stay in the left column; coupon, totals and checkout remain in a dedicated right sidebar. This removes the old brittle grid placement of sibling elements.
- Switching to mobile unwraps the desktop wrappers and restores the existing drawer order (header, savings, items, footer). The mobile drawer continues to use its compact, single-row recommendation layout.
- Desktop cart now has four non-repeating recommendation shelves: Complete the gift, Little keepsakes & accessories, Thoughtful finds under ₹499, and More to adore. Empty categories are omitted.
- Each shelf uses the same `productCard()` renderer, reveal observer, horizontal snap scrolling, and circular previous/next controls used by the product detail related-products section.
- The shelf heading has a soft blush highlighted container and eyebrow label.
- Product images, names and card body open the product detail page. Add to Bag / Choose Size controls remain independent and use the existing product-grid action handler.
- Cache query versions for `styles.css` and `app.js` have been bumped to prevent stale layouts after deployment.

## Preserved

- Mobile cart drawer and its original compact single-row recommendation design.
- Product page and catalogue styles, route transitions, scroll reveal behaviour, quantities, coupon calculation, prep estimate and checkout flows.
- No database schema or data migration is included.

## Validation

- `node --check app.js` passed.
- `tinycss2` stylesheet parse reported zero top-level CSS errors.
- `index.html` duplicate-ID check returned no duplicates.
- Static assertions confirmed desktop wrapper creation/unwrap, four recommendation sections, product-card renderer reuse, click navigation, and carousel arrow wiring.
- ZIP integrity check passed. Browser rendering/live Supabase checkout were not available for this source-only check; verify on staging before production.
