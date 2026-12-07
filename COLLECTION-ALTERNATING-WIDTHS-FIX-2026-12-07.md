# Collection alternating width correction — 2026-12-07

## Root cause

The category renderer already assigned `is-reversed` to every other collection. The desktop CSS moved the collage to grid column 2 and the details panel to grid column 1, but left the grid tracks at `7.5fr 5.5fr`. As a result, the reversed details panel occupied the wider 7.5fr track and the collage occupied the narrower 5.5fr track. The panels were flipped, but their role-based widths were not.

## Correction

Desktop grid tracks now reverse together with their panel placement:

- Normal: collage 7.5fr on the left, details 5.5fr on the right.
- Reversed: details 5.5fr on the left, collage 7.5fr on the right.
- The overall hero remains 13:6, and both panels share the same grid row and height.
- The existing `index % 2` renderer logic continues to alternate the categories.
- Below the desktop breakpoint, the existing stacked image-first mobile presentation remains unchanged.

No product data, storefront behavior, cart, checkout, Supabase configuration, or database migration was changed.
