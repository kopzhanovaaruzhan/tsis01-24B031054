# Agent instructions

## Scope
Personal portfolio website of Aruzhan Kopzhanova (KBTU student) in Kazakh, Russian and English. One page with anchor sections. Static site only: no backend, no database, no authentication, no cookies. Out of scope: contact forms, blogs, login, analytics, any tracking.

## Commands
- `npm install` install dependencies
- `npm run dev` local development server
- `npm run build` production build into `dist/` (Vite `base` is `./`, so assets use relative paths)
- Deploy: upload the contents of `dist/` to `htdocs` on InfinityFree (File Manager); copy the same files to `src/` in the submission repository

## Conventions
- All user-visible text lives in one translations dictionary (kk, ru, en); never hard-code visible strings in components.
- Every language must have every key. A missing translation is a bug.
- Semantic HTML (`header`, `nav`, `main`, `section`, `footer`), one `h1`, visible focus styles, alt text on every image.
- Required markers: `data-testid="lang-kk|lang-ru|lang-en"` on the language buttons, `data-testid="menu"` on the mobile menu button, `data-section` on each section: intro, education, subjects, activities, projects, plans, contact, privacy.
- Language switch also sets `<html lang>` and `document.title`.
- Only HTTPS URLs and local assets. No unused packages, no placeholder lorem ipsum, no invented facts about the owner.
- Never publish grades, phone number, home address, student ID or documents.
- Commit messages: short, imperative, English (for example `Add privacy section translations`).

## Acceptance criteria
- Language can be switched to KK, RU and EN from any section; text, title and `<html lang>` all change (AC-01 to AC-04).
- Education and subjects are reachable from the navigation; subjects have no grades (AC-05, AC-06).
- No horizontal scrolling at 375 px; mobile menu works (AC-07, AC-08).
- Contact has no phone or address; privacy statement exists in all languages (AC-09, AC-10).
- All images have alt text and keyboard focus is visible (AC-11, AC-12).
- Full list with test mapping: `docs/requirements.csv` and `docs/tests.csv`.

- Public repository: no secrets or private data.
- All hosting platforms, URLs and assets use HTTPS.
