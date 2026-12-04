# Lily Point-Lines

A procedural lily flower study rendered as a 3D point-and-line scene with WebGL. The flower is assembled from generated petal surfaces, leaves, stamens, and fine point details, then gently animated in a dark scene.

> The image below is an illustrative artwork preview, not a direct screenshot of the running WebGL animation. The included `index.html` contains the original interactive scene.

## Preview

![Illustrative Lily Point-Lines preview](previews/lily-point-lines-preview.svg)

## Run

Open [index.html](index.html) in a modern browser with WebGL enabled. No build step, package manager, or external assets are required.

For a local web server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000/.

## Interaction

- Move the pointer to gently influence the viewing angle.
- Press `Space` to pause or resume the animation.

## Implementation notes

- WebGL rendering with custom vertex and fragment shaders.
- Procedural petal surfaces and point-based flower details.
- Generated leaves, a bud, stamens, and a secondary wilted flower.
- Animated scene rotation with smooth pointer response.

A modern browser with WebGL support is required. Hardware acceleration is recommended for smooth rendering.

## GitHub Pages

Enable **Settings → Pages → Deploy from a branch → main → /(root)** to publish the animation as a live website.
