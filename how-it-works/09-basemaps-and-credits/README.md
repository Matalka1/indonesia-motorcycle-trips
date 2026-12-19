# 9. Basemaps and credits

## What you see

In the bottom-left corner are two small squares: **Satellite** and **Colour**. Click one to switch the background map. The small credit line in the bottom-right corner changes to match.

## How it works

**Map tiles.** Neither background is stored in this website. They're **tiled web maps**: the world is cut into 256-pixel square images at every zoom level, and your browser downloads only the squares it needs for the area you're looking at, straight from the provider. That's why the page stays small, and why zooming in can take a moment to sharpen.

- **Satellite:** Esri World Imagery, built from Maxar and Earthstar Geographics satellite photos
- **Colour:** CARTO Voyager, a light street map built from OpenStreetMap data. I used the version without labels, so its place names don't clash with mine.

**The preview squares.** Each square is a single real tile from that basemap, showing Sumatra and Java, so you can see what you'll get before you click it. It's the same idea as the layer switcher in Google Maps.

**Switching.** Both basemaps are loaded as layers, and clicking a square hides one and shows the other.

**Credits.** Map data providers require you to credit them on the map. The credit line lists:
- Whichever basemap is showing
- **GeoNames**, for the place names
- **Copernicus DEM via Open-Meteo**, for the elevation that filled the gaps

**The CARTO key.** CARTO asks each website to use a free **API key**, which helps them see who uses the service. Anyone can see the key in the page's code, so CARTO lets you lock a key to one website's address, and then a copied key won't work anywhere else.

## In QGIS

In the **Browser** panel, right-click **XYZ Tiles** → **New Connection**, and paste the provider's tile address. For Esri World Imagery that's:

```
https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}
```

Then drag it into the map. To show a credit on the map, use View → Decorations → **Copyright Label**.
