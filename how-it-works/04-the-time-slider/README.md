# 4. The time slider

## What you see

At the bottom of the sidebar is a slider with three labels underneath: the start on the left, the current time in the middle, and the end on the right.

- **No day picked:** the slider runs through both trips, from **21/6/25** to **22/3/26**
- **A day picked:** it runs through just that day, and the ends show times (like 09:19 and 17:23)
- **Drag it** to move the bike through time
- **Space bar** plays and pauses, and so does double-clicking a day

## How it works

**Minutes as numbers.** Every position in the data is stored by its minute. The slider is just a number counting minutes from the start of whatever range is loaded. Moving it to 500 means "500 minutes in".

**Skipping the months in between.** The two trips are eight months apart. If the slider covered that whole gap, almost all of it would be empty. So the slider is built from **segments**: Trip 1's riding, then Trip 2's riding, joined end to end. When you drag across the join, it jumps straight from the end of Java to the start of Sumatra.

**A little padding.** Each range starts 10 minutes before the first riding and ends 10 minutes after the last, so the bike is visible sitting still before it sets off.

**Playing.** Pressing play moves the slider forward 2 minutes, 20 times a second, so one second of playback is 40 minutes of the trip. A full day of riding plays in about 15–20 seconds.

**The labels.** If the range covers more than one calendar day, the ends show the date with the year (21/6/25). Inside a single day, they show times instead. The middle label always shows the current date and time.

**Times are local.** All times are Indonesian local time (WIB, UTC+7), the time on the clock where I was.

## In QGIS

The QGIS equivalent of the slider is the **Temporal Controller** (View → Panels → Temporal Controller). Switch it to **Animated temporal navigation**, set the start and end times, and choose how far each frame steps forward (for example 2 minutes). Layers only take part if they have temporal properties switched on (see [The moving motorbike](../05-the-moving-motorbike/)).

In the QGIS project, picking a day in the **Trip Days** panel sets the Temporal Controller's range to that day for you (see [The Trip Days list](../03-the-trip-days-list/)).
