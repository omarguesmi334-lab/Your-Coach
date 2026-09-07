# Your Coach — Production-ready static frontend + secure cloud CMS

## Included
- `index.html` — responsive landing page
- `admin.html` — Supabase Auth protected admin dashboard
- `supabase-config.js` — public Supabase URL/key configuration
- `schema.sql` — database tables, RLS policies, admin allow-list and seed content
- `SETUP.md` — step-by-step production setup
- `manifest.json` — installable web-app metadata
- `sw.js` — basic offline cache
- Functional calorie and 1RM calculators
- Dark/light mode
- Arabic/English hero toggle
- Pricing, features, testimonials and download-link management
- `netlify.toml` with basic security headers

## Important
The code is ready for production **after you connect your own Supabase project and create the admin account**. I cannot create the external Supabase account or its credentials for you.

Never put a Supabase `service_role`/secret key in `supabase-config.js`.

See `SETUP.md` for the exact setup steps.
