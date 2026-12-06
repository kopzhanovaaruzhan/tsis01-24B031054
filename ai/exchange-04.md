---
id: 4
date: 2026-12-06
tool: Lovable (Build mode)
model: not shown by the tool
stage: debugging
---
## Prompt summary
Fix one layout bug with the smallest CSS change: the "Open UniHub" link on the UniHub project card ran past the bottom edge of the card and was partly invisible. Constraints: change only the CSS of .project-card, .project-body and .project-link-slot; keep the structure, translations, test markers and design. Sent 2026-12-06 at 11:57; reply received at 11:57.

## Exact prompt
````text
Fix one layout bug with the smallest possible change.

Bug: in the Projects section, on the UniHub project card, the link text "Open UniHub" (with the arrow icon, class project-link-slot) runs past the bottom or the right edge of the card and is partly invisible. Please check the card at 375 px, 768 px and 1200 px.

Constraints:
- Change only the CSS (and a class name if truly necessary) for .project-card, .project-body and .project-link-slot. Do not change the structure of Portfolio.tsx, the translations in src/i18n.ts, the data-testid and data-section markers, or the language-switching logic.
- Do not redesign anything; keep the pastel style.
- The link must stay inside the card in all three languages (Kazakh and Russian link texts are longer than the English one).

After the fix, explain in two sentences what the root cause was and what you changed.
````

## Complete response
````text
I’ll check the card at all three widths and make the smallest CSS-only fix for all three languages.

The body’s `height: calc(100% - 142px)` assumed a fixed image height, pushing the link below the card where it was clipped. I changed only `.project-card` and `.project-body` CSS to use flexible sizing, preserving the pastel design and verifying the text and arrow stay inside at 375, 768, and 1200 px in all three languages.
````

## Output used
The CSS change to .project-card and .project-body: flexible sizing instead of a fixed height calculation.

## Problems found
- Root cause: the card body used `height: calc(100% - 142px)`, which assumed a fixed image height, so the link was pushed below the card and clipped. The component code (Portfolio.tsx) was not the cause; the problem was in the CSS.
- The tool verified the layout only in its own preview, so the result is checked again on the deployed site.

## Changes made
Lovable changed only the CSS of .project-card and .project-body and committed it to the GitHub repository (see the commit history of the portfol-io repository, 2026-12-06).

## Verification sources
- The author checked the Projects section in the browser and the link is fully visible inside the card.
- Layout tests on the deployed site (docs/tests.csv, T-07 and T-22).
