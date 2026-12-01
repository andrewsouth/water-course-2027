# Water Course 2027 website

The public site for **International Challenges in Water Resources** (BYU Winter 2027 course and study abroad, built on GEOGLOWS and the SERVIR hubs).

## Where things live

- **Live site:** https://andrewsouth.github.io/water-course-2027/ (GitHub Pages from `main`; publishing is just a push)
- **Artifact copy:** https://claude.ai/artifact/XzuEQGkWRpRHUXckJx3mz1 (private; for co-directors)
- **Course documents:** `My Drive/BYU/Research/GEOglows/Water Course 2027/` (course design, syllabus drafts, travel budget, concept notes)
- **Decisions and open questions:** `Decisions and Open Questions.md` in that Drive folder. Read it before changing the site.
- **Official listing:** https://kennedy.byu.edu/isp-program/central-america-hydro-engineering (cost, deadlines, course numbers)

## How to update

1. Edit `index.html` here. It's a single self-contained page (inline CSS and JS).
2. To refresh the artifact, publish the page without the outer wrapper: drop everything before `<title>` (doctype, `<html>`, `<head>`, and the metas), the `</head><body>` pair after `</style>`, and the closing `</body></html>`.
3. Commit and push. The site is public, so ask Andrew before pushing.

## Rules

- This repo is public. Keep student names, hub contacts' personal details, budgets beyond the published cost, and internal discussion out of it. Those belong in the Drive folder.
- `_config.yml` keeps this file off the published site. Don't remove it.
- Follow the AJS Style Guide for writing (parentheses, not em dashes; Oxford comma). The page's visual design predates the guide and is intentionally its own.
