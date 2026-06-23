# ✦ Cutout

A tiny, privacy-first **image background eraser** that runs entirely in your browser. Drop in a photo, knock out the background, clean up the edges, crop, and download a trimmed transparent PNG. No accounts, no uploads — your image never leaves your machine.

It's a single, dependency-free `index.html` file. Open it and go.

## Features

- **Magic erase** — click a background region to flood-erase connected pixels by color, with an adjustable tolerance.
- **Erase / Restore brushes** — paint pixels away or paint them back from the original.
- **Crop** — drag a box to trim down to what matters.
- **Pan & zoom** — scroll to zoom, hold <kbd>Space</kbd> (or use the Pan tool) to move around.
- **Undo** — step back through your last edits (<kbd>Ctrl</kbd>+<kbd>Z</kbd>).
- **Preview backgrounds** — cycle checkerboard / white / dark / dots to judge your edges.
- **Trimmed export** — Download PNG auto-crops transparent margins.

## Usage

1. Open `index.html` in any modern browser (or visit the [live page](#deploy-to-github-pages)).
2. **Drop an image** onto the canvas, or click **Open image…**.
3. **Crop** tight first, then **Magic erase** the background, then tidy stray pixels with the **Erase** brush.
4. Click **⬇ Download PNG**.

### Keyboard

| Key | Action |
| --- | --- |
| <kbd>Space</kbd> (hold) | Pan |
| <kbd>scroll</kbd> | Zoom to cursor |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> | Undo |

## Privacy

Everything happens client-side on a `<canvas>`. There is no server, no network request, and no analytics. The file works offline.

## Deploy to GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages → Source: Deploy from a branch → `main` / `root`.**
3. Your tool will be live at `https://<your-username>.github.io/cutout-tool/`.

## Tech

Plain HTML, CSS, and vanilla JavaScript with the Canvas 2D API. No build step, no dependencies.

## License

[MIT](LICENSE)
