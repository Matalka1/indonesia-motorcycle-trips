# 10. The elevation gauge

## What you see

Under the north arrow is a small gauge labelled **ELEVATION**. A tiny motorbike rides up and down a scale from 0 to 2,500 m, with the height in metres underneath. Play the morning of 23 June 2025 and you can watch it climb to about **2,498 m** on the way out of the Bromo caldera, the highest point of both trips.

## How it works

**Where the heights come from.** Every minute-by-minute position has an `elevation_m` value, from two sources:

1. **My Google Maps routes.** The KMZ files saved a height for every point on the route. Each minute's position was placed on the route, so it took the height of the route at that spot.
2. **The Copernicus elevation model, for the gaps.** Some stretches of route had no heights saved: parts of East and Central Java (including Bromo and Surabaya), a stretch near Pekanbaru, and Sumatra from Lake Toba to Medan. For those, I looked up the ground height at each spot from the **Copernicus DEM**, a satellite-measured height map of the whole world with a value roughly every 90 m. I used the free **Open-Meteo** elevation service: you send it latitudes and longitudes, and it sends back heights.

**How the gaps were found.** When the gauge was first added, it showed **"no data"** on parts of the trip, including the ride out of Bromo. Checking the data showed **11,733 minutes** of the trips with no height, all on stretches where the saved route hadn't stored one. Many of those minutes were at the same spot (stopped), so only about **1,040 unique places** needed looking up. They went to Open-Meteo in batches of 100.

**What changed.** Before the fill, the highest point on record was the Bromo sunrise viewpoint, at 2,344 m. After it, the highest point became **about 2,498 m** on the road climbing out of the caldera, a stretch that previously had no heights at all.

**Did the two sources agree?** At the Bromo sunrise viewpoint, my route said 2,344 m and Copernicus said 2,378 m, close enough to trust the fill.

**Keeping track of sources.** In the GeoPackage, every point has an `elev_source` column saying where its height came from: `My Maps route` or `Copernicus DEM (Open-Meteo)`. That way the filled values can always be told apart from the original ones.

**The gauge itself.** It's built in HTML rather than drawn on the map. The coloured bar runs green → tan → brown → white, the usual colours for height on maps (lowland to mountain peaks). Each time the bike moves, the code takes the current height and sets how far up the bar the little bike sits: 0 m at the bottom, 2,500 m at the top. The small bike also faces left or right to match the one on the map.

**These are ground heights**, from maps and satellite data, not readings from my phone. Under trees or near cliffs they can be off by a few tens of metres.

## Make your own

Open-Meteo's elevation service is free and needs no account. Send it up to 100 points at a time:

```
https://api.open-meteo.com/v1/elevation?latitude=-7.9113,-7.9420&longitude=112.953,112.9534
```

and it sends back their heights:

```
{"elevation":[2378.0, 2160.0]}
```

Keep a note of which heights came from where, so your filled values can always be told apart from the originals.
