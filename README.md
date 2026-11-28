# IMV prototype

A clickable prototype of how the Ingreso Mínimo Vital (IMV) could work, in two halves that share the same demo people:

- `citizen/`: the phone screens a citizen uses (eligibility check, consent, application, status, decision, appeal).
- `caseworker/`: the desktop screens an INSS caseworker uses (case queue, case review with data checks and AI suggestions, decision with a plain-language letter, audit log). A person decides every case; the AI only suggests.

`index.html` is a small start page that links to both.

> **Student concept for a university project.** All people, numbers and records are invented demo data. This is not an official service and is not affiliated with INSS or the Seguridad Social.

## View it

Turn on GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / (root)**. The site is then at `https://<your-user>.github.io/<repo-name>/`.

Each page is a single self-contained HTML file, so you can also download the folder and open `index.html` in a browser. No install, no server, and nothing is sent anywhere.

## Caseworker desk: what to click

Use the case switcher at the top of the page.

| Case | What it shows |
| --- | --- |
| Lucía · fast track | All 8 checks pass against official data. The caseworker confirms and approves in minutes. |
| Dani & Marta · AI flag | The AI flags the household. The caseworker overrides it with a reason and the rule. |
| Rosa · in person | One check needs a document, so the caseworker asks the citizen, with a deadline, and then decides. |
| Javier · appeal | An appeal handled by a different caseworker, with the data checks re-run. |

- The **AI assist** switch in the header turns the suggestions off. The checks and the audit log still work.
- **Research & notes** holds the research behind the screens (EU AI Act, which data INSS can check, GDPR basics), the shared case sheet, a recording script and the sources.
- **Recording view** hides everything except the desktop window, for screen recording. Press Esc to leave it.
- The cast names can be changed in **Research & notes**, section 6.
