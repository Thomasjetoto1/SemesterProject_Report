# Detecting Exploitation of Embedded Devices Using ML-Based Anomaly Detection

Semester Project at FIT, Brno University of Technology (2026/27).
Author: Thomas Jacobs · Supervisor: Ing. Josef Strnadel, Ph.D.

This repository follows my semester project.

## What's in here

| File / folder | What it is |
| --- | --- |
| `projekt.tex` | Main LaTeX file of the report (title page, abstract, settings). |
| `projekt-01-kapitoly-chapters-en.tex` | The actual chapters of the report. |
| `projekt-30-prilohy-appendices-en.tex` | Appendices. |
| `projekt-20-literatura-bibliography.bib` | Bibliography, exported from Zotero. |
| `projekt.pdf` | Latest compiled version of the report. No compilation needed. |
| `fitthesis.cls`, `bib-styles/`, `template-fig/` | Template files. |
| `obrazky-figures/` | Figures used in the report. |

## Building the report

Using TeX Live (or MiKTeX):

```
latexmk -pdf projekt.tex
```

or open the folder in VS Code with the LaTeX Workshop extension and press Ctrl+Alt+B (or ctrl+s also recompiles).
