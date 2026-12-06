# AI workflow and agentic review

## Context given to the agent
For the review (exchange 06) the agent was given: the functional and non-functional requirements by ID (FR-01, FR-02, FR-09, FR-10, NFR-01, NFR-03 to NFR-07), the constraints from AGENTS.md (required `data-testid` and `data-section` markers, HTTPS only, no unused code or packages, static output), and the files to review (`src/routes/__root.tsx`, `Portfolio.tsx`, `Header.tsx`, `Section.tsx`, `src/i18n.ts`, the styles and `package.json`). It was asked to review on four axes (compliance, security and privacy, accessibility, maintainability), to give at most 10 findings with severity and evidence, and not to invent problems. Earlier, the same tool inspected the project read-only (not saved as a separate exchange file) and ran a cleanup (exchange 05); both outputs are checked here as well.

## Review findings

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | REV-02: remove the classes that hide the 3px focus outline on buttons | accepted | The buttons showed only a faint 1px ring, which fails the visible-focus requirement (NFR-03, AC-12) | ai/exchange-08.md; src/components/ui/button.tsx; test T-12 |
| R-02 | REV-01: make the brand link aria-label include the visible text | accepted | The accessible name must contain the visible text (WCAG 2.5.3, Label in Name) | ai/exchange-08.md; src/components/portfolio/Header.tsx; test T-12 |
| R-03 | REV-04: delete the unused hook src/hooks/use-mobile.tsx | accepted | It was dead code; the constraints in AGENTS.md forbid unused code (NFR-07) | ai/exchange-08.md; deleted file src/hooks/use-mobile.tsx; test T-18 |
| R-04 | REV-08: raise the mobile font floor to 11 to 12 px | corrected | I accepted the aim but limited it to mobile widths with 11 px for small labels and 12 px for footer text, so that the 375 px layout does not break | ai/exchange-08.md; src/styles.css; test T-07 |
| R-05 | Exchange 03: manual step names the major "Information Systems" and the storage key `portfolio-lang` | corrected | The real major is Computer Engineering and Software and the real storage key is `portfolio-language` (src/i18n.ts); the wrong values were not used in docs/tests.csv | ai/exchange-03.md; src/i18n.ts; docs/tests.csv |
| R-06 | REV-05: change the favicon path to a relative path | rejected | The site is served from the root of its own domain (24b031054.freedev.app), so the absolute path works and the change would bring no benefit | test T-14; docs/06_deployment.md |
| R-07 | Earlier read-only inspection: react-dom, tailwindcss, @tailwindcss/vite, @tanstack/router-plugin and vite-tsconfig-paths are unused | rejected | The build and the CSS need them, and the tool itself kept them during the cleanup in exchange 05; removing them would have broken the build | ai/exchange-05.md; docs/06_deployment.md (build result); test T-22 |
