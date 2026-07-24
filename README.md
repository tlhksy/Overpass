# Overpass Planner

A single-page tool that answers one question: **when will a given Earth observation satellite pass over my field site, and where will the sun be at that moment?**

Built for planning UAV flights that need to be matched to satellite acquisitions.

## What it does

- Click the map to set the site, or type coordinates.
- Fetches current two-line elements from Celestrak automatically on load.
- Propagates with SGP4, converts TEME to ECF via GMST, and reports the sub-satellite track.
- Flags whether the site falls inside the sensor swath, and warns when it sits near the swath edge (above 85 % of the half width), where off-nadir view angle and BRDF effects become a problem.
- Computes solar elevation, zenith, azimuth and **true solar time** at the moment of closest approach.
- Click any row to draw that pass's ground track on the map.
- Exports a CSV that includes the TLE epoch used, so a plan can be reproduced later.

## Why true solar time matters

A mission's nominal local overpass time — 10:30 for Sentinel-2 — refers to the descending node at the equator. At mid latitudes the actual overpass runs later, and civil clock time adds a further offset because time zones are defined on 15° meridians. The table separates all three so a flight can be aligned to the illumination geometry rather than to the wall clock.

## Accuracy notes

SGP4 error grows with element age: elements a week old are accurate to seconds, elements two months old to minutes. The satellite list shows the age of each element set and marks anything older than 21 days as stale. Press **Reload TLE** before planning.

The swath test uses nadir distance against half the swath width. This is a good approximation for near-nadir optical sensors (Sentinel-2, Landsat, MODIS) and only a rough one for the side-looking Sentinel-1 SAR, whose swath is offset from the ground track.

Refraction, polar motion and manoeuvre history are ignored. Before committing to a field campaign, cross-check one date against the acquisition calendar in Copernicus Browser or USGS EarthExplorer.

## Running locally

Opening `index.html` directly from the file system may block the Celestrak request, because `file://` pages have a null origin. Serve it over HTTP instead:

```
python -m http.server 8000
```

then open `http://localhost:8000`.

If the automatic fetch fails anywhere, open

```
https://celestrak.org/NORAD/elements/gp.php?GROUP=resource&FORMAT=tle
```

and paste the text into the manual TLE box.

## Publishing on GitHub Pages

```
git init
git add index.html README.md
git commit -m "Overpass Planner"
git branch -M main
git remote add origin https://github.com/<user>/overpass-planner.git
git push -u origin main
```

Then in the repository: **Settings → Pages → Source: deploy from branch → main / root**. The site appears at `https://<user>.github.io/overpass-planner/` within a minute or two. Pages is served over HTTPS from a real origin, so the Celestrak fetch works there.

## Dependencies

Loaded from CDN, no build step:

- [satellite.js](https://github.com/shashwatak/satellite-js) 5.0.0 — SGP4/SDP4
- [Leaflet](https://leafletjs.com) 1.9.4 — map
- OpenStreetMap tiles

Solar position follows the NOAA solar calculator algorithm, implemented inline.

## Licence

MIT.
