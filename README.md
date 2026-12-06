# TSIS #01 personal website

## Student
Aruzhan Kopzhanova (Копжанова Аружан), Student ID 24B031054, group Tue, 13 - 16.
3rd-year student at KBTU, Computer Engineering and Software.

## Links
- Website (HTTPS): https://24b031054.freedev.app
- This repository: https://github.com/kopzhanovaaruzhan/tsis01-24B031054
- Vibe-coding platform: Lovable (no shareable project link; React source is synced to https://github.com/kopzhanovaaruzhan/portfol-io )

## Scope
A one-page personal portfolio in Kazakh, Russian and English: introduction, education, completed subjects, activities, projects, plans, contact and privacy statement. No backend, no login, no database. See `docs/01_requirements.md`.

## How to run
The website in `src/` is the production build (static files) exactly as uploaded to `htdocs` on InfinityFree.
- Local preview: open a terminal in `src/` and run `python -m http.server 8000`, then open http://localhost:8000
- Rebuild from source (repository https://github.com/kopzhanovaaruzhan/portfol-io): `bun install`, then `bun run build`; or run the GitHub Actions workflow "Build site" and download the artifact `site`. Upload its contents to `htdocs`.

## Repository map
- `src/` website files as uploaded to htdocs
- `docs/` requirements, privacy, design, testing, AI review, deployment, reflection, checkpoints
- `docs/requirements.csv`, `docs/tests.csv` traceability sources
- `docs/diagrams/` Mermaid sources, sitemap, wireframes
- `docs/evidence/` screenshots, initial prompt, first output
- `ai/` AI exchanges (`exchange-01.md` ...)
- `submission/` the five files for submission
- `AGENTS.md`, `LICENSES.md`, `submission.json`

> This repository is public. Never commit passwords, tokens, test logins or private data.
> Every hosting platform and public URL used in this project must work over HTTPS.

> In submission.json, `group` must be exactly one of: `Tue, 13 - 16`, `Tue, 16 - 19`, `Thu, 14 - 17`.
