# Exact initial prompt (sent to Lovable)

- Tool: Lovable
- Sent: 2026-12-03, 11:51 (local time)
- Note: drafted with Claude (see ai/exchange-01.md), pasted into Lovable as written below.

---

Build a personal portfolio website for a university student. Single-page static site: React + Vite + Tailwind, NO backend, NO database, NO auth, NO React Router (use one page with anchor sections). It will be uploaded as static files to a free shared host, so set Vite base: './' so assets use relative paths. Do not use any http:// assets; only HTTPS or local files.

OWNER Name: Aruzhan Kopzhanova (kk: Копжанова Аружан, ru: Копжанова Аружан, en: Aruzhan Kopzhanova). 3rd-year student at KBTU (Kazakh-British Technical University), major "Computer Systems and Software":

kk: Есептеу техникасы және бағдарламалық қамтамасыз ету
ru: Вычислительная техника и программное обеспечение
en: Computer Engineering and Software Tagline idea: aspiring backend developer who also loves cinema franchises and knitting.
LANGUAGES (most important requirement) Full Kazakh, Russian and English versions of ALL text: navigation, buttons, section content, alt texts, page <title>, meta description. No untranslated strings. Use a single translations object (i18n dictionary in one file, e.g. src/i18n.ts), no heavy i18n library.

Three buttons in the header, visible at all times: <button data-testid="lang-kk">KK</button>, data-testid="lang-ru" (RU), data-testid="lang-en" (EN). On mobile, put the navigation in a hamburger menu whose button has data-testid="menu", but keep the three language buttons visible outside the menu if possible.
Clicking a language instantly updates all text, document.title, and sets document.documentElement.lang to "kk", "ru" or "en". Remember the choice in localStorage (wrap in try/catch). Default language: ru.
Mark the active language button with aria-pressed="true".
SECTIONS Each section must be a <section> with these exact attributes: data-section="intro", "education", "subjects", "activities", "projects", "plans", "contact", "privacy" (one section per value, in this order), each with an id for anchor navigation and a heading.

intro: name, tagline, 2-3 sentence friendly intro, profile photo (use a circular placeholder with initials "AK" until a real photo is added; the img/avatar must have alt text).
education: KBTU, 3rd year, major (see above). Previous high school: "[HIGH SCHOOL NAME – to be filled]".
subjects: completed subjects grouped by year/semester, names only, NO grades, NO scores, NO letter marks. Show as collapsible groups or cards. Year 1, Autumn: English Upper-Intermediate (B2); Information and Communication Technologies; Calculus 1; Linear Algebra for Engineers; Module of Socio-Political Knowledge (political science, sociology, cultural studies, psychology); Principles of Programming I. Year 1, Spring: Discrete Structures; English Upper-Intermediate (B2); History of Kazakhstan; Calculus 2; Principles of Programming II. Year 2, Autumn: Algorithms and Data Structures; Databases; Russian Language; Statistics; Physics I; Physical Education. Year 2, Spring: IT Audit; Web Development; Object-Oriented Programming and Design; Operating Systems and Systems Programming; Professional Kazakh Language (C2); Physical Education. Add a short "Learning portfolio" paragraph: focus on backend development; enrolled in elective courses in Go (Golang) and Spring.
activities: Hobbies: watching and analysing film franchises; knitting. Extracurricular/achievements: completed the course "Introduction to 1C".
projects: 2 placeholder cards "[Project name – to be filled]" with short description and a link slot. Links must only be added if safe; leave them as plain text for now.
plans: future plans: deepen backend skills (Go, Spring), build real backend projects, aim for a backend developer career.
contact: contact via email "[EMAIL – to be filled]" as a mailto link plus optional GitHub/LinkedIn link placeholders. No phone number, no home address.
privacy: short statement: this site publishes only information the author chose to share; no tracking, no cookies except a language preference stored in the browser; no grades, phone, address or documents are published.
DESIGN Original, calm, minimal, editorial feel: warm off-white background, deep burgundy accent (#7A1F3D), dark text, serif font for headings (Fraunces or Playfair Display via Google Fonts) and clean sans for body, with fallback fonts. Subtle fade-in / slide-up animation on sections (respect prefers-reduced-motion). Small hover effects on cards. Sticky header with anchor navigation. Add a subtle light/dark mode only if simple.

TECHNICAL / ACCESSIBILITY REQUIREMENTS

index.html: <meta charset="utf-8">, viewport meta tag, meaningful <title>, meta description, lang attribute.
Semantic HTML: header, nav, main, section, footer; one h1; proper heading order; visible focus styles; sufficient color contrast; skip-to-content link.
Every <img> has meaningful alt text (translated per language).
No horizontal scrolling at 375px width; fully responsive for mobile and desktop. Wide content must wrap.
No broken links, no missing files, no console errors, no unused packages or placeholder lorem ipsum.
Keep code simple and maintainable: separate components for Header, Section, SubjectGroup, and a content/translations file so content is separate from presentation.
Do not invent facts about the person beyond what is written above.
