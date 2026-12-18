# Berlin tram live map

Static site (no build step). Leaflet map with CARTO/OpenStreetMap tiles, tram tracks from OpenStreetMap (Overpass), and live tram positions from the public BVG/VBB API at v6.bvg.transport.rest.

## Deploy on Netlify
1. Go to app.netlify.com/drop and drag this whole folder in, or
2. `npm i -g netlify-cli && netlify deploy --prod --dir .`

## How it works
- Live mode: polls /radar every 10 s, keeps only trams, and animates markers between updates.
- Demo mode: if the live API is unreachable, four lines (M1, M4, M5, M10) are simulated; the page retries the live feed every minute.
- Tram tracks are fetched once from Overpass and cached in localStorage.

## Notes
- transport.rest is a free community API; be gentle with polling and keep the attribution.
- Optional hardening: proxy the API through a Netlify Function so you can cache responses and avoid CORS or outage surprises.
