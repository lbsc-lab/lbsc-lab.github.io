# Content guide

## Homepage

Edit `index.html` for mission, hero, research summaries, profile biography, collaboration statement, and contact. Preserve the institutional-independence disclaimer. Profile placeholders are comments in the director section; insert verified ORCID, Scholar, OSF, LinkedIn, professional email, CV, and authorized photograph only after confirmation.

## Projects

Edit the static visible list in `projects.html` and corresponding records in `data/projects.json`. Keep IDs stable. Allowed statuses: Proposed, In Preparation, Active, Data Analysis, Manuscript Preparation, Completed, Archived. Only set a status when confirmed. `visibility` must be `public` before showing any record; remove confidential detail from every file and commit, not only the display page. The structured record supports: pillar, description, background, hypothesis, questions, objectives, methods, data sources, computational approaches, contributors, publications, GitHub, OSF, dataset DOI, outputs, update date, labels, and visibility.

## Publications

The static HTML in `publications.html` ensures records remain readable without JavaScript. Keep it synchronized with `data/publications.json` and `data/publications.bib`. Verify DOI, title, complete author list, journal details, publication year, and the director's author identity using publisher/DOI/ORCID/PubMed sources. Retain `scope: director-selected` for prior work; do not imply it was produced by LBSC. Check redistribution rights before adding abstracts.

## Open software and resources

Add only live, verified resources to `data/resources.json`. Include title, description, authors, version, language, license, install and documentation links, repository, DOI/Zenodo, citation, publication, and release date. The organization URL may be used where no project repository exists; do not invent repositories or statistics.

## Portuguese and news

Update `pt-br/index.html` and `pt-br/research.html` alongside English core content. Preserve the Brazilian academic register and valid `lang` and `hreflang`. Add news only for verified, public updates with real dates and durable page URLs; update sitemap after publishing.

## Metadata and navigation

When adding or removing public pages, update `sitemap.xml`, page title/description/canonical, language alternate links, and links from relevant navigation. Keep JSON-LD limited to entities and works actually represented on the site.
