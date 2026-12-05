# Lily Point-Lines

![Lily Point-Lines: a lily bouquet drawn from points and lines in WebGL](docs/banner.svg)

A procedural 3D lily bouquet rendered with WebGL. Three open blooms, one drooping bloom, a bud, stems and leaves are generated in code and drawn as points and fine lines on black.

## At a glance

| | |
|---|---|
| Platform | A modern browser with WebGL |
| Built with | Plain HTML, JavaScript and WebGL shaders in one file, [`lilies.html`](lilies.html) |
| Dependencies | None. No build step and no external libraries. |
| Controls | Pointer to turn the view, Space to pause |

## Screenshots

Real captures of `lilies.html`, taken on 5 December 2026 in headless Google Chrome with software rendering at 1280 x 800.

![The bouquet with the pointer at the centre](docs/screenshots/centre.jpg)

| Pointer toward the top left | Pointer toward the bottom right |
|---|---|
| ![View turned with the pointer at the top left](docs/screenshots/pointer-left.jpg) | ![View turned with the pointer at the bottom right](docs/screenshots/pointer-right.jpg) |

## How it works

```mermaid
flowchart LR
  B["buildScene()<br/>petals, stamens, bud, stems, leaves"] --> A["Vertex buffers<br/>points, links, hairs"]
  A --> S["WebGL shaders"]
  P["Pointer position, eased"] --> S
  T["Time, frozen while paused"] --> S
  S --> C["Canvas"]
```

Each frame makes three draw calls: opaque points, then translucent connecting lines, then fine hair lines.

## Controls

| Input | Action |
|---|---|
| Move the pointer | Turns the view, with easing |
| Space | Pauses or resumes the animation. The view still eases toward the pointer while paused. |

## Run it

Open [`lilies.html`](lilies.html) in a browser, or serve the folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Project layout

| File | What it is |
|---|---|
| `lilies.html` | The whole animation |
| `index.html` | Landing page |
| `previews/` | Image used by the landing page |
| `docs/` | Banner and screenshots |

## Troubleshooting

| Problem | What to do |
|---|---|
| The page stays black | Check that WebGL is enabled in your browser |

## Known limits

- It has been captured here only in headless Chrome with software rendering; frame rate on real hardware was not measured.
- This repository has no license file.
