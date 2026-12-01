# Portfolio: Ruoshui (Water) Tian

A single-page, static site: `index.html` contains all HTML, CSS, and JS. There's no build step.

## Editing content

All content is in the `DATA` object near the top of `index.html`.

- Empty strings and empty lists are hidden on the live page. Unfinished fields are marked `TODO`.
- Research items use `completed` and `ongoing` lists, so finished results and open objectives display separately.
- Set `featured: true` on a project to show it as a large card.
- The timeline is built automatically from each item's `start: "YYYY-MM"`.
- Filter chips and their counts come from each item's `categories`.

### Images

Put images in `images/` and set `image: "images/your-file.png"` on an item. With no image, the card shows a compact icon header. If the path is wrong, it falls back to that header.

### Remaining TODOs

| Field | Where |
|---|---|
| GitHub / LinkedIn / Resume URLs | `DATA.profile.links` (hidden until set) |
| IEEE-HKN membership | `DATA.profile.hknConfirmed` → `true` (adds it to the hero, About, and Beyond the lab) |
| Card images (optional) | `image` on each research or project item |
| ML Music Transcription course name and result | `projects` → `drums` |
| Audio DG ongoing objectives (optional) | `research` → `audio.ongoing` |

## Deploying to GitHub Pages

1. Create a repository. For the URL `https://<username>.github.io`, name it `<username>.github.io`. Any other name works too, and is served at `https://<username>.github.io/<repo>/`.
2. From this folder:
   ```sh
   git init
   git add index.html README.md images
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages → Build and deployment**. Set **Source** to *Deploy from a branch*, **Branch** to `main` and folder to `/ (root)`, then save.
4. The site goes live at the URL shown on that page within a minute or two.

If you add a resume, put `resume.pdf` next to `index.html`, set `resume: "resume.pdf"`, and commit it.

## Previewing locally

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```
