# 6. Click the route to see when I was there

## What you see

Hover over the route and the cursor turns into a pointer. Click anywhere on it and the bike jumps to that spot, the slider moves to the time I was there, and the day is selected in the list.

If I went through that spot more than once (like a hotel I left and came back to, or a road I rode both ways), a small menu pops up listing each time, for example *Trip 2 · Day 9 · 9/3 11:00*. Pick one to jump there.

## How it works

**Did you click the route?** The map checks a small square around the click (6 pixels each way) for a route line. If there isn't one, nothing happens.

**Which minutes were near that spot?** The code then looks through all 49,066 minute-by-minute positions for any within about 14 pixels of the click. The distance is measured in screen pixels, so it works the same at every zoom level.

**Grouping into visits.** Those nearby minutes are sorted by time. Any that are within 30 minutes of each other are treated as one visit, or **pass**. A gap of more than 30 minutes means I left and came back, so it's a separate pass.

**Picking the moment in each pass:**
- **Riding past:** the minute when I was closest to where you clicked
- **Stopped there** (20+ minutes at walking speed or slower): the minute I **arrived**, which is usually what you want to know

**One pass or several?** One pass jumps straight there. Several passes bring up the menu. If you've already picked a day and only one pass falls on that day, it jumps to that one without asking.

## In QGIS

The simplest equivalent is the **Identify Features** tool. Click on the per-minute points layer where the route passes, and QGIS lists every point under the cursor with its time, including one for each time you passed that spot.
