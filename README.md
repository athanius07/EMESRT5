# EMESRT L7/L8/L9 Tracker — Netlify

Deploy a serverless tracker for EMESRT L7/L8/L9 mandates/guidance/frameworks. UI + JSON/CSV API via Netlify Functions. Uses Netlify Blobs for weekly cached dataset.

## Deploy (GitHub → Netlify)
- Publish directory: `site`
- Functions directory: `netlify/functions`
- Build command: _(leave empty)_
- Optional: open `/.netlify/functions/refresh` after first deploy to seed cache.

## Endpoints
- JSON: `/.netlify/functions/emesrt?cached=1&mandates=1&subnational=1&frameworks=1`
- CSV:  `/.netlify/functions/emesrt?format=csv&cached=1&mandates=1&subnational=1&frameworks=1`
