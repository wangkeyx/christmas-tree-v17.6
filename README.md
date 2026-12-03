# christmas-tree-v17.6

A single-file, canvas-rendered Christmas tree — 3000 points of winter light.

**Live:** https://wangkeyx.github.io/christmas-tree-v17.6/

## What's inside

- 3D point cloud tree (golden-angle spiral + cone distribution), depth-sorted and projected in real time
- 150 spiral fairy lights with per-bulb twinkle phase and glow sprites
- Tilted camera, drag to rotate, wheel / pinch to zoom, tap to burst sparks
- Eight-ray star topper with slow rotation and pulsing halo
- Parallax snow, twinkling night sky, ground glow, vignette
- No dependencies, no build step, no external assets — one `index.html`

## Run locally

```bash
open index.html      # macOS
xdg-open index.html  # Linux
```

Or serve it:

```bash
python3 -m http.server 8000
```

## Deploy

Enabled via GitHub Pages on the `main` branch, root path.

```bash
git clone https://github.com/wangkeyx/christmas-tree-v17.6.git
cd christmas-tree-v17.6
# edit index.html, then
git commit -am "tweak lights"
git push
```

## Notes

- Rendering is fully client-side; nothing is fetched at runtime.
- Point count and fit are auto-tuned for phones (< 620 px width).
