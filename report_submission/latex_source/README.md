# From Open Labs to Closed Empires?

The project contains two English reports. Both use pdfLaTeX and the shared style in `reportstyle.sty`. All figures are included.

| Document | Main file |
| --- | --- |
| Final report, including individual contributions | `final_report.tex` |
| AI usage report | `ai_usage_report.tex` |

In Overleaf, upload this ZIP as a new project and select the main file for the report you want to compile. For local builds with TeX Live, run the following commands in this directory.

```sh
latexmk -pdf final_report.tex
latexmk -pdf ai_usage_report.tex
```

Edit the five analytical chapters and the individual accounts in `sections/`. Bibliographic entries are in `references.tex`.
