# 12. Map limits and zoom

## What you see

The map opens showing Sumatra, Java and Bali all on one screen. You can zoom in as far as you like, but you can't zoom out past that view or drag the map far away from Indonesia.

## How it works

**The starting view.** The page stores a rectangle around the three islands (about 94.6°E to 116.4°E, 10.2°S to 6.2°N) and fits it to your screen when the map opens, so it works on a phone or a wide monitor.

**You can't zoom out further.** After working out which zoom level fits that rectangle on your screen, the page sets it as the **minimum zoom**. If you resize the window, it works it out again.

**You can't drag away.** The map has **maximum bounds**, a slightly bigger rectangle around Indonesia. You can pan around within it, but not past its edges.

**Why bother?** Without limits, it's easy to zoom out to the whole world or lose the map off the side of the screen. Locking it keeps attention on the trips.

**The + and − buttons** in the top-left zoom in and out. A mouse wheel, trackpad pinch or double-click works too.
