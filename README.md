# Agra · Dholpur — A Living Atlas 🕌

**Live map:** https://dtensor.github.io/agra-dholpur-atlas/

## What we built

Imagine a paper survey map of Agra and Dholpur that woke up. We took a real
radar scan of the ground from space (NASA SRTM), stretched a digital bedsheet
over it, and painted it like a map. Now you can fly over the Taj Mahal, watch
dawn light the Yamuna, slide time back to the 1870s and see caravans walk the
old imperial road to Gwalior, and turn on the night to see the city lights.
One HTML file. No map libraries. Every triangle and shader written by hand.

## How I use it manually

| What I do | What happens |
|---|---|
| Open the link above | The sheet "wakes up" and flies you over the plain |
| Drag / scroll / right-drag | Orbit, zoom, pan the 3-D terrain |
| Slide **Era** left | Living terrain becomes an 1870s-style survey sheet, caravans appear |
| Slide **Hour** to 06:00 or 20:30 | Dawn on the Yamuna, or city lights at night |
| Press **▶ Story** (or keys 1–6) | Six guided chapters, from Babur's Road to The Sandstone State |
| Click any red pin | A card with the verified history of that monument |

## What runs automatically

Nothing — it's a static page. GitHub Pages serves the single file; the
animation, sun, fog and seasons are all computed live in your browser.

## One real example

Open the page, press **▶ Story**, and let chapter III ("The Marble Century")
fly you from Agra Fort to the Taj at dawn. Then slide Era back to the 1870s
and watch the whole plain become paper.

## Honest data

Terrain: NASA SRTM via AWS Terrain Tiles, zoom 11, ~68 m/px, elevations
100–347 m, vertical exaggeration 7× (the land is gentle — without stretching
you'd see a tabletop). Rivers, roads & settlements © OpenStreetMap
contributors (ODbL). Dates web-verified; Machkund, Shergarh Fort and
Talab-e-Shahi pins are approximate (no OSM node exists for them).

*Grown-up note: generated with the live-map skill (Paradigm 3, terrain-3d
template — same engine as the Kalimpong and Belgaum living atlases).*
