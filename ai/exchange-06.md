---
id: 6
date: 2026-12-06
tool: Lovable (Chat mode, read-only)
model: not shown by the tool
stage: review
---
## Prompt summary
Read-only code review against my requirements and constraints on four axes (compliance, security and privacy, accessibility, maintainability), with at most 10 findings, each with severity, evidence and a suggested fix. Sent 2026-12-06 at 12:07; reply received at 12:07.

## Exact prompt
````text
This is a read-only request: do NOT change any code or files.

You are a senior code reviewer. Review this project against my requirements and constraints.

Requirements: FR-01/FR-02 language switch on every section updates text, title, meta description and html lang; FR-09 contact method without phone number or home address; FR-10 privacy statement; NFR-01 responsive from 375 px without horizontal scroll; NFR-03 accessibility (semantic HTML, one h1, alt text, visible keyboard focus, readable contrast); NFR-04 no grades, phone, address, student ID or documents published; NFR-05 everything over HTTPS and no secrets; NFR-06 no console errors; NFR-07 maintainability (all translations in one dictionary, clear structure).
Constraints: required markers data-testid="lang-kk|lang-ru|lang-en|menu" and data-section on the eight sections; only HTTPS; no unused code or packages; the site must work as static files.

Review these areas: src/routes/__root.tsx, src/components/portfolio/Portfolio.tsx, Header.tsx, Section.tsx, src/i18n.ts, the styles, package.json.
Review on four axes: (1) compliance with the requirements, (2) security and privacy, (3) accessibility, (4) maintainability.
Output a table: ID, axis, finding, severity (high, medium, low), evidence (file and quote), suggested fix.
Rules: do not invent problems; say so when you are not sure; at most 10 findings, most important first; include things that are already good only in one final line.
````

## Complete response
````text
| ID | Axis | Finding | Severity | Evidence (file and quote) | Suggested fix |
|---|---|---|---|---|---|
| REV-01 | Accessibility | Brand link violates WCAG 2.5.3 (Label in Name) by replacing visible text with author name | Medium | `src/components/portfolio/Header.tsx:15`<br>`<a href="#intro" className="brand" aria-label={t.name} ...>`<br>`<span className="brand-caption">{t.portfolio}</span>` | Update `aria-label` to include the visible text (e.g. `${t.name} — ${t.portfolio}`) so speech-to-text commands matching the visible label activate the link. |
| REV-02 | Accessibility | Button component suppresses global 3px focus outline, leaving only a faint 1px ring | Medium | `src/components/ui/button.tsx:7`<br>`"focus-visible:outline-hidden focus-visible:ring-1 focus-visible:ring-ring"` vs `src/styles.css:77`<br>`:focus-visible { outline: 3px solid var(--primary); outline-offset: 4px; }` | Remove `focus-visible:outline-hidden focus-visible:ring-1 focus-visible:ring-ring` from `buttonVariants` so buttons inherit the high-contrast global `:focus-visible` outline. |
| REV-03 | Accessibility | Navigation landmarks use action verb `t.menu` as accessible name and share identical labels | Medium | `src/components/portfolio/Header.tsx:19, 29`<br>`<nav className="desktop-nav" aria-label={t.menu}>`<br>`<nav id="mobile-navigation" className="mobile-nav" aria-label={t.menu}>` | Provide distinct, descriptive landmark names in `src/i18n.ts` (e.g. `mainNav: 'Основная навигация'` and `mobileNav: 'Мобильная навигация'`) instead of the toggle action "Открыть меню". |
| REV-04 | Compliance | Unused source module `src/hooks/use-mobile.tsx` violates zero-dead-code constraint | Medium | `src/hooks/use-mobile.tsx:5`<br>`export function useIsMobile() { ... }` | Delete `src/hooks/use-mobile.tsx` as responsive behavior is handled entirely via CSS media queries and header state. |
| REV-05 | Compliance | Favicon link uses an absolute root path (`/favicon.ico`), risking 404s when hosted under subdirectories | Low | `src/routes/__root.tsx:94`<br>`{ rel: "icon", href: "/favicon.ico", type: "image/x-icon" }` | Change `href` to relative `"./favicon.ico"` or `"favicon.ico"` to preserve compatibility with `vite.config.ts` (`base: './'`) on static hosting. |
| REV-06 | Accessibility | Multiple decorative inline Lucide icons lack `aria-hidden="true"` | Low | `src/components/portfolio/Portfolio.tsx:44, 45, 64, 75, 76, 100`<br>`<ArrowUpRight />`, `<ArrowRight />`, `<GraduationCap />`, `<Clapperboard />`, `<Check />`, `<ArrowUp />` | Add `aria-hidden="true"` to all decorative icon elements inside buttons, cards, and links. |
| REV-07 | Maintainability | Prettier formatting discrepancies cause `bun run lint` to fail with exit code 1 | Low | `package.json:11`<br>`"lint": "eslint ."` | Run `bun run format` (`prettier --write .`) to resolve quote and indentation mismatches across source files. |
| REV-08 | Accessibility | Sub-10px font sizes (8px–9px) on mobile viewports strain legibility | Low | `src/styles.css:296, 301, 304, 311, 317`<br>`.year-label { font-size: 8px; }`, `.subject-count { font-size: 8px; }`, `.site-footer p { font-size: 9px; }` | Increase the mobile font size floor to 11px–12px to preserve legibility for low-vision users. |
| REV-09 | Accessibility | Expanded mobile navigation drawer cannot be dismissed via the `Escape` key | Low | `src/components/portfolio/Header.tsx:8`<br>`const [open, setOpen] = useState(false);` | Add an `onKeyDown` listener closing the menu on `Escape` and restoring focus to the trigger button. |

Already compliant: Full FR-01/FR-02 live translation, document title, meta description and `html lang` synchronization; FR-09 verified mailto and GitHub links with no phone or address; FR-10 dedicated tri-lingual privacy statement; NFR-01 zero horizontal overflow at 375px; NFR-03 single semantic `h1` and WCAG AA contrast compliance across all color tokens; NFR-04 complete absence of grades, documents or student IDs; NFR-05 strict HTTPS and zero secrets; NFR-06 zero console errors or runtime warnings; NFR-07 centralized typed translation dictionary in `src/i18n.ts`; and complete retention of all required `data-testid` and `data-section` markers.
````

## Output used
Findings REV-01, REV-02 and REV-04 were accepted, and REV-08 was applied with different values (11 px and 12 px); they were implemented in exchange 08. REV-05 was rejected. The decisions with reasons are in docs/05_ai_review.md.

## Problems found
- REV-06 (icons without aria-hidden) contradicts the same tool's earlier read-only inspection (not saved as a separate exchange file), which said that all decorative icons have aria-hidden; it was not applied because the rendered DOM must show the real state first.
- REV-05 (absolute favicon path) does not apply because the site is served from the root of its domain.
- REV-03, REV-07 and REV-09 were not applied in this round because of the deadline and the limited credits; they are listed as remaining improvements.

## Changes made
REV-01, REV-02, REV-04 and REV-08 were implemented by Lovable in exchange 08 and committed to the GitHub repository (see the commit history of the portfol-io repository, 2026-12-06).

## Verification sources
- Each finding was compared with the source files and the rendered page.
- Manual accessibility tests T-11 and T-12 in docs/tests.csv.
