# Validation report

Validated on 2026-12-06 for the responsive storefront polish update.

- All 6 shipped JavaScript files passed `node --check`.
- All 3 HTML files parsed; no duplicate IDs were found.
- Local HTML asset references were checked; no missing local file references were found.
- Both shipped CSS stylesheets passed stylesheet and declaration parsing.
- Key regression checks cover recent-search replay, search-page sorting, dynamic quantity input sizing, category badge truncation, cart product navigation/back restoration, and touch-only carousel controls.
- ZIP archive integrity was checked after packaging.

A live Supabase-backed checkout and real-device interaction test were not executed in this source-only environment. Apply no database migration for this update; complete the staging smoke test before production deployment.

## 2026-12-07 collection alignment correction

- The collection CSS parsed successfully with PostCSS; all collection layout selectors now live in one canonical responsive block, with no older competing collection-layout selectors left ahead of it.
- The desktop layout rules were checked for the 13:6 hero, 7.5:5.5 split, shared grid row, 2:1 image collage, 5:6 category tiles, and 3x2 six-item grid.
- Desktop content-height budgets were calculated at 960, 1024, 1100, 1200, 1366, and 1920 CSS-pixel viewport widths using the storefront's 1200px max-width shell. The sampled layouts fit the estimated text and tile heights.
- The two initial loading skeletons now match the real collection composition and no longer contain the unused call-to-action placeholder.
- A rendered Chromium screenshot check could not be completed in this runtime because browser navigation was blocked. A final browser visual smoke test should still be done after deploying to a staging URL.
- `app.js` and application data were not changed; no database or Supabase migration is required for this layout update.


## 2026-12-07 alternating collection width correction

- Confirmed `renderHeavyCategories()` already applies `is-reversed` to every odd-indexed collection after the first.
- Root cause: reversed panel placement changed grid columns but did not reverse the physical grid-track widths.
- Corrected the reversed desktop grid tracks to `5.5fr 7.5fr`, so details always occupies 5.5 units and the collage always occupies 7.5 units.
- Kept the 13:6 overall hero ratio, shared row height, and existing mobile stacked presentation.
- Added a new stylesheet query version to prevent stale CSS from being served from browser cache.
- Static regression checks confirm section 1 maps image to the 7.5fr track and details to the 5.5fr track; section 2 reverses the physical track definitions and panel placement, preserving those role widths.
- PostCSS parsing, `node --check` for the storefront/admin scripts, HTML tokenization, renderer alternation, and stylesheet cache-version checks passed.
- A new live Chromium measurement was attempted in this runtime but the headless browser did not complete startup; computed browser geometry was therefore not claimed as verified.
