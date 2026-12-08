# UNSEEN — restructured project

## Run / host

Keep the entire folder structure intact. Open `index.html` through a web server or host it with GitHub Pages. The game loads maps and media from sibling folders, so opening only `index.html` or moving it away from the folders will break those assets.

## Project layout

- `index.html` — main game (about 366 KB)
- `maps/hospital.html` — Abandoned Hospital map
- `maps/monastery.html` — Monastery map
- `maps/santa-cove.html` — Santa's Cove map
- `assets/images/` — extracted image assets
- `assets/audio/` — extracted soundtrack and sound assets

## GitHub upload

1. Extract `UNSEEN_restructured.zip`.
2. Open your GitHub repository and upload the contents of the `UNSEEN_restructured` folder, not the ZIP file.
3. Keep `index.html`, `maps/`, and `assets/` at the repository root (same level).
4. If the website uploader limits how many files you can add at once, upload the assets in more than one batch. Every individual file in this package is below 25 MB.
5. Enable GitHub Pages for the repository if you want it hosted as a website.

Do not upload only `index.html`: it now loads its maps and media from these folders.
