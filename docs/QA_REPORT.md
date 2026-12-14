# Quality assurance report

## Completed checks

- Reviewed the initially empty `website/` directory and repository root; no existing site assets were overwritten.
- Added root-served relative assets, root `index.html`, stylesheet, script, sitemap, robots file, favicon, and `.nojekyll` for GitHub Pages.
- Added two simulations with explicit equations, seeded/reset behavior, parameter controls, explanatory limitations, and CSV export for the learning model.
- Added a static publication bibliography and separate LBSC-produced publication empty state.
- Added English and Brazilian Portuguese core pages, canonical metadata, language alternates, and structured organization/person JSON-LD on the home page.
- No third-party runtime libraries, analytics, external fonts, or build tooling are required.

## Not measured or fully exercised

- No browser automation, Lighthouse, screen-reader audit, HTML/CSS validator, or screenshot capture was available during this build. No performance, accessibility, or SEO scores are claimed.
- Cross-browser appearance, all listed responsive widths, JavaScript-disabled navigation, model numeric output, and external destination availability still need launch review.
- Some secondary page templates use simplified navigation compared with the homepage.
- The publication page includes a 2018 work for which the DOI and complete journal citation were not independently verified in the available sources; the visible record links to the author's OpenAlex record and explicitly flags incomplete metadata. Confirm before expanding it.
- News is intentionally empty; no RSS feed exists without verified news records.
