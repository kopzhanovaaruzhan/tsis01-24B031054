# Design

## Sitemap and wireframes
One page (`index.html`) with anchor sections. Sources: `diagrams/sitemap.mmd`, `diagrams/wireframe_desktop.svg`, `diagrams/wireframe_mobile.svg`.

````mermaid
flowchart TD
  Home["index.html (single page)"] --> H["Header: nav + KK / RU / EN + menu button on mobile"]
  Home --> S1["#intro"]
  Home --> S2["#education"]
  Home --> S3["#subjects"]
  Home --> S4["#activities"]
  Home --> S5["#projects"]
  Home --> S6["#plans"]
  Home --> S7["#contact"]
  Home --> S8["#privacy"]
````

## UML diagrams
- Sequence diagram of language switching: `diagrams/sequence_language_switch.mmd`
- Component diagram of the site and its build/deploy chain: `diagrams/component_architecture.mmd`

Both are editable Mermaid sources and can be rendered on GitHub or at mermaid.live.

## Architecture and page structure
- Code is generated with Lovable (React, Vite and Tailwind CSS) and built into static files (HTML, CSS, JS) with `npm run build`.
- The build output is uploaded to `htdocs` on InfinityFree and published over HTTPS on a free `freedev.app` subdomain; the same files are stored in `src/`.
- Page structure: Header (navigation and language buttons), `main` with eight `section` blocks marked `data-section`, Footer.
- No backend, database or authentication; nothing is sent to a server.

## Navigation
Sticky header with anchor links (About, Education, Projects, Plans, Contact) and a skip-to-content link. On narrow screens the navigation collapses into a menu opened by a button with `data-testid="menu"`; the language buttons stay visible in the header.

## Language switching
All visible text is stored in one dictionary with `kk`, `ru` and `en` keys. Clicking a button (`data-testid="lang-kk" | "lang-ru" | "lang-en"`) changes the current language in application state; all sections re-render, `document.title`, the meta description and `<html lang>` are updated, and the choice is remembered. Default language is Russian. No page reload and no change of scroll position, so the visitor does not lose their place.

## Storage
Only the chosen language is stored, in the browser's `localStorage` (wrapped in try/catch so the site also works when storage is blocked). No cookies, no server-side storage, no personal data stored.

## Design decisions and trade-offs
| ID | Decision | Alternatives | Trade-off |
| --- | --- | --- | --- |
| D-01 | One page with anchor sections | Separate page per section | Faster to read, simpler language switching and hosting; but a long page and no separate URLs per section |
| D-02 | Client-side dictionary for translations, no i18n library | Separate HTML files per language, or an i18n library | One source of truth, instant switching and fewer dependencies; but all languages are loaded at once and the language is not in the URL, which is weaker for search engines |
| D-03 | Static site with `mailto:` contact | PHP contact form on InfinityFree | No backend, no validation or spam handling and nothing to attack; but the email address is visible to scrapers, so the university address is used |
| D-04 | Generate the first version with Lovable (React) | Hand-written HTML/CSS/JS | Fast and polished first version; but a build step is needed before upload and the generated code must be reviewed and cleaned |
| D-05 | Redesign from beige and burgundy to a light pastel style (lavender and mint, Montserrat and Inter) | Keep the first design and spend the remaining time on content only | See "Design evolution" below |

## Design evolution
The first design (warm beige background, burgundy accent, serif headings) was specified in the initial prompt. When the author saw the result she found it generic and dull, and not her own style. She asked for a different direction and chose a light pastel look: very light lavender-white background, soft lavender and mint accents, dark text for strong contrast, Montserrat headings and Inter body text with Cyrillic and Cyrillic Extended subsets so Kazakh letters render correctly. The redesign prompt also fixed everything that must not change (page structure, language switching and the required `data-testid` and `data-section` markers), so the redesign could not break the test markers.

**Outcome: the new design is excellent.** After reviewing the result the author's assessment is that it is a large improvement over the first version, and that the decision to redesign was clearly worth it.

**Cost of the decision:** it was made with little time left, and a visual redesign uses many Lovable credits. The credits ran out right after this change, so Lovable could not complete its own final desktop and 375 px visual check; the author does that check manually (tests T-07 and T-08). Small defects found after the redesign (a link running past a card edge, arrows on non-clickable cards) are recorded in `05_ai_review.md`.

## Reused components
Reused libraries, fonts and icons, with owner and license, are listed in `../LICENSES.md`. The list must match `package.json` of the final build.
