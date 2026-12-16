# Taxi BMT Express Proxy

Cloudflare Worker proxy that checks the D1 `blocked_ips` table before serving the static website from `public/`.

## Required Cloudflare setup
- D1 binding `DB` to database `bmt-express-guard`.
- Static assets binding `ASSETS` generated from `public/` by Wrangler.
- Replace `PASTE_YOUR_D1_DATABASE_ID_HERE` in `wrangler.toml` with the database UUID from Cloudflare D1.

## Important
- Keep the existing `taxibmt` website Worker and `bmt-express-guard` dashboard Worker unchanged until this project has been deployed and tested.
- Do not route Google Ads or the main domain to this proxy until `/`, `/index.html`, and `/__proxy_health` have been verified.
- The existing dashboard must write blocked IP addresses to the `blocked_ips` table using the same IP format.
