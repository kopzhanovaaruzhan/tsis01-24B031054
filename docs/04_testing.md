# Testing, security and quality

## Automated checks
- Unit tests (Vitest, command `bun run test`): 20 tests in 2 files pass, as reported by Lovable in `ai/exchange-03.md` and again after the cleanup and review fixes (`ai/exchange-05.md`, `ai/exchange-08.md`). They cover the language preference (default, storage, blocked storage, unsupported value), the order of the eight sections, subject counts without grades, the school, the contact and project data, and the wording about the elective courses.
- Browser console check on the deployed site (`docs/evidence/t11_console_checks.png`): 28 checks, all PASS. It verifies the eight `data-section` blocks, the three language buttons, the menu button, charset and viewport meta tags, absence of `http://` resources, and for each of KK, RU and EN the `html lang`, the page title, no horizontal scrolling and no placeholder text.
- Lighthouse in mobile mode on the deployed site (`docs/evidence/t18_lighthouse.png`): Performance 82, Accessibility 100, Best Practices 100, SEO 100. Lighthouse noted that the address is redirected to `?i=1` by the host's browser check.
- Source and dependency inspection with Lovable (read-only): no secrets, no `.env` files, no analytics or tracking, only HTTPS URLs.

## Manual user testing
- Self-testing on desktop (Chrome and Edge) and on a phone over mobile data: all three languages, navigation, subjects, contact, privacy, keyboard focus, 375 px layout and mobile menu (tests T-01 to T-15, T-22 in `tests.csv`).
- Test with another person (T-20): the author's sister, without help from the author, completed the given tasks (find the major, switch the site to Kazakh, find how to make contact, open the UniHub project). Her comment about the design: pleasant and cute. She is not named here.

## Defects and corrections
| ID | Defect | Found by | Correction |
| --- | --- | --- | --- |
| D-01 | In the first version personal placeholders remained (school, email, projects, links) | Author, Lovable report | Replaced with real content in the redesign step (`ai/exchange-07.md`) |
| D-02 | Russian text said the author studies Go and Spring, while she is enrolled in the electives | Author | Wording changed to "enrolled" in all three languages; an automated test checks it |
| D-03 | The "Open UniHub" link ran past the edge of its card and was partly invisible | Author | Fixed with a CSS-only change in `ai/exchange-04.md` |
| D-04 | Five wording problems in the Kazakh text, one of them factual (Spring called a language) | Review of the translations file with an AI assistant, checked by the author | Corrected in `src/i18n.ts` before the final build |
| D-05 | The privacy statement said there is no tracking, but fonts are loaded from Google Fonts | Dependency inspection | A sentence about Google Fonts was added in all three languages |
| D-06 | Button focus outline was almost invisible, very small fonts on mobile, an unused hook | Code review (`ai/exchange-06.md`) | Fixed in `ai/exchange-08.md` (REV-01, REV-02, REV-04, REV-08); the decisions are in `05_ai_review.md` |
| D-07 | The email link asks which program to open on a computer without a default mail program | Author, test T-14 | Not a defect of the site; the address is also written as text; recorded as a limitation |

Review findings REV-03 (distinct names for the two navigation landmarks), REV-07 (code formatting) and REV-09 (close the mobile menu with the Escape key) were not applied because of the deadline and limited credits. They are listed as next improvements in `07_reflection.md`.

## HTTPS, input validation, secrets, authentication, failure handling, backup
- HTTPS: the site is served over HTTPS on InfinityFree; the `http://` address redirects to `https://` (T-13). All external resources (Google Fonts, project and profile links) use HTTPS (T-19).
- Input validation: not applicable, the site has no forms or text inputs and sends nothing to a server.
- Secrets: no keys, tokens, passwords, `.env` files or hosting credentials in the source or in the repository; the Lovable project link is not shared because it would give access to the whole account.
- Authentication: none; the site has no login and no private area (`has_auth: false`).
- Graceful failure: if browser storage is blocked, the site falls back to Russian (automated test); a wrong address such as `/#xyz` opens the home page (T-21).
- Backup: the source is stored in two GitHub repositories (the Lovable-synced source repository and the submission repository), and a copy of the built site was downloaded to the author's computer as a zip file.
