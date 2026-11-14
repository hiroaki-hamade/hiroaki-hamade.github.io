# Hiroaki Hamade — research website

Static personal website for https://hiroaki-hamade.github.io/.
Plain HTML, CSS and one photograph. No JavaScript, animation, runtime dependencies or build step.

## Preview

Run `python3 -m http.server 8000 --bind 127.0.0.1` in this directory and open http://127.0.0.1:8000/.

## Edit

- Profile, research, and review status: `index.html`
- Layout and colors: `styles.css`
- Displayed photograph: `assets/portrait-photo.jpg`
- Search indexing: `robots.txt` and `sitemap.xml`
- Static GitHub Pages serving: `.nojekyll`

## Profile photograph

The 640 × 640 JPEG is a cropped, downscaled copy of the supplied photo, displayed in its original colors without effects. The square framing includes the raised arm, torso and shorts, trimming the empty upper sky. The full-resolution original is outside this repository and is not modified.

GPS, capture timestamps and source camera metadata are not copied into the web image. If published, the web photo will be publicly downloadable. Reference screenshots are excluded from Git.

## Publish to GitHub Pages

Keep changes local until publication is explicitly approved. Push to `main` in `hiroaki-hamade/hiroaki-hamade.github.io` only when requested. GitHub Pages deploys from **main / (root)**. Verify the deployment and the public page after pushing.
