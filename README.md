# Photo Tiler

Split a photo into equal print tiles for a collage canvas.

Set the final canvas size and the tile size, drop in a photo, and download:

- **Tiles (.zip)**: one image per tile (JPEG or PNG), tagged with the chosen DPI so each prints at true size, plus a layout map and a readme.
- **Print sheets (.pdf)**: tiles ganged onto your paper size with cut marks and labels, opening with an assembly map.

Everything runs in the browser. Photos are never uploaded anywhere.

## Features

- Any canvas size and tile size, in inches
- Crop-to-fill (drag the preview to reposition) or fit-with-margins
- Uneven grids: short tiles at the right/bottom or split across both edges, with one-click suggestions for an even grid
- Optional bleed on every tile, so overlaps and imperfect trims don't leave white gaps
- Paper presets (Letter, Legal, Tabloid, Super B, 8×10, 11×14, A4, A3, custom), margins, gaps, automatic rotation to fit more tiles per sheet
- Resolution check that warns when the photo is too small for the print size

## Naming

Rows are lettered from the top (A, B, C…), columns numbered from the left. `A1` is the top-left tile.

## Printing

Print at **100% / Actual size**, never "Fit to page", or the tiles won't measure true.

## Running it

It's a single `index.html` with no build step. Open it in a browser, or host it with GitHub Pages (Settings → Pages → deploy from the `main` branch, root folder).

It loads [JSZip](https://stuk.github.io/jszip/) and [jsPDF](https://github.com/parallax/jsPDF) from cdnjs, and Archivo from Google Fonts, so it needs an internet connection.
