# Collection layout alignment fix — 7 December 2026

## Root causes found
- The stylesheet contained several competing collection layout implementations appended over time. The final desktop rule was still forcing a 50:50 split, overriding the earlier 7.5:5.5 split.
- An older responsive rule also imposed a fixed 372px panel height, while later rules used an aspect-ratio-driven height. These competing sizing models could not produce consistent alignment.
- The collage used a 1.78:1 internal column ratio rather than the 2:1 ratio required by one 5:6 portrait beside two vertically stacked 5:6 portraits.
- The category grid used four columns for four to six items, producing a 4+2 arrangement rather than the agreed 3x2 arrangement.
- The initial loading skeleton included an extra CTA placeholder that does not exist in the live collection panel, so the loading state did not match the final content.

## Implemented layout
- One canonical collection layout now controls the complete collection hero.
- Desktop (960px and wider): a 13:6 hero with 7.5:5.5 columns. Both columns occupy the same CSS grid row, guaranteeing identical top and bottom edges.
- Desktop collage: 2:1 internal columns with one large portrait and two stacked portraits; images use `object-fit: contain`. The 2px gutters keep the frames very close to the intended 5:6 image geometry.
- Details panel: up to six portrait 5:6 subcategory tiles in a three-column grid (3x2 for six items). Counts of one, two, or three adapt to the available item count without stretching tiles.
- Tablet and mobile (below 960px): the collage and details stack vertically. The collage uses a 5:4 aspect ratio, matching the geometry of the three-portrait arrangement. The content panel has natural height and never clips the subcategory grid.
- Alternating left/right desktop layouts retain the same column proportions. On smaller screens, the collage consistently appears before the collection details.
- The loading skeleton now uses the same collection grid geometry and no longer contains a placeholder button that the live panel does not have.

## Files changed
- `styles.css`: removed 172 legacy/overlapping collection-layout rules and replaced them with one responsive source of truth. Existing featured-product/highlights styles were retained.
- `index.html`: removed inline layout styling from the collection root, aligned both loading skeletons to the live design, and updated the stylesheet cache key.

No product data, product rendering logic, cart, checkout, Supabase configuration, database schema, or admin functionality was changed.
