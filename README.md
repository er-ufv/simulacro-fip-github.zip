# Mock Exam Booklet · Research Methods in Psychology (UFV)

Interactive, e-book–style mock final exam for the first-year course **Fundamentos de Investigación en Psicología** (Universidad Francisco de Vitoria). Students answer 46 multiple-choice items based on a simulated research case and get an instant formative report. Responses are stored in Google Sheets, and an item-analysis dashboard shows difficulty, discrimination and reliability.

> All case data are **simulated** for teaching purposes. The interface and items are in Spanish.

## What's inside

| Path | Purpose |
|---|---|
| `index.html` | The exam booklet (two-page, side-paginated layout). Timer, chance-correction scoring (A − E/2), tab-leave log and a detailed formative report: score, competency profile, missed items with explanations, and pointers to slides and to *Faro estadístico*. |
| `panel/index.html` | Teacher dashboard: item difficulty (p), item–rest discrimination, D index, distractor analysis by upper/lower 27 %, KR-20 reliability, standard error of measurement, group comparison and skill profile. Loads data from the Apps Script web app or a CSV export. Includes a simulated demo. |
| `apps-script/Code.gs` | Google Apps Script: receives submissions (`doPost`), serves anonymised responses to the dashboard (`doGet`, key-protected) and writes the item analysis to the sheet. |
| `sheet-template/` | Spreadsheet template (import into Google Sheets) with setup instructions. |

## Setup (≈10 min)

1. Upload `sheet-template/Simulacro_FIP_respuestas.xlsx` to Google Drive and save it as a Google Sheet.
2. *Extensions → Apps Script*: paste `apps-script/Code.gs`, set `CLAVE` to a secret word, run `prepararHoja` once.
3. *Deploy → New deployment → Web app* (execute as **me**, access **anyone**). Copy the `/exec` URL.
4. In `index.html`, set `CONFIG.ENDPOINT` to that URL and `CONFIG.TOKEN` to your secret word.
5. Publish with GitHub Pages: students open `https://<user>.github.io/<repo>/`; the dashboard is at `/panel/`.

## Methodological notes

Item indices are computed with classical test theory and are **indicative**: with class-sized groups they are unstable, so they should guide item review, not automatic removal. The formative report is not an official grade.

## Licence

Code: MIT. Teaching content: CC BY-SA 4.0. © Eduar Ramírez Riveros, Universidad Francisco de Vitoria.
