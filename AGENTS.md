# Agent instructions

## Scope
Personal portfolio website of Aruzhan Kopzhanova (KBTU student) in Kazakh, Russian and English. One page with anchor sections. Static site only: no backend, no database, no authentication, no cookies. Out of scope: contact forms, blogs, login, analytics, any tracking.

## Commands
The source project (TanStack Start with bun) lives in the Lovable-synced repository https://github.com/kopzhanovaaruzhan/portfol-io.
- `bun install` install dependencies
- `bun run dev` local development server
- `bun run test` run the existing automated tests (Vitest)
- `bun run build` production build with prerendered static output (Vite `base` is `./`, so assets use relative paths)
- Build and deploy without a local install: the GitHub Actions workflow "Build site" in the source repository builds the site and offers it as the artifact `site`; the contents of the artifact are uploaded to `htdocs` on InfinityFree (File Manager) and copied to `src/` in this repository

## Conventions
- All user-visible text lives in one translations dictionary (kk, ru, en) in `src/i18n.ts`; never hard-code visible strings in components.
- Every language must have every key. A missing translation is a bug.
- Semantic HTML (`header`, `nav`, `main`, `section`, `footer`), one `h1`, visible focus styles, an accessible name for every image-like element (the avatar uses `role="img"` with `aria-label`).
- Required markers: `data-testid="lang-kk|lang-ru|lang-en"` on the language buttons, `data-testid="menu"` on the mobile menu button, `data-section` on each section: intro, education, subjects, activities, projects, plans, contact, privacy.
- Language switch also sets `<html lang>` and `document.title`.
- Only HTTPS URLs and local assets. No unused packages, no placeholder text, no invented facts about the owner.
- Never publish grades, phone number, home address, student ID or documents.
- Commit messages: short, imperative, English (for example `Add privacy section translations`).

## Acceptance criteria
- Language can be switched to KK, RU and EN from any section; text, title and `<html lang>` all change (AC-01 to AC-04).
- Education and subjects are reachable from the navigation; subjects have no grades (AC-05, AC-06).
- No horizontal scrolling at 375 px; mobile menu works (AC-07, AC-08).
- Contact has no phone or address; privacy statement exists in all languages (AC-09, AC-10).
- Every image-like element has an accessible name and keyboard focus is visible (AC-11, AC-12).
- Full list with test mapping: `docs/requirements.csv` and `docs/tests.csv`.

- Public repository: no secrets or private data.
- All hosting platforms, URLs and assets use HTTPS.
