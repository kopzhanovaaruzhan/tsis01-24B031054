---
id: 1
date: 2026-12-03
tool: Claude (claude.ai chat)
model: Claude Sonnet 5.5
stage: planning
---
## Prompt summary
The author supplied the content for the website (education, major in three languages, interests, learning direction, plans) following the required website content from the assignment slides, attached screenshots of her own study record for the list of completed subjects, and asked Claude to write the prompt for Lovable. Claude wrote a structured prompt with languages, sections, test markers, design and accessibility rules. That prompt was then sent to Lovable on 2026-12-03 at 11:51 (local time); see docs/evidence/initial_prompt.md.

## Exact prompt

````text
Home page with a short introduction and clear language selector
Копжанова Аружан, Kopzhanova Aruzhan. [age removed]
● Education: KBTU, major, and previous high school
3 year student, computer system and software
Есептеу техникасы және бағдарламалық қамтамасыз ету
Вычислительная техника и программное обеспечение
● Completed subjects or selected learning portfolio with accurate
descriptions
completed subjects are on photo
learning portfolio это типо в каком направлении я хочу развиваться? хочу в бэкенде разбираться. записалась на элективке Голанг и Spring
● Hobbies, achievements and extracurricular activities
хобби смотреть кинофраншизы и разбираться в них, вязание
закончила курс интродакшн ту 1C
Projects or evidence of skills, with links only when safe to publish
● Future study or career plans
очу в бэкенде разбираться. записалась на элективке Голанг и Spring
● Contact or professional links and a short privacy statement
● Accessible navigation, meaningful page titles, alternative text
and responsive layout

можешь сам создать промпт для ловабл
````

## Complete response
The complete response is the Lovable prompt, which is saved word for word in docs/evidence/initial_prompt.md, followed by these notes from Claude:

````text
Ниже готовый промпт для Lovable: скопируй его целиком в один блок и отправь. Сохрани его как «exact initial prompt», он понадобится для сдачи.

```
Build a personal portfolio website for a university student. Single-page static site: React + Vite + Tailwind, NO backend, NO database, NO auth, NO React Router (use one page with anchor sections). It will be uploaded as static files to a free shared host, so set Vite `base: './'` so assets use relative paths. Do not use any http:// assets; only HTTPS or local files.

OWNER
Name: Aruzhan Kopzhanova (kk: Копжанова Аружан, ru: Копжанова Аружан, en: Aruzhan Kopzhanova). 3rd-year student at KBTU (Kazakh-British Technical University), major "Computer Systems and Software":
- kk: Есептеу техникасы және бағдарламалық қамтамасыз ету
- ru: Вычислительная техника и программное обеспечение
- en: Computer Engineering and Software
Tagline idea: aspiring backend developer who also loves cinema franchises and knitting.

LANGUAGES (most important requirement)
Full Kazakh, Russian and English versions of ALL text: navigation, buttons, section content, alt texts, page <title>, meta description. No untranslated strings. Use a single translations object (i18n dictionary in one file, e.g. src/i18n.ts), no heavy i18n library.
- Three buttons in the header, visible at all times: <button data-testid="lang-kk">KK</button>, data-testid="lang-ru" (RU), data-testid="lang-en" (EN). On mobile, put the navigation in a hamburger menu whose button has data-testid="menu", but keep the three language buttons visible outside the menu if possible.
- Clicking a language instantly updates all text, document.title, and sets document.documentElement.lang to "kk", "ru" or "en". Remember the choice in localStorage (wrap in try/catch). Default language: ru.
- Mark the active language button with aria-pressed="true".

SECTIONS
Each section must be a <section> with these exact attributes: data-section="intro", "education", "subjects", "activities", "projects", "plans", "contact", "privacy" (one section per value, in this order), each with an id for anchor navigation and a heading.

1. intro: name, tagline, 2-3 sentence friendly intro, profile photo (use a circular placeholder with initials "AK" until a real photo is added; the img/avatar must have alt text).
2. education: KBTU, 3rd year, major (see above). Previous high school: "[HIGH SCHOOL NAME – to be filled]".
3. subjects: completed subjects grouped by year/semester, names only, NO grades, NO scores, NO letter marks. Show as collapsible groups or cards.
   Year 1, Autumn: English Upper-Intermediate (B2); Information and Communication Technologies; Calculus 1; Linear Algebra for Engineers; Module of Socio-Political Knowledge (political science, sociology, cultural studies, psychology); Principles of Programming I.
   Year 1, Spring: Discrete Structures; English Upper-Intermediate (B2); History of Kazakhstan; Calculus 2; Principles of Programming II.
   Year 2, Autumn: Algorithms and Data Structures; Databases; Russian Language; Statistics; Physics I; Physical Education.
   Year 2, Spring: IT Audit; Web Development; Object-Oriented Programming and Design; Operating Systems and Systems Programming; Professional Kazakh Language (C2); Physical Education.
   Add a short "Learning portfolio" paragraph: focus on backend development; enrolled in elective courses in Go (Golang) and Spring.
4. activities: Hobbies: watching and analysing film franchises; knitting. Extracurricular/achievements: completed the course "Introduction to 1C".
5. projects: 2 placeholder cards "[Project name – to be filled]" with short description and a link slot. Links must only be added if safe; leave them as plain text for now.
6. plans: future plans: deepen backend skills (Go, Spring), build real backend projects, aim for a backend developer career.
7. contact: contact via email "[EMAIL – to be filled]" as a mailto link plus optional GitHub/LinkedIn link placeholders. No phone number, no home address.
8. privacy: short statement: this site publishes only information the author chose to share; no tracking, no cookies except a language preference stored in the browser; no grades, phone, address or documents are published.

DESIGN
Original, calm, minimal, editorial feel: warm off-white background, deep burgundy accent (#7A1F3D), dark text, serif font for headings (Fraunces or Playfair Display via Google Fonts) and clean sans for body, with fallback fonts. Subtle fade-in / slide-up animation on sections (respect prefers-reduced-motion). Small hover effects on cards. Sticky header with anchor navigation. Add a subtle light/dark mode only if simple.

TECHNICAL / ACCESSIBILITY REQUIREMENTS
- index.html: <meta charset="utf-8">, viewport meta tag, meaningful <title>, meta description, lang attribute.
- Semantic HTML: header, nav, main, section, footer; one h1; proper heading order; visible focus styles; sufficient color contrast; skip-to-content link.
- Every <img> has meaningful alt text (translated per language).
- No horizontal scrolling at 375px width; fully responsive for mobile and desktop. Wide content must wrap.
- No broken links, no missing files, no console errors, no unused packages or placeholder lorem ipsum.
- Keep code simple and maintainable: separate components for Header, Section, SubjectGroup, and a content/translations file so content is separate from presentation.
- Do not invent facts about the person beyond what is written above.
```

