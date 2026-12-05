# OptiFine Sky → Custom Skyboxes Converter

A static, client-side tool for GitHub Pages. It converts OptiFine 3×2 cube-map sky PNGs into 2:1 equirectangular panoramas and exports PNGs or a ready-to-test resource-pack ZIP.

## GitHub Pages setup

1. Create a GitHub repository.
2. Upload **all files from this folder** (`index.html`, `README.md`, `.nojekyll`) to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your branch (usually `main`) and folder `/ (root)`, then save.
6. Open the published Pages URL after deployment finishes.

No build step, framework, server, or API key is required.

## Use

- Upload one OptiFine resource-pack ZIP, or one/more individual PNG images.
- For ZIP input, sky images are searched under `optifine/sky/` or `mcpatcher/sky/`.
- Select output size, panorama rotation, and Minecraft target version.
- Click **Als Resource Pack speichern** to download a ZIP, or download individual PNGs.

All image processing happens locally in the browser. Files are not uploaded.

## Output layout

`assets/customskyboxes/sky/<world-folder>_<filename>.png`

Example: `assets/minecraft/optifine/sky/world0/sky1.png` becomes `assets/customskyboxes/sky/world0_sky1.png`.

The tool preserves `pack.png`. By default it generates a fresh `pack.mcmeta` for the selected target version. You can instead choose to preserve the original metadata.

## Important compatibility note

The output path and naming convention are retained from the supplied converter specification. This package has **not** been verified against the Java mod's loader implementation because the mod source code was not included. Before distributing packs to users, confirm that the mod loads `assets/customskyboxes/sky/*.png` and uses the same filename keys (for example `world0_sky1`).

## Limitations

- One ZIP resource pack per conversion run (multiple individual PNGs are supported).
- ZIP64 and encrypted ZIP archives are not supported.
- PNG files only.
- Browser support is required for `createImageBitmap`, `OffscreenCanvas`, and `DecompressionStream` (current Chromium-based browsers and recent Firefox versions).
