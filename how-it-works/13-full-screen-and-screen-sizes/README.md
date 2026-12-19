# 13. Full-screen map and screen sizes

## What you see

**The full-screen button** sits in the bottom-right corner of the map: a see-through square with four corner arrows.

- **Tap it** and the header and Trip Days panel disappear, so the map fills the screen.
- **Tap it again** (or press **Esc** on a computer) to bring them back.
- **Rotate** your phone or tablet and the map resizes to fit.

**The layout also changes with the screen:**
- **Laptop or desktop:** header across the top, map on the left, Trip Days on the right, legend beside the description.
- **Smaller laptop or iPad:** if there isn't room, the legend drops under the description instead of squashing it.
- **Phone (upright):** the Trip Days panel goes under the map, and a **☰ Days** button hides or shows it. The elevation gauge is drawn smaller.
- **Phone (sideways):** the screen is very short, so the header shrinks to just the title and the map gets the space.

## How it works

**Map-only mode.** Tapping the button adds a class called `mapfull` to the page. A style rule hides the header and the Trip Days panel whenever that class is there:

```css
body.mapfull #top, body.mapfull #side { display: none; }
```

The map is set to fill whatever space is left, so it grows to the whole screen. The map is then told to `resize()` so it redraws at the new size.

**Real full screen, where the browser allows it.** Browsers have a **Fullscreen API** that hides their own toolbars too. The button asks for it with `requestFullscreen()`. Computers, Android phones and iPads support it. iPhones don't allow it for web pages, so there the map fills the page and Safari's bars stay visible.

**Staying in sync.** If you leave full screen some other way, like pressing Esc or using the browser's own control, the page notices (the `fullscreenchange` event) and brings the header and panel back too.

**Rotation.** Browsers report a resize when a device is rotated, and the map redraws to fit. The minimum zoom is worked out again, so the three islands still fit the new shape (see [Map limits and zoom](../12-map-limits-and-zoom/)).

**Different layouts for different screens.** These come from **media queries**, style rules that only apply when the screen matches a condition:

| Condition | What changes |
|---|---|
| Screen narrower than 760 px | Phone layout: Trip Days under the map with a ☰ Days button, smaller gauge |
| Screen shorter than 520 px (but wider than 760 px) | Phone held sideways: header shows only the title |
| Not enough room beside the description | The legend wraps onto its own line |

## In QGIS

QGIS has the same idea built in:
- **View → Toggle Full Screen Mode** fills the screen with the QGIS window.
- **View → Toggle Panel Visibility** hides all the panels (Layers, Browser and so on), so the map takes up the whole window.

## Make your own

A minimal version needs one button and one style rule:

```js
button.onclick = () => {
  const on = document.body.classList.toggle("mapfull");
  if (on && document.documentElement.requestFullscreen) document.documentElement.requestFullscreen().catch(() => {});
  if (!on && document.fullscreenElement) document.exitFullscreen();
  setTimeout(() => map.resize(), 60);
};
```

Hide your page's other panels with `body.mapfull …` rules, and make sure your map's container stretches to fill the space that's freed up.
