# 5. The moving motorbike

## What you see

A motorbike icon rides along the route as you drag the time slider, with a label showing the trip, day, date, time and speed:

```
Trip 1 · Day 5
25/6  12:27 · 75 km/h
```

It faces right when I was heading east and left when I was heading west. Double-click a day in the list, or press the **space bar**, and it rides on by itself.

## How it works

It looks like one object moving, but really it's a lookup: **for the minute the slider is on, where was I?**

### 1. One position for every minute

From the data step (see [How the data was made](../01-how-the-data-was-made/)) there's a position for every minute of both trips: 49,066 of them. The page stores each trip as a few plain lists, one entry per minute:

These are the first few minutes of Trip 1, leaving Denpasar:

```js
{
  t0:  29175433,                     // the minute the list starts at (minutes since 1970)
  lon: [115.18161, 115.18272, ...],  // longitude each minute
  lat: [-8.6733, -8.67252, ...],     // latitude each minute
  spd: [12, 14, 17, ...],            // speed each minute (km/h)
  ele: [22, 21, 19, ...],            // height each minute (m)
  dir: "lllrrrrr..."                 // facing each minute: r = east, l = west
}
```

Storing them as lists of numbers, rather than 49,066 separate map features, keeps the page small and the lookup instant.

### 2. The slider picks the minute

The slider's value is just a number of minutes. When it moves, the code turns that into a position in the lists (`minute − t0`) and reads off longitude, latitude, speed, height and direction for that minute.

### 3. One point on the map, moved each time

The map has a layer called `rider` holding a **single point**. Every time the minute changes, the code replaces that point with a new one at the new position:

```js
map.getSource("rider").setData({
  type: "FeatureCollection",
  features: [{
    type: "Feature",
    properties: { icon: dir === "l" ? "moto-l" : "moto-r", label },
    geometry: { type: "Point", coordinates: [lon, lat] }
  }]
});
```

The layer draws whichever icon the point names (`moto-r` or `moto-l`) and its label. That's the whole animation: move one point, many times a second.

### 4. Which way the bike faces

The facing direction was worked out ahead of time, for every minute, by comparing my longitude 3 minutes before and 3 minutes after:

- longitude went **up** → heading **east** → bike faces right
- longitude went **down** → heading **west** → bike faces left
- barely changed (stopped, or riding north–south) → keep the last direction

Looking 3 minutes either side, rather than at the very next minute, stops the bike flipping back and forth on winding roads.

### 5. Playing

Double-clicking a day, or pressing the space bar, starts a timer that moves the slider forward **2 minutes, 20 times a second**. So one second of playback is 40 minutes of riding, and a full day plays in about 15–20 seconds. It stops at the end of the day, or when you press space or touch the slider.

### 6. The icon and label

- **The icon** is a small SVG drawing (a dark circle with a white motorbike), built into the page. The left-facing one is the same drawing flipped.
- **The label** is built from the same minute's values. Its text gets slightly bigger as you zoom in, so it's readable without covering the map when you're zoomed out.
- **The elevation gauge** in the corner is updated from the same minute too (see [The elevation gauge](../10-elevation-gauge/)).

## In QGIS

QGIS can animate the same per-minute points without any code. You need three settings on the points layer:

**1. Temporal properties.** Layer Properties → **Temporal** → tick **Dynamic Temporal Control**:
- **Configuration:** *Single Field with Date/Time*
- **Field:** your time field
- **Event duration:** 1 minute

Each point now only "exists" for its own minute. Press play in the **Temporal Controller** (View → Panels → Temporal Controller) and QGIS draws only the points inside the current time window.

**2. One bike, not a trail.** If each frame steps forward more than a minute, the window holds several points and you'd see a little trail of bikes. A **rule-based** symbol with this filter draws only the point from the last minute of the window:

```
@map_end_time IS NOT NULL
AND to_datetime("time") >= @map_end_time - to_interval('1 minute')
AND to_datetime("time") <  @map_end_time
```

`@map_end_time` is filled in by QGIS with the end of the current time window.

**3. Facing the right way.** Make two copies of that rule: one adding `AND "facing" = 'right'` with a right-facing bike SVG, and one adding `AND "facing" = 'left'` with a mirrored one.

**The label** is an expression built from the same fields:

```
'Trip ' || "trip" || ' · Day ' || "day_no" || '\n' ||
format_date("time", 'd/M  HH:mm') || ' · ' || round("speed_kmh") || ' km/h'
```

Use the same filter as a **rule-based label**, so only the current point gets one.

## Make your own

If you have positions with timestamps (from Google Timeline, a GPS logger, Strava or similar):

1. **Resample to a fixed step**, like one position per minute, by interpolating between your points. Then a time can be turned straight into a position in the list.
2. **Work out a facing direction** for each step, by comparing positions a few steps either side.
3. **Store the positions as lists** in your page, with the starting time.
4. **Add a single-point layer** to your map, and on every slider change or timer tick, look up the position and call `setData` with the new point.

This page uses [MapLibre GL JS](https://maplibre.org/), which is free. The same approach works in Leaflet or Mapbox.
