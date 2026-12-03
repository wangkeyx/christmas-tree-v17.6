# christmas-tree-v17.6

A single-file, canvas-rendered Christmas tree — thousands of points of winter light, with cheerful live music and your own photos flying around it.

**Live:** https://wangkeyx.github.io/christmas-tree-v17.6/

## What's inside

- 3D point-cloud tree (golden-angle spiral + cone distribution), depth-sorted and projected in real time
- 150 spiral fairy lights with per-bulb twinkle phase and glow sprites
- **Background music** synthesised on the fly with the Web Audio API — *Deck the Halls* on bells over C/G pad chords with sleigh-bell sparkle, no audio file, no external request
- **Photo upload** (button, drag & drop, up to 5): each photo becomes a textured 3D card that **orbits the tree on its own random path** — different height, radius, speed, bob and roll — perspective-mapped strip by strip, turning to face you as it comes round the front, showing a dark back panel and dimming as it passes behind the trunk
- Tilted camera; drag to rotate, wheel / pinch to zoom, tap to burst sparks
- Eight-ray star topper, parallax snow, twinkling sky, ground glow, vignette
- No dependencies, no build step — one `index.html`

## Run locally

```bash
open index.html      # macOS
xdg-open index.html  # Linux
```

## Controls

| Action | Result |
| --- | --- |
| Drag / swipe | Rotate the tree |
| Wheel / pinch | Zoom |
| Tap the tree | Burst of sparks |
| ♪ button | Music on / off (starts automatically on your first touch) |
| Photo button | Pick 1–5 images — they start orbiting the tree |
| Long-press the photo button | Clear all photos |

Browsers only allow audio after a user gesture, so the first tap on the page starts the music.

## Deploy

GitHub Pages on the `main` branch, root path.

```bash
git clone https://github.com/wangkeyx/christmas-tree-v17.6.git
cd christmas-tree-v17.6
# edit index.html, then
git commit -am "tweak lights"
git push
```

## Notes

- Rendering is fully client-side; the only runtime input is the images you choose (kept in memory as blob URLs, never uploaded).
- Music is generated, not sampled — nothing to license.
- Photo count, card size and tree density auto-tune on phones (< 620 px width).
