# Flow Field Atelier

Generate flowing line artwork with a repeatable seed, adjustable path count and curvature, and PNG export.

![Flow Field Atelier running in Electron](docs/demo.webp)

## Run locally

Install Node.js 24 and npm. From the repository directory, run:

```sh
npm ci
npm start
```

The first command installs the locked dependencies. The second opens the desktop window and may download the pinned Electron runtime on first launch. All artwork is processed locally. The app requires no account or API key.

## Use the app

Adjust the seed, number of paths, curvature, or palette. Choose **Ribbons** for the layered sine field, **Eddy** for circulation around a seeded center, or **Tidal drift** for bands of changing flow. Next seed advances to another deterministic composition. Export saves the current 1000 × 640 PNG. In a browser, it downloads the file directly.

The field is generated locally using seeded pseudo-random starting positions.

## Project layout

- `main.cjs` creates the Electron window and handles native export dialogs.
- `preload.cjs` exposes the small set of desktop operations available to the renderer.
- `app.js` manages shared controls, canvas input, and export encoding.
- `tool.js` contains this app's drawing and editing logic.

## Verify

```sh
npm test
```

The test starts an offscreen Electron window, changes a real editor control, verifies the resulting artwork, and checks the encoded export. On a headless Linux host with Xvfb, use `xvfb-run -a npm test`.

## Field proofs (browser)

Keep a seed fixed and compare two palettes or flow patterns before exporting.

Choose **Capture A** below the workspace, adjust the controls, then choose **Capture B**. The two snapshots stay fixed while you experiment. Replace B to try another variation. A new A starts a fresh pair. Clear pair discards both without changing the current view. Captures are local to this page and disappear on reload.

![Two captured browser results](docs/comparison.webp)
