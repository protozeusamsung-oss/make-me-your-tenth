# Make Me Your Tenth: making-of site

Static GitHub Pages site: one `index.html` (HTML, CSS and vanilla JS, no build step) plus `assets/`.
Design inspired by michaelgatt.com: black, wide-tracked capitals, a floating "space view" of stills, an index view, a sentence navigation at the bottom.

## Publish on GitHub Pages
1. Create a repository (e.g. `make-me-your-tenth`) and upload `index.html`, `.nojekyll` and the whole `assets/` folder.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. Live after a minute at `https://<your-user>.github.io/make-me-your-tenth/`.

## Still to fill / edit
- **Session 1 duration** is set to 120 minutes (estimate) in `const SESSION1_MIN` in the `<script>`; hours update everywhere.
- **Video**: in `#player`, replace the `<img>` slideshow with
  `<iframe src="https://www.youtube.com/embed/VIDEO_ID" allowfullscreen></iframe>`.

## Navigation
- `+ Index` (top right), `+ Index view` (hero) or the `I` key open the full index; `Esc` closes it.
- The sentence at the bottom jumps to the story, the skills, the model and the cost.
- The current section is shown at the top centre.

## Contents of assets/
- `hd/` stills from the final 1080p cut (hero, film, journey, timeline)
- `refs/` the nine reference images
- `compare/` first vs final band keyframe (slider)
- `skills/` the four downloadable skills derived from Arminas Valunas' breakdown video
