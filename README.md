# Apartment walk-through planner

A 3D planner for a one-bedroom apartment: arrange furniture at real scale, try interior styles, and walk through the rooms. Works on phones and computers. No build step and no server code.

## Publish on GitHub Pages

1. Create a new repository on GitHub.
2. Upload every file in this folder to the top level of the repository (Add file > Upload files), then commit.
3. Open Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", then branch `main` and folder `/ (root)`, and save.
4. After a minute or two the site is at `https://YOUR-NAME.github.io/REPOSITORY/`.

## Run it on your computer

Open `index.html` in a browser.

## Files

- `index.html`: the whole app. Wall positions are in `WALLS`, furniture in `CAT`, layouts in `LAY`, styles in `STY`.
- `three.min.js`: Three.js r160 (MIT licence), the 3D engine.
- `manifest.webmanifest`, `icon-*.png`: name and icon when added to a phone's home screen.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

Saved layouts stay in each visitor's own browser. Use "Copy layout code" to move one to another device.
