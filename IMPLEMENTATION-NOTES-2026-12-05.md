# Twisted Happiness — Original-base update (2026-12-05)

This release was rebuilt from the user-uploaded `twisted-happiness-final.zip`, not from any previously modified assistant package.

## Changes

1. Product cards now have a full-width, rounded outline action beneath the product name and price. Standard products show **Add to bag**. Products detected as canvas/paintings show **Choose size**, which opens the product page so the customer can select the size and orientation before adding it.
2. The product-detail Add to saving bag action uses a simple pale-pink outlined treatment with dark rose text and a restrained pressed state.
3. The browser-side per-line quantity cap of 20 has been removed. The client accepts positive whole-number quantities up to JavaScript's safe integer range.
4. A dedicated **desktop-only** cart page is available at `/?view=cart`. On desktop, header/cart actions open this page. On mobile (720px and below), the existing cart drawer remains the interaction and layout.
5. Product-card reveal animation now runs once per card rather than reversing and replaying on every scroll. Persistent GPU `will-change` promotion was removed from product cards. SPA transitions were shortened while retaining a brief fade/settle.

## Required Supabase migration for quantities above 20

Run `supabase/migrations/20261205_allow_quantities_over_20.sql` in the Supabase SQL Editor. This replaces the existing `public.create_whatsapp_enquiry(JSONB, JSONB, TEXT, TEXT)` function using the original RPC body, changes the line quantity variables to `BIGINT`, removes the legacy 1–20 validation, and removes stale `products.visibility` / `products.is_draft` references from the product lookup.

This migration does not change RLS, roles, storage policies, administrator accounts, or other security settings. It does not contain an admin-email placeholder.

**Important:** Do not rerun the older `20260803_final_whatsapp_catalog.sql` migration after this update, because that historical file still contains the original 20-item validation. The new migration supersedes that quantity rule.

## Validation

- `node --check app.js` — passed
- `node --check admin.js` — passed
- CSS parser — zero top-level parse errors
- HTML ID uniqueness — passed
- Source scan — no remaining frontend `MAX_ITEM_QUANTITY: 20` setting
- Browser visual smoke test could not be completed in this environment because local Chromium navigation was blocked by the execution environment. Please verify desktop and mobile layouts on staging before production deployment.
