# Board game scorer

An installable, offline score keeper for 2–8 players, with end-of-game calculators for Agricola and Harmonies and score cards for Yahtzee. Plain HTML, CSS and JavaScript: no build step, no dependencies.

## Run locally

    python3 -m http.server 8000

Open http://localhost:8000. The service worker needs localhost or HTTPS.

## Deploy

Serve this folder from any static host over HTTPS. All paths are relative, so a subfolder works.

When you change any file, raise the `CACHE` version in `sw.js`. Otherwise installed copies keep the old files.

## Data

Games are stored in `localStorage` on each device. Nothing is sent to a server.

## Fonts

Lilita One and Nunito Sans, both under the SIL Open Font License.
