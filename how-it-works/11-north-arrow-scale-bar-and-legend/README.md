# 11. North arrow, scale bar and legend

These are the standard **map elements** a proper map needs, so anyone reading it can tell which way is up, how far things are, and what the symbols mean.

## North arrow

**Top-right corner of the map.** A classic arrow with an **N** above it, split into a white half and a dark half.

The map can't be rotated (right-click dragging, two-finger twisting and the keyboard rotate shortcuts are all switched off), so north is always straight up. That means the arrow never needs to turn. It's a simple drawing (SVG) placed over the map.

## Scale bar

**Bottom-left, next to the basemap squares.** A bar labelled with a distance, like **50 km** or **200 m**.

It updates as you zoom: the map library works out how many metres one pixel covers at the current zoom and latitude, then picks a round number (like 50 km) that fits in a bar up to 110 pixels wide.

Why does it depend on latitude? Web maps use the **Web Mercator** projection, which stretches things more the further they are from the equator. Indonesia sits right on the equator, so the stretching is very small here.

## Legend

**Top-right of the header.** A small box listing the four symbols:

| Symbol | Meaning |
|---|---|
| Coloured line with white outline | Route, one colour per day |
| Bed | Overnight stop |
| Motorbike | Me, at the time on the slider |
| Hollow ring | Break, shown when a day is picked |

Each symbol in the legend is drawn from the same code as the one on the map, so they always match.

## In QGIS

- **On screen:** View → Decorations → **North Arrow** and **Scale Bar**.
- **For a printed or exported map:** Project → **New Print Layout**, then add a map, a north arrow, a scale bar and a legend from the **Add Item** menu. QGIS builds the legend from your layer styles automatically.
