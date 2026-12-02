# Chord Pads

Web layer for the Chord Pads Android app, served as GitHub Pages.

- Live site: https://hanitapps.github.io/chord-pads/
- The app fetches [`manifest.json`](./manifest.json) over HTTPS. If `version` is newer than the copy on the phone, it downloads this `index.html` and checks `sha256` before applying it.

This directory is the site root for the `main` branch of [hanitapps/chord-pads](https://github.com/hanitapps/chord-pads). `.nojekyll` tells GitHub Pages not to run Jekyll, so `index.html` is served as-is.
