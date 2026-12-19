# 14. How the website is built and hosted

## One file

The whole website is a single file, [`index.html`](../../index.html), about 3 MB. It contains:

- **The page layout and styling** (HTML and CSS): header, legend, sidebar, slider and gauge
- **MapLibre GL JS**, a free, open-source library that draws interactive maps in the browser
- **All my trip data**: the minute-by-minute positions, the day lines, stops and place names, built in as data
- **The code that ties it together** (JavaScript): the day list, slider, playback, route clicking and basemap switching

Only the background map tiles and the label fonts come from elsewhere. Your browser downloads those as you move around the map (see [Basemaps](../09-basemaps-and-credits/)).

Because everything is in one file, it also works if you download it and double-click it, and there's nothing to keep running.

## From GeoPackage to web page

1. A Python script reads the GeoPackage and writes a compact data file. Coordinates are rounded to about 1 m, lines are simplified, and the 49,066 positions become plain lists of numbers.
2. A second script puts the page template, MapLibre and the data together into `index.html`.
3. The page is tested in a browser automatically to check for errors.

## How it's drawn

MapLibre draws the map with the computer's graphics chip (**WebGL**), which is why zooming and panning stay smooth even with thousands of points. Each thing on the map is a **layer** with its own style: the route casing, route lines, breaks, beds, five tiers of place labels and the motorbike. The motorbike layer holds a single point, and the code moves it every time the slider changes.

## Hosting

The site is hosted for free on **GitHub Pages**. GitHub stores the files in this repository, and Pages serves `index.html` as a website at **matalka1.github.io/indonesia-motorcycle-trips**.

To update the site, I upload a new `index.html` to the repository. GitHub rebuilds the site within a minute or two, and every version stays in the repository's history.

## Nothing to install

Visitors only need a web browser. There's no server, database or app behind the site.
