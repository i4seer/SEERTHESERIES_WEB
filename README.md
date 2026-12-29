# Seer Stories website

Standalone novels by B. Carter at stories.i4seer.com.

Refresh with `python scripts/build_site.py --source C:/SEERTheSeries`. The optional source refresh requires Pillow, fonttools and beautifulsoup4, and exports all 21 current front covers and clean illustrations without rebuilding source books. A normal `python scripts/build_site.py` uses the saved artwork and copy.

The main theme follows The River Run cover: cream slab lettering, deep blue ink and copper sunset artwork. Each book page uses its own clean cover illustration and palette. The eight verified published novels appear on the shelves, followed by a development notice. News and retained detail pages preserve existing publication states; all purchase URLs are retained. Search/filter controls and behavior are removed.

Source records and hashes: `data/stories-artwork.json`. Cover font licenses are in assets/fonts. Artwork theme: assets/stories-cover-theme.css. The builder reapplies this theme and refreshes collection discovery on every run. CNAME and hosting configuration are unchanged; this refresh is local only.

## Domain links prepared October 31, 2026

This local project targets `https://stories.i4seer.com/`. Website links, metadata and page generators use the i4seer.com collection subdomains. The publisher bar links to i4Seer Home and all six collections, with a compact Collections menu on smaller screens. Family links open in the same tab; Amazon links remain unchanged. Local CNAME files are prepared for the target addresses. Deployment, GitHub Pages settings, DNS, redirects and validation are handled by the site owner. No deployment or validation is performed by this update. Historical verification records in docs retain their original addresses and dates.

## November 30, 2026 refresh

Refreshed covers, clean illustrations, approved jacket descriptions and current page counts for all 21 source novels (book01–book20 and book22). Source files are read from `C:/SEERTheSeries`; no source manuscripts or book builds are changed. Artwork source fingerprints include the approved jacket text.

Both supplied Amazon series views were checked in the browser. Eight Kindle editions are confirmed, with seven paperback editions. The newly published *The Future Knows* is added to the homepage shelf, published catalog, News, sitemap and its own `/books/the-future-knows/` page. Its Kindle link is `https://www.amazon.com/dp/B0HRPFPGXT`. The paperback view links this title back to the Kindle ASIN, so no paperback link is invented. The existing seven novels keep their verified Kindle and paperback links.

Publication evidence is saved in `docs/amazon-editions.json`; publication states and edition links are in `data/books.json`. Review, outlined and planned states for other titles are retained. The public shelves and related-book links show published titles only, with a development notice. The catalog has no search or filter controls. Navigation retains all seven collections, including Let It In. The existing Stories theme is retained. Changes are local; the owner handles GitHub, deployment and validation.


## Current cover refresh — December 29, 2026

Books now live under `C:/SeerPress`; this website is in `C:/SeerPress_Web/SEERTheSeries_WEB`. Run `python scripts/refresh_covers.py` (Pillow required) to import the current KDP front JPEGs and `images-print/background.png` paintings. This artwork-only command keeps reader copy, publication status, Amazon links, navigation and the existing theme. It records exact source paths, hashes and retained editions in `data/cover-refresh.json`; books without new exports retain their earlier artwork. The new command supersedes the older source-refresh paths below. A normal page build still uses saved local artwork. No Git or deployment actions.

## Shared author section

The About author section matches https://i4seer.com/about/#author, including its scarecrow image, caption, four-paragraph note, typography and responsive layout. Local artwork, font and stylesheet copies are in `assets/author-note/`; the content snapshot is `data/author-note.json`. `scripts/author_section.py` refreshes only this section. The available page builders call the renderer and refresh helper automatically.
