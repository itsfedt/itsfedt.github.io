# itsfedt.github.io

Personal portfolio site for Franck Emmanuel Tantchou Djangang. Single static
HTML file, no build step, deployed to GitHub Pages via GitHub Actions.

## Structure

```
index.html                     # the entire site (HTML + inline CSS + small inline JS)
cv.pdf                         # CV download — add this file yourself, not included
assets/
  tool.png                     # screenshot for the Bibliography Analysis Tool project
  project2-placeholder.png     # placeholder for the second project card
.github/workflows/deploy.yml   # GitHub Actions workflow, deploys on push to main
```

There is no build step. `index.html` is served as-is.

## Editing content

Every section in `index.html` is wrapped in an HTML comment like
`<!-- ============ PROJECTS ============ -->` so you can find it quickly.
Search the file for these to jump between: Hero, About, Projects, Experience,
Skills, Footer.

Anything that still needs real input is marked `<!-- TODO: ... -->` inline.
Search the file for `TODO` to find every open item, including:

- The GitHub profile/repo links in the hero and project links
- `./cv.pdf` — add the actual CV file at the repo root
- `./assets/tool.png` — add the real screenshot of the Bibliography Analysis
  Tool GUI, and fill in its caption
- The second project card, which is a commented, clearly marked template —
  duplicate the `<article class="project-card">` block, replace the
  placeholder text and TODOs, and remove the `template` class (it only exists
  to visually dim the placeholder card)

## Adding a project

1. Copy the `<article class="project-card template">` block in the Projects
   section.
2. Replace the image `src`/`alt`, caption, title, meta line, description,
   tech tags, and repo link.
3. Remove the `template` class from `project-card` on your copy.
4. Add the screenshot to `assets/`.

No CSS changes are needed — the card layout is shared.

## Dark mode

The page follows the OS `prefers-color-scheme` by default. The toggle button
in the top right lets a visitor override that; the choice is remembered via
`localStorage`. All colors are defined as CSS custom properties at the top of
the `<style>` block in `index.html`, so retheming means editing values in one
place.

## Deployment

`.github/workflows/deploy.yml` deploys the repository root to GitHub Pages on
every push to `main`, using the standard `actions/upload-pages-artifact` +
`actions/deploy-pages` flow (no separate `gh-pages` branch needed).

One-time setup in the repo on GitHub: **Settings → Pages → Build and
deployment → Source: GitHub Actions**. After that, pushing to `main` deploys
automatically.
