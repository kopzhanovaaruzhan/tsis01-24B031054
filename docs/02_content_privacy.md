# Content, privacy and ethics

## Content inventory (kk, ru, en)
Every item below exists in all three languages unless noted.

| Item | Languages | Source | Owner |
| --- | --- | --- | --- |
| Name and tagline | kk, ru, en | Written by the author, drafted with AI | Aruzhan Kopzhanova |
| Introduction paragraph | kk, ru, en | AI-drafted from facts supplied by the author, reviewed | Aruzhan Kopzhanova |
| Education: KBTU, 3rd year, major | kk, ru, en | Author | Aruzhan Kopzhanova |
| Previous high school: Specialized Lyceum No. 178, Almaty | kk, ru, en | Author | Aruzhan Kopzhanova |
| Completed subjects (names only, by semester) | kk, ru, en | Author's own study record (names only, no grades) | Aruzhan Kopzhanova |
| Learning focus: backend, enrolled in Go and Spring electives | kk, ru, en | Author | Aruzhan Kopzhanova |
| Hobbies: film franchises, knitting | kk, ru, en | Author | Aruzhan Kopzhanova |
| Achievement: course "Introduction to 1C" | kk, ru, en | Author | Aruzhan Kopzhanova |
| Project UniHub (course project, link to the public site https://unihub-almaty.lovable.app/) | kk, ru, en | Author's own project | Aruzhan Kopzhanova |
| Project UniversitySystem (Java, OOP course, no link) | kk, ru, en | Author's own project | Aruzhan Kopzhanova |
| Future plans | kk, ru, en | Author | Aruzhan Kopzhanova |
| Contact email a_kopzhanova@kbtu.kz | n/a | Author's university address | Aruzhan Kopzhanova |
| GitHub profile link https://github.com/kopzhanovaaruzhan | n/a | Author | Aruzhan Kopzhanova |
| Privacy statement | kk, ru, en | AI-drafted, reviewed | Aruzhan Kopzhanova |
| Avatar "AK" | n/a | Text/CSS element, no photograph | Aruzhan Kopzhanova |
| Fonts (Montserrat, Inter) | n/a | Google Fonts, loaded over HTTPS; see `../LICENSES.md` | Their designers, SIL OFL |
| Icons and libraries | n/a | See `../LICENSES.md` | See `../LICENSES.md` |

## Public / private / omitted
| Class | Details |
| --- | --- |
| Public (on the website) | Name, university, year, major, subject names, electives, interests, 1C course, project descriptions, plans, university email, GitHub profile, name of the previous high school |
| Private (never published, never in the repository) | Grades and letter marks (the study-record screenshots used as a source are not stored in the repository), phone number, home address, documents, passwords, hosting and account credentials |
| Omitted (not needed) | Age and date of birth, class schedule, private photos, names of friends or family |
| Public only in the repository, as the course requires | Student ID (repository name `tsis01-24B031054` and `submission.json`); it is not shown on the website |

## Permissions
The site does not mention or show any other person, so no permission is needed. If a project was group work, the names of teammates are not published. If a photo or the name of another person is added later, written permission is obtained first. The tester of the manual tests is not named in the repository.

## Risk assessment: oversharing, copyright, false claims, bias, account security
| Area | Risk | Control |
| --- | --- | --- |
| Oversharing | Publishing grades, contacts or identifiers | Classification table above; subjects listed by name only; check content before every upload |
| Copyright | Reused photos, icons, fonts, generated code | Only own text, open-source libraries and Google Fonts; all items listed with license in `LICENSES.md`; no copied portfolio designs; no photographs |
| False claims | AI wording that overstates facts (for example "studying" an elective the author has only enrolled in); privacy statement saying "no tracking" while fonts are loaded from Google | The wording about electives was corrected in the redesign prompt and is checked by an automated test; the privacy statement now says that fonts are loaded from Google Fonts; corrections are logged in `05_ai_review.md` |
| Bias in generated text | Stereotyped or gendered wording, awkward translations | The author read all three versions; the Kazakh text was reviewed with an AI assistant and five wording problems were corrected (for example Spring is a framework, not a language) |
| Account security | Leaked Lovable, GitHub or InfinityFree credentials, tokens in commits | No credentials in the repository or commit history; unique passwords and two-factor authentication where available; the Lovable project link is not shared because it gives access to the whole account |

## Contact method
The university email address `a_kopzhanova@kbtu.kz` as a `mailto:` link in the Contact section, plus a link to the public GitHub profile. No phone number, no home address, no contact form (a form would need a backend and input validation that the project does not need).
