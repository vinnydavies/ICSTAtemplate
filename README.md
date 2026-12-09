# ICSTAtemplate

Unofficial LaTeX template for papers submitted to the International Conference on Statistics: Theory and Applications (ICSTA).

This template is not affiliated with or endorsed by the conference organisers. Always check the current author guidelines for the conference before submitting.

## Files

| File | Description |
| --- | --- |
| `icsta_template.tex` | The paper template: title, authors, abstract, example sections, figures, a table and references |
| `icsta.sty` | Style file setting the page layout, fonts, headings and conference header (no need to edit) |
| `references.bib` | Example BibTeX references (all fictitious; replace them with your own) |

## Usage

1. Open `icsta_template.tex` and update the **CONFERENCE DETAILS** block near the top: the conference name/year, location, dates, paper number and DOI.
2. Replace the title, authors, affiliations, abstract and keywords.
3. Write your paper, replacing the example sections.
4. For each figure, comment out the placeholder `\fbox{...}` box and uncomment the `\includegraphics` line, pointing it at your own image.
5. Add your references to `references.bib`.

Compile with pdfLaTeX (or XeLaTeX) and BibTeX:

```sh
latexmk -pdf icsta_template.tex
```

or manually:

```sh
pdflatex icsta_template
bibtex   icsta_template
pdflatex icsta_template
pdflatex icsta_template
```

The template also works on Overleaf: upload the three files and set the compiler to pdfLaTeX or XeLaTeX.

## Credits

Originally created by Agnieszka Borowska, further developed by Vinny Davies with the help of Generative AI.

## Issues

If you find a problem with the template, or the formatting no longer matches the current ICSTA guidelines, please [raise an issue](https://github.com/vinnydavies/ICSTAtemplate/issues) on GitHub. Pull requests with fixes are also welcome.
