# Indonesia Motorcycle Trips

**Live map:** https://matalka1.github.io/indonesia-motorcycle-trips/

An interactive map of two motorcycle tours I rode across Indonesia:

- **Trip 1 – Java:** Bali → Jakarta, 21 June – 4 July 2025
- **Trip 2 – Sumatra:** Jakarta → Medan, 1 – 22 March 2026

Pick a day to follow the ride, drag the slider to move through time, or click the route to see when I was there.

## Why I made this

I'm a university student studying Geographic Information Systems (GIS). I wanted to get properly familiar with the software, so instead of a textbook dataset I used my own: the GPS history Google Maps Timeline had recorded on my phone during both trips. I wanted to see how many different ways that raw data could be cleaned, interpreted and turned into something visual.

I worked through it with **Claude** (Anthropic's AI assistant). It explained how each step works, wrote and ran the processing code, and built and edited the QGIS project and this web page with me, while I made the decisions about what the map should show and how it should look.

## The data

| Source | What it gave me |
|---|---|
| **Google Maps Timeline** (JSON export from my iPhone) | Timestamped GPS points, roughly one a minute, plus the places I stopped. It has the *when*, but the line jumps around. |
| **Google Maps routes** (the routes I followed in Google Maps on each riding day, saved in My Maps and exported as KMZ) | A clean line along the roads I actually rode, with a height for each point. It has the *where*, but no times. |
| **GeoNames** | Town and city names for the labels |
| **Copernicus DEM, via Open-Meteo** | Ground heights for stretches where my route files had no elevation |
| **Esri World Imagery, CARTO / OpenStreetMap** | The satellite and colour basemaps |

## How it was put together

The key idea was to **combine two Google Maps sources so each covers the other's weakness**: the GPS track from my Timeline, and the actual route I rode. The route gives the shape, and the GPS track gives the times.

1. **Read the Timeline export.** I pulled every GPS point and its timestamp out of the JSON file.
2. **Snap the GPS onto the route (map matching).** Each Timeline point was moved onto the nearest part of the route I rode and given a distance along it ("I was 673 km in at 12:27"). Points that were too far from the road, or would have meant going backwards or faster than about 130 km/h, were thrown out. This is what removed the jumpiness.
3. **Fill in every minute.** Between the matched points I worked out where I was each minute of riding (interpolation). Overnight and long stops hold the bike in place. That gives the **rider position** layer that animates.
4. **Split it into days and stops.** The route was cut up by date to make one line per day, and the places where Timeline said I'd stopped became **overnight stops** and **breaks**.
5. **Add elevation.** Heights came from the points in my My Maps lines. Where some routes had none, I looked up the ground height at each spot from the Copernicus elevation model (about 90 m resolution). Every point records which source its height came from (`elev_source`).
6. **Pick the place labels.** Towns from GeoNames were sorted into tiers (start/end cities, overnight towns, cities, towns and villages) so more appear as you zoom in.
7. **Store it all in a GeoPackage**, a standard single-file format for GIS layers.

## What was done where

**In QGIS** (where I explored and styled the data while learning the software)
- Layers loaded from the GeoPackage, with satellite and colour basemaps added as XYZ tiles
- **Rule-based symbology**: a colour for each riding day, and a motorbike icon that faces left or right depending on direction of travel
- **Labelling** with scale-based visibility, so labels appear as you zoom in
- The **Temporal Controller**, to animate the bike through time
- A small **Trip Days** panel (a project macro written in PyQGIS) to pick a day, like the website's day list

**In Python** (the processing behind the layers)
- Reading the JSON and KML files, map matching and interpolation (`shapely`, `geopandas`, `numpy`)
- Writing the GeoPackage (`pyogrio` / GDAL) and exporting the data for the website
- Choosing place labels and filling elevation gaps

**On the web** (this site)
- A single self-contained HTML page using **MapLibre GL JS**, with the route and timing data built in
- North arrow, scale bar, legend and an elevation gauge
- Hosted for free on **GitHub Pages**

## Learn how it works

The [`how-it-works`](how-it-works/) folder has a short explainer for every feature of the map: how it works, how to do it in QGIS where that applies, and how to build the same thing with your own GPS data. A few to start with:

- [How the data was made](how-it-works/01-how-the-data-was-made/)
- [The moving motorbike](how-it-works/05-the-moving-motorbike/)
- [Click the route to see when I was there](how-it-works/06-click-the-route/)
- [The elevation gauge](how-it-works/10-elevation-gauge/)

[See all 14 explainers →](how-it-works/)

## Credits

Imagery © Esri, Maxar, Earthstar Geographics · © OpenStreetMap contributors © CARTO · Places: GeoNames · Elevation gaps: Copernicus DEM via Open-Meteo · Map library: MapLibre GL JS
