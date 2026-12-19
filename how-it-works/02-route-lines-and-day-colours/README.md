# 2. Route lines and day colours

## What you see

The route is drawn as one coloured line per day, each with a thin white outline. Days spent getting from one city to the next each get their own colour. Days spent riding around town take the colour of the ride that got me there, so a city and the ride into it look like one group.

## How it works

**One line per day.** In the data step, the route was cut wherever the date changed (see [How the data was made](../01-how-the-data-was-made/)). Each day line carries its trip, day number, start and end town, and a colour.

**Ride day or town day?** A day counts as a **ride day** if it started and ended in different towns and covered at least 80 km. Anything else is a **town day**.

**Colours.** Ride days take colours from a set of eight, in order: red, blue, green, purple, orange, teal, brown and pink. They come from a well-known palette designed so neighbouring colours are easy to tell apart. Each town day copies the colour of the ride day before it.

**The white outline.** Each day is actually drawn twice: first a wider white line, then the coloured line on top. The white shows at the edges as an outline, which keeps the route readable over the dark green satellite imagery. This is a common cartography technique called **casing**.

**Line width changes with zoom.** On the website, the lines are thin when you're zoomed out (so the whole trip doesn't look like a fat worm) and thicker when you zoom in. The width is set by a zoom-based rule: about 1.8 px at zoom 4 rising to 3.2 px at zoom 12.

**Simplified for the web.** The website uses a lighter copy of each line, with points closer than about 15 m merged. It looks identical but makes the page load faster.

## In QGIS

- **A colour per day:** Layer Properties → **Symbology** → **Rule-based**, with one rule per day (for example `"trip" = 1 AND "day_no" = 5`). You can group the rules under one rule per trip, and tick days on and off in the Layers panel.
- **The white outline:** in each day's symbol, add a second **Simple Line** symbol layer underneath, in white and a little wider.

## Make your own

The outline effect needs two line layers from the same data, the white one added first so it's underneath:

```js
map.addLayer({ id: "day-casing", type: "line", source: "days",
  paint: { "line-color": "#ffffff", "line-width": 4 } });
map.addLayer({ id: "day-lines", type: "line", source: "days",
  paint: { "line-color": ["get", "color"], "line-width": 2.4 } });
```

`["get", "color"]` reads each day's colour from its own data, so one layer can draw every day in a different colour.
