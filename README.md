# LBSC website

Static, zero-build website for the Laboratory of Biological Systems and Complexity. The site uses semantic HTML, CSS, small vanilla JavaScript enhancements, SVG, Canvas, and native browser features. GitHub Pages can serve the repository root directly from `main`.

## Structure

- `index.html`, `styles.css`, `script.js`: homepage, design system, and progressive enhancements.
- `research.html`, `projects.html`, `publications.html`, `teaching.html`, `collaborations.html`, `open-science.html`: expanded content.
- `models/`: interactive Kuramoto and Rescorla–Wagner teaching simulations.
- `pt-br/`: Brazilian Portuguese core pages.
- `data/`: editable JSON project/publication/resource records and BibTeX.
- `assets/`: original SVG marks and social sharing image.
- `docs/`: content guide, launch checklist, model notes, and QA report.
- `robots.txt`, `sitemap.xml`, `.nojekyll`, `404.html`: GitHub Pages and discovery support.

There is no build step, dependency install, server side component, or third-party runtime library.

## Preview locally

From the repository root on Ubuntu 24.04:

```bash
python3 -m http.server 8000
```

On Windows 11 PowerShell:

```powershell
py -m http.server 8000
```

Open <http://localhost:8000/>. Use a local HTTP server rather than opening files directly so relative paths behave like GitHub Pages.

## Updating content

Edit the relevant HTML for static-first page content. `projects.html` has visible static records; `data/projects.json` is the structured maintenance source and includes fields for background, hypothesis, questions, methods, data, approaches, contributors, links, outputs, status, date, and visibility. Do not publish nonpublic records. See [docs/CONTENT_GUIDE.md](docs/CONTENT_GUIDE.md).

For publications, verify each bibliographic record against the publisher/DOI record and author identity before editing `data/publications.json`, `data/publications.bib`, and the static HTML in `publications.html`. The director's bibliography must remain separate from work produced through LBSC.

Director profile fields and social/profile URLs are in `index.html`. Missing items are identified with HTML TODO comments. Add only verified public URLs; do not add placeholder links or personal contact information.

Portuguese pages live under `pt-br/`. Preserve names, DOI identifiers, and publication titles in their original language. Update both language versions when a core page changes, plus `hreflang` and sitemap entries.

To add news, publish a dated article with a permanent URL, link it from `news.html`, then add a sitemap entry. Leave the page as an empty state until verified public updates exist; no RSS feed is published without actual entries.

## Interactive models

The model pages explain assumptions and equations in MathML. Their JavaScript files are independent and dependency free. Consult [docs/MODELS.md](docs/MODELS.md) before changing numerical parameters or interpretation. Simulations are educational and not research findings or clinical prediction tools.

## Deploy on GitHub Pages

1. Review founder-confirmation items in [docs/LAUNCH_CHECKLIST.md](docs/LAUNCH_CHECKLIST.md).
2. Commit site files to the repository's `main` branch.
3. In GitHub repository settings, open **Pages** and select **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save and wait for GitHub Pages to publish `https://lbsc-lab.github.io/`.
5. Check the deployed homepage, paths, sitemap, canonical URLs, language links, and models over HTTPS.

No GitHub Actions workflow or custom domain is required. For a future custom domain, configure the domain with the DNS provider and GitHub Pages settings, then update every canonical URL, `robots.txt`, `sitemap.xml`, Open Graph URL, JSON-LD `@id`, and README reference together. Do not commit a `CNAME` until a domain is authorized and configured.

## Git basics and backups

```bash
git status
git add index.html styles.css script.js research.html projects.html publications.html data docs
git commit -m "Build LBSC static website"
git log --oneline
```

Create backups by pushing to the authorized remote or exporting a Git bundle:

```bash
git bundle create lbsc-backup.bundle --all
```

Restore a file from a prior commit with `git restore --source <commit> -- path/to/file` after reviewing the diff. Keep credentials and unpublished research data out of Git history.

## Accessibility, responsiveness, and licensing

The stylesheet includes visible focus, skip links, a mobile navigation control, system and persisted theme selection, and reduced motion. Check keyboard use and viewport widths including 320, 375, 768, 1024, 1440, and 1920 pixels before release. See QA notes in `docs/QA_REPORT.md`; no Lighthouse scores are claimed because Lighthouse was not run in this environment.

Root `LICENSE` applies to website source code (MIT). Site prose and original educational illustrations are proposed for CC BY 4.0 where eligible; third-party work, publications, datasets, software, logos, and marks may have distinct rights. Licensing details and unresolved founder choices are documented in `open-science.html`.
