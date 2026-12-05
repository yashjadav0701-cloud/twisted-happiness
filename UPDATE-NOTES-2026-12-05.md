# Twisted Happiness — narrowly scoped update

Starting point: original `twisted-happiness-final.zip`.

Changes only:
1. Product cards now have a full-width compact outlined Add to Bag button below the price. Canvas/painting products retain Choose Size and route to product details for size selection. Existing product-card event delegation and success feedback are preserved.
2. All product-card loading skeletons mirror the image, two-line title, price detail and matching 34px action placeholder, so loading and loaded card structures align.
3. Frontend per-item quantity ceiling is now `Number.MAX_SAFE_INTEGER` instead of 20.
4. Added a Supabase migration replacing the original checkout RPC with BIGINT quantity parsing and no 20-item upper check.

Original scroll/reveal/navigation animation code and the rest of the original layout/cart/admin files were left unchanged.

Run `supabase/migrations/20261205_remove_20_item_quantity_limit.sql` in Supabase SQL Editor (after backup) before deploying this ZIP if you want checkout to accept quantities above 20.
