# Subscription App

A small static website built with plain HTML and CSS.

## Overview
- **Project name:** Subscription App
- **Description:** Simple, responsive static site demonstrating a subscription UI built with semantic HTML and CSS.
- **Tech:** HTML5, CSS3 — no build tools required.

## Files
- `index.html` — main page
- `styles.css` — styles

## How I built this
- Structured the page with semantic sections (header, main, footer).
- Implemented layout and responsive behavior using Flexbox/Grid and media queries in `styles.css`.
- Tested by opening `index.html` in a browser and iterating on layout and colors.

## Run locally
Open `index.html` directly in any browser.

Optional: serve with a simple local server (recommended):

```bash
# using Python 3 (runs at http://localhost:8000)
python -m http.server 8000

# or with Node (http-server)
npx http-server -p 8000
```

## How to upload to GitHub
1. Create a new repository on GitHub (for example, `subscription-app`).
2. From your project folder, run:

```bash
git init
git add .
git commit -m "Initial commit — Subscription App"
git branch -M main
git remote add origin https://github.com/your-username/subscription-app.git
git push -u origin main
```

Replace `your-username` and `subscription-app` with your GitHub username and repository name.

## Publish with GitHub Pages
- Option A — Publish from `main` branch:
  - In the repository on GitHub -> Settings -> Pages, choose branch `main` and root `/`, then Save.
- Option B — Use `gh-pages` branch:

```bash
# create and push gh-pages branch (static files only)
git checkout -b gh-pages
git add .
git commit -m "Deploy to gh-pages"
git push -u origin gh-pages
```

After enabling Pages, your site will be available at `https://your-username.github.io/subscription-app/`.

## Notes
- No build step is required for this project — it's pure static HTML/CSS.
- Consider adding a `LICENSE` or contact information if you plan to share publicly.

---

If you want, I can also commit this README for you and push it to your GitHub. What would you like me to do next?
