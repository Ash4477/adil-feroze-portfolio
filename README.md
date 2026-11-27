# Adil Feroze, portfolio

**Live at [www.adilferoze.tech](https://www.adilferoze.tech/)**

My personal site: experience, skills, my bigger builds, a list of every public repository, and **The Odin Files**, previews of my major builds and Odin Project apps, with real screenshots and short clips of each one in use.

It is plain static files with no build step: `index.html` plus the images and clips in `previews/`. The only outside request is the Anton and Barlow typefaces from Google Fonts, with system fonts as a fallback.

## Run it

Serve the folder, so the clips load the same way they do when hosted:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## How the previews were made

Each project was built from its own repository and run locally (Secure Nest and Zayro against their real backends with sample data in a local database), then captured in a headless browser. Screenshots are 960×600 WebP files, and the clips are short muted H.264 MP4s. The weather app preview uses sample data, because live APIs were not reachable while recording.

## Edit it

All content and styles are in `index.html`. Gallery cards are the `button.pv` elements, and each opens the `dialog` whose id is `d-` plus the card's `data-open` value. To add a project, add its `name.webp` (and optional `name.mp4`) to `previews/`, then add a card and a dialog.
