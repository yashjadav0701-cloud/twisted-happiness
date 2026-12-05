# Preparation estimate correction

The old cart estimate multiplied the lowest preparation day value directly by every unit. For 400 units with a `1-2 Days` product setting, that incorrectly displayed 400 days.

The updated estimate pools base preparation work across cart lines and uses a studio planning capacity of 40 prep-work units per production day, with a 1.5x upper-range buffer. Thus, 400 units at a 1-day base rate display `10–15 days`; a small order retains the product's existing base range (for example, `1–2 days`). Products without a numeric preparation range display `To be confirmed`.

The same constants/rules are applied in JavaScript and in the `create_whatsapp_enquiry` RPC migration. The database stores both `min_preparation_days` and `max_preparation_days`; the latter remains compatible with existing enquiry columns. The cart quantity field is widened to display three or more digits clearly.

Migration: `supabase/migrations/20261205_prep_estimate_batch_calculation.sql`. Run it in Supabase after a backup.
