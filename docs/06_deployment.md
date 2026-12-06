# Deployment and launch

## Hosting platforms (all must use HTTPS)
- InfinityFree: free hosting and the free subdomain `24b031054.freedev.app`, served over HTTPS.
- GitHub: the submission repository and the Lovable-synced source repository; GitHub Actions was used to build the static site without installing anything locally.
- Lovable: the vibe-coding platform where the site was generated and edited (its preview address is not the public URL).
- Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`): fonts loaded over HTTPS.

## Public URL
https://24b031054.freedev.app

## Release tag
`v1.0`, created on the final commit of the submission repository. The full 40-character commit SHA of the tag is given in the submission form.

## Launch date
6 December 2026

## Screenshots
Screenshots are in `docs/evidence/`: `deploy_filemanager.png` (files in `htdocs`), `deploy_site_ru.png` (the live site), `t01_ru_full.png`, `t02_kk_full.png`, `t03_en_full.png` (all languages), `t08_mobile_menu.png` (mobile), `t13_https_edge.png` (HTTPS) and `t18_lighthouse.png` (Lighthouse).

## Checks on hosted site
- Build: the GitHub Actions workflow "Build site" (run #1, successful, 18 seconds) built the static site from the Lovable-synced repository and produced the artifact `site` with `index.html`, `assets/`, `favicon.ico`, `robots.txt` and `_headers`.
- Upload: the contents of the artifact were uploaded to `htdocs` through the InfinityFree File Manager and copied to `src/` of the submission repository.
- After upload the public URL was tested on desktop (Chrome and Edge) and on a phone over mobile data, in Kazakh, Russian and English, including navigation, the 375 px layout, links and the HTTPS address. All tests are in `tests.csv` (22 tests, all PASS).

## Hosting limitations
- The host's browser check redirects the first visit to an address with `?i=1` and may set a technical cookie; this is done by InfinityFree, not by the site.
- Lighthouse mobile performance is 82, partly because of the host's check and fonts loaded from Google Fonts.
- Free hosting has no guaranteed uptime, and a new subdomain can take time to become available.
- The email link depends on the visitor's mail program.
