# 3. The Trip Days list

## What you see

On the right is a list of every day of both trips, grouped by trip. Each row has the day's colour, the date, and where I rode from and to (like *Day 05 · Wed 25 Jun · Surabaya → Yogyakarta*), or *around Jakarta* for a town day.

- **Click a day:** the map zooms to that day, the slider narrows to just that day's riding, and that day's stops appear
- **Double-click a day:** same, and it starts playing
- **Click a trip's heading:** the slider covers the whole trip and the map zooms out to fit it
- **The small arrow** next to a trip folds its days away

## How it works

**The row text.** Each day's start and end towns were worked out automatically. The code took my position at the first and last minute of riding that day and looked up the nearest town (preferring bigger towns over villages). If the start and end town were the same, the row says "around" that town instead.

**Zooming to a day.** Each day stores its **bounding box**, the smallest rectangle that contains the whole day's route. Clicking a day tells the map to fit that rectangle on screen, with some padding around the edges.

**Narrowing the slider.** Each day also stores the minute its riding started and ended. Clicking a day sets the slider to run from 10 minutes before the start to 10 minutes after the end (see [The time slider](../04-the-time-slider/)).

**Showing the stops.** The stops layer is normally filtered to show nothing. Picking a day changes the filter to show only that trip and day's stops (see [Stops](../07-stops-beds-and-breaks/)).

## In QGIS

QGIS doesn't have a day list like this built in, so the QGIS project has its own **Trip Days** panel. It's a small window written in Python (PyQGIS) and saved inside the project as a **project macro**, so it opens automatically when the project loads.

It works the same way as the website's list:
- Days are grouped by trip, with each day's colour, date and from/to towns.
- Clicking a day **zooms the map** to that day's bounding box.
- It **sets the Temporal Controller's start and end** to that day's riding, plus 10 minutes either side, so the time slider covers just that day.
- It shows that day's stops by changing the stops layer's filter.

To see or edit the code, go to Project → Properties → **Macros**. Macros only run if you allow them when the project opens (Settings → Options → General → **Enable macros**).
