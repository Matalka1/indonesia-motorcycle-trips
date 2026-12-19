# 7. Stops: beds and breaks

## What you see

When you pick a day, two kinds of stop appear on it:

- **A bed icon** where I stayed the night
- **Small hollow rings** where I took a break: fuel, food, rest

They're hidden when no day is picked, because across both trips there are almost 200 of them and they'd clutter the overview.

## How it works

**Where stops come from.** Google Timeline doesn't just record a path. It also records **visits**: places where it thinks you stayed put, with a start and end time. Every visit of **10 minutes or more** during a trip became a stop.

**Overnight or break?** A stop counts as **overnight** if it crossed midnight or lasted 6 hours or more. Everything else is a **break**. That gives 33 overnight stops and 164 breaks across both trips.

**Showing only the picked day.** Both stop layers have a **filter**. By default it matches nothing. Picking a day changes it to "this trip, this day, this kind of stop", so only those appear.

**Ring size.** Longer breaks get slightly bigger rings: a 10-minute stop is the smallest, and anything over 2 hours is the largest. The rings are hollow, so they don't hide the route underneath.

**The bed icon.** It's a small SVG drawing stored inside the page, so there's no separate image file to load.

## In QGIS

- **Showing one day's stops:** right-click the stops layer → **Filter…** and enter something like `"trip" = 1 AND "day_no" = 5`.
- **Beds and rings:** Symbology → **Rule-based**, with `"kind" = 'overnight'` drawn as an SVG marker and `"kind" = 'break'` as a simple marker with no fill.
