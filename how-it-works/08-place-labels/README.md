# 8. Place labels

## What you see

Zoomed all the way out, the map only shows the three island names (Sumatra, Java, Bali) and the cities where the trips started and ended (Denpasar, Jakarta, Medan). As you zoom in, more names appear: first the towns I stayed in, then cities near the route, then towns, then the villages I rode through.

## How it works

**Where the names come from.** Town and city names come from **GeoNames**, a free worldwide database of place names with locations and populations. A second, more detailed list was used for villages.

**Only places near the route.** For each place, the code measured how far it is from my route, and kept only places close enough to matter. Then it sorted them into **tiers**:

| Tier | What | Rule | Appears from |
|---|---|---|---|
| 1 | Islands | Placed by hand, rotated to follow each island | Always |
| 2 | Trip start and end | Denpasar, Jakarta, Medan | Always |
| 3 | My overnight towns | Within 15 km of the route, where a day started or ended | Zoom 6 |
| 4 | Cities | Population over 100,000, within 30 km of the route | Zoom 7.5 |
| 5 | Towns | Within 10 km of the route | Zoom 8.9 |
| 6 | Villages | Within 2 km of the route | Zoom 10.9 |

Names too close together were thinned out so they don't pile on top of each other.

**Zoom levels.** Each tier is its own map layer with a **minimum zoom**, so it only switches on once you're zoomed in far enough. This is called **scale-dependent visibility**, and it's how professional maps avoid clutter.

**Readable on any background.** Labels are light text with a dark **halo** (a soft outline), so they stay readable over both the dark satellite imagery and the light colour map. Villages use italics, a common map convention for smaller places.

## In QGIS

Layer Properties → **Labels** → **Rule-based Labeling**, with one rule per tier (for example `"tier" = 4`). In each rule, under **Rendering**, set a **scale range** so the tier only appears once you're zoomed in that far. Give each tier its own font size, and use a text **buffer** (QGIS's name for a halo) to keep labels readable.

## Make your own

GeoNames offers free downloads of place names worldwide (for example `cities15000`, every place with over 15,000 people). Measure each place's distance from your route, keep the ones close enough, and sort them into tiers. In MapLibre, give each tier its own label layer with a `minzoom`, so it only appears once you zoom in that far.
