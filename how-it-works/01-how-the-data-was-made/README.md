# 1. How the data was made

Everything on the map comes from two Google Maps sources. Each one is good at what the other is bad at:

| | Google Maps Timeline | Google Maps routes |
|---|---|---|
| What it is | The GPS history my iPhone recorded (exported as JSON) | The routes I followed in Google Maps on each riding day, saved in My Maps and exported as KMZ |
| Good at | **When**: every point has a timestamp | **Where**: a clean line along the roads I actually rode, with a height for each point |
| Bad at | The track jumps around, with roughly one point a minute | No times at all |

The trick was to join them: take the shape from the route and the times from the GPS.

## Step 1: Read the Timeline file

The Timeline export is one big JSON file. Inside it, each stretch of travel has a start time and a list of points, each with a latitude/longitude and how many minutes after the start it was recorded. A short Python script pulled out every point with its real date and time, for the dates of each trip.

## Step 2: Snap each GPS point onto the route (map matching)

The route was measured from start to finish, so any spot on it can be described as a distance, like "673 km from Bali". Each GPS point was then:

1. **Projected onto the nearest part of the route**, which gives it a distance along the route
2. **Thrown out if it was more than 2.5 km from the route**, since that's GPS noise or a detour

That leaves a list of times and distances along the route. Some of them still don't make sense: the GPS can jump back a few km, or appear to move at 300 km/h. So the code looked for the **best chain of points that only moves forward**, never faster than about **130 km/h**. Points that didn't fit the chain were dropped. This is called **map matching**.

One more detail: where a road goes out and back the same way (like a viewpoint), a point could match either direction. The route was cut into 800 m pieces so both directions were considered, and the chain chose the one that kept time moving forward.

## Step 3: Fill in every minute

Between two matched points, I assumed a steady speed and worked out where I'd have been each minute (**linear interpolation**). For long gaps, like overnight, the bike waits at the last place and then rides on at a normal pace.

The result is one position for every minute of both trips: **49,066 points**, each with time, distance along the route, speed, direction and height. That's the `rider_position` layer.

## Step 4: Days and stops

- **Days:** the route was cut wherever the date changed, giving one line per day (days under 3 km were dropped as noise)
- **Stops:** the Timeline also lists places where I stayed put. Any stop of 10 minutes or more was kept. It counts as an **overnight stop** if it crossed midnight or lasted 6 hours or more, and as a **break** otherwise.

## Step 5: Store it in a GeoPackage

All the layers went into one **GeoPackage** (`.gpkg`) file, a standard single-file format for GIS layers that most GIS software can open. The website's data was exported from it (see [How the website is built](../14-how-the-site-is-built-and-hosted/)).

## Tools used

Python, with `shapely` for the geometry (projecting points onto lines), `geopandas` and `pyogrio` for reading and writing GIS layers, and `numpy` for the interpolation.

## In QGIS

QGIS can open the GeoPackage directly: drag the `.gpkg` file into QGIS and pick the layers. Putting the original GPS points on the map next to the matched route is the quickest way to see how much cleaning the map matching did.

## Make your own

**Get your GPS history.** In the Google Maps app on your phone, open **Your Timeline**, then use **Export Timeline data** in its settings. Timeline is stored on your phone, so the export comes from there, not from a website.

**Get the route you rode.** In [Google My Maps](https://www.google.com/maps/d/), make a map and use **Add directions** to recreate each day's route between the places you rode. Then use the map's **⋮ menu → Export to KML/KMZ**.

**Join them.** The method above works with any GPS track that has timestamps plus a line for the route:
1. Measure distance along the route line, and project each GPS point onto it.
2. Drop points that are too far from the line.
3. Keep the longest chain of points that only moves forward at a believable speed.
4. Interpolate to one position per minute.

In Python, `shapely` does the projecting (`line.project(point)` gives the distance along a line, and `line.interpolate(distance)` turns it back into a point), and `numpy.interp` does the per-minute filling.