## Что делать дальше
1. Отправь промпт и посмотри результат. Если что-то не так (например, не меняется язык), дорабатывай следующими сообщениями. Каждый такой диалог пригодится как AI-обмен: нужно 6 штук (планирование, реализация, тест, баг, рефакторинг, ревью).
2. Скопируй первый ответ Lovable в файл как «first usable output».
3. Замени заглушки: школа, e-mail, ссылки, фото, проекты.
4. Подключи GitHub в Lovable (кнопка GitHub вверху справа), чтобы код попал в репозиторий.
5. Скачай репозиторий, выполни `npm install` и `npm run build`. Содержимое папки `dist` загружай в `htdocs` на InfinityFree. В репозиторий для сдачи эту сборку положи в `src/`.

## Приватность
- Оценки на скриншотах я в промпт не включил, только названия предметов: в задании оценки публиковать нельзя.
- Возраст на сайт я тоже не ставил. Если хочешь, добавь сама.
- Скриншоты с оценками не клади в репозиторий.

Когда сайт сгенерируется и ты проверишь его на трёх языках, напиши. Тогда я соберу `submission.json`, README, AGENTS.md и остальные бумаги.

````

## Output used
- The full prompt for Lovable, sent unchanged on 2026-12-03 at 11:51 (local time).
- The section list matching the required website content (intro, education, subjects, activities, projects, plans, contact, privacy) and the test markers (data-testid, data-section).
- The rule to publish subject names only, without grades, age, phone or address.

## Problems found
- The prompt gave the major in English in two different forms ("Computer Systems and Software" and "Computer Engineering and Software"); the wording should be consistent.
- The visual style (beige and burgundy) was chosen by the assistant, not by the author; she did not like it, so it was redesigned later.
- The prompt left placeholders for school, email, projects and links, which had to be replaced with real content before launch.

## Changes made
- The prompt was sent to Lovable without changes.
- The style and placeholders were handled in later exchanges.

## Verification sources
- Required website content on slides 34 and 35 of the course slides (Lesson 14 TSIS #01).
- Website rules for automated checks in the TSIS #01 Submission Guide.
