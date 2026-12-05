# Requirements baseline

Working source for IDs and traceability: `requirements.csv` (FR-xx, NFR-xx, US-xx, AC-xx) and `tests.csv`.

## Target audience
- Recruiters and internship/HR contacts looking at a junior backend candidate.
- KBTU teachers and fellow students.
- Friends and family who read Russian, Kazakh or English, on phones as well as laptops.

## User goals
- Understand in under a minute who the owner is, what she studies and what she wants to do.
- Read everything in Kazakh, Russian or English and switch at any moment.
- Find education, completed subjects, interests, plans and a safe way to make contact.

## Scope
One-page personal website with sections: intro, education, subjects, activities, projects, plans, contact, privacy. Three languages (kk, ru, en), responsive layout, hosted on InfinityFree under a free `freedev.app` subdomain over HTTPS. The first version is generated with Lovable and then reviewed, cleaned and tested by the author.

## Constraints
- Individual work; deadline Sunday 6 December 2026, 23:59 (UTC+5).
- Free tools only: free InfinityFree hosting and subdomain, free Lovable credits, no purchased domain or subscription.
- Static hosting; no backend is needed.
- Must publish only truthful information the author is comfortable sharing.
- Required test markers (`data-testid`, `data-section`) and HTTPS everywhere.

## Risks
| ID | Risk | Mitigation |
| --- | --- | --- |
| RK-01 | Generated text states something untrue (for example overstates a course) | Review every sentence against facts in all three languages |
| RK-02 | Machine-assisted Kazakh translation is wrong or unnatural | Author reads the Kazakh text and fixes it; review of the translations file |
| RK-03 | Private data is published (grades, phone, address, student ID) | Content classification in `02_content_privacy.md`; check before every upload |
| RK-04 | Shared hosting limitations or downtime, slow DNS activation | Test the deployed URL; keep a backup of source and build files |
| RK-05 | Short time before the deadline and limited Lovable credits | Small backlog, two iterations, deploy early, fix small defects directly in the code |
| RK-06 | Build output uses absolute paths and breaks on the host | Vite `base: './'`, test on the deployed site |

## Exclusions
Login or any authentication, contact form, blog, CMS, analytics or cookies, uploading private photos or documents, paid hosting or custom domain.

## Backlog and iterations
Priority: high / medium. Full text of each item is in `requirements.csv`.

| Iteration | Planned items |
| --- | --- |
| 1: core site | FR-01 to FR-06, FR-11, NFR-01, NFR-02, NFR-04; US-01 to US-06 with AC-01 to AC-08 |
| 2: content, quality, launch | FR-07 to FR-10, NFR-03, NFR-05, NFR-06, NFR-07; US-07 to US-09 with AC-09 to AC-12 |

The iteration split is the plan. What actually changed after each supervision checkpoint is recorded in `08_checkpoints.md`.
