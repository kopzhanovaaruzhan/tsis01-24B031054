---
id: 5
date: 2026-12-06
tool: Lovable (Build mode)
model: not shown by the tool
stage: refactoring
---
## Prompt summary
Remove unnecessary code and packages without changing behaviour, in small safe steps: delete unused UI component files, then remove only provably unused dependencies, then run the build and the tests. Constraints: keep the versions of what stays; do not touch the Lovable config wrapper, vite.config.ts, the language logic, the translations, the test markers or the design. Sent 2026-12-06 at 12:00; reply received at 12:04.

## Exact prompt
````text
Remove unnecessary code and packages from this project without changing behaviour. Work in small safe steps and make sure the production build still passes.

Constraints:
- Keep package versions of everything that stays; do not upgrade anything.
- Do not touch the @lovable.dev/vite-tanstack-config wrapper, vite.config.ts, the Vite base './', the language-switching logic, the translations in src/i18n.ts, the data-testid and data-section markers, or the visual design.

Steps:
1. Delete only the files in src/components/ui that are not imported anywhere (check imports, including indirect ones from other ui files that stay). Keep button.tsx and anything the portfolio components import.
2. Then remove only dependencies that are provably unused: before removing each package, check that it is not referenced in CSS (for example @import "tw-animate-css"), in config files, in index/route files, or by any remaining file. The candidates are: @hookform/resolvers, zod, date-fns, tw-animate-css, recharts, vaul, cmdk, embla-carousel-react, input-otp, react-day-picker, react-hook-form, react-resizable-panels, sonner and unused @radix-ui packages. Do NOT remove react-dom, tailwindcss, @tailwindcss/vite, @tanstack/router-plugin or vite-tsconfig-paths unless you can prove nothing needs them.
3. Run the build and the existing tests and confirm they pass.

At the end give a table: removed item, why it was safe, and anything you decided to keep and why.
````

## Complete response
````text
I’ll remove only unreachable UI files and proven-unused packages, preserving versions, appearance, and portfolio behaviour.

The 45 unused UI files are removed; all 20 tests still pass. CSS still requires tw-animate-css.

Removed 45 unused UI files and 37 direct dependencies, preserving retained versions, protected files, and behaviour.

| Removed item | Why it was safe | Kept and why |
|---|---|---|
| All `src/components/ui/*.tsx` except `button.tsx` | Unreachable from remaining files, including indirect UI imports | `button.tsx`: imported by the portfolio and header |
| `@hookform/resolvers`, `react-hook-form` | No remaining form or resolver references | — |
| Direct `zod` dependency | No remaining project references | Transitive Zod: required by TanStack tooling |
| `date-fns`, `react-day-picker` | No remaining date/calendar references | — |
| `recharts` | Only used by the removed chart component | — |
| `vaul`, `cmdk` | Only used by removed drawer/command components | — |
| `embla-carousel-react`, `input-otp`, `react-resizable-panels` | Only used by removed carousel, OTP, and resizing components | — |
| `sonner` | Removed toast component was never mounted or imported | — |
| 25 unused `@radix-ui/react-*` packages¹ | No references remain in source, CSS, or configuration | `@radix-ui/react-slot`: used by Button |
| — | Still referenced in CSS | `tw-animate-css`: imported by `src/styles.css` |
| — | Required for rendering and framework integration | `react`, `react-dom`, TanStack packages, including `@tanstack/router-plugin` |
| — | Required by CSS and the configuration wrapper | `tailwindcss`, `@tailwindcss/vite`, `vite-tsconfig-paths` |
| — | Used by retained components or utilities | `lucide-react`, `class-variance-authority`, `clsx`, `tailwind-merge` |
| — | Outside the scoped cleanup or still required by tooling | All other packages, the unchanged Lovable wrapper, and files outside `src/components/ui` |

¹ Removed Radix suffixes: accordion, alert-dialog, aspect-ratio, avatar, checkbox, collapsible, context-menu, dialog, dropdown-menu, hover-card, label, menubar, navigation-menu, popover, progress, radio-group, scroll-area, select, separator, slider, switch, tabs, toggle, toggle-group, tooltip.

Verification: 20/20 existing tests passed; frozen-lockfile installation passed; automatic build checks report `build OK`; all nine Projects screenshots were pixel-identical at 375, 768, and 1200px across RU, KK, and EN.

Remaining limitation: standalone production build not independently verified—manual project builds are disabled in this environment.
````

## Output used
Removal of 45 unused files in src/components/ui (button.tsx kept) and 37 unused direct dependencies. All retained packages stay at their versions.

## Problems found
- An earlier read-only inspection of the project in Lovable (2026-12-06, 04:05; not saved as a separate exchange file) listed react-dom, tailwindcss, @tailwindcss/vite, @tanstack/router-plugin, vite-tsconfig-paths and tw-animate-css as unused; during the cleanup the tool kept them because the build and src/styles.css need them. That earlier list was wrong, and removing them would have broken the build.
- The tool could not run the standalone production build in its own environment, so the production build is verified separately.

## Changes made
Lovable committed the cleanup to the GitHub repository (see the commit history of the portfol-io repository, 2026-12-06). I kept its choices and did not remove any additional package by hand.

## Verification sources
- The tool's report: 20 of 20 tests pass, frozen-lockfile installation passes, and the Projects screenshots are identical before and after.
- The standalone production build is verified through the GitHub Actions build of the repository; its result is recorded in docs/06_deployment.md.
- Visual and functional checks of the deployed site (docs/tests.csv).
