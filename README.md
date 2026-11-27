# LaTeX Templates

My personal collection of LaTeX templates.

## Templates

| Template | Folder | Original source | License |
|---|---|---|---|
| Essay – Thin Sectioned | [`Essay/ThinSectioned`](Essay/ThinSectioned) | [deedy/Latex-Templates – Essay](https://github.com/deedy/Latex-Templates/tree/master/Essay) | CC BY-NC-SA 3.0 (see file header) |

## Essay – Thin Sectioned

A clean single-column essay layout with a right-aligned title block, abstract,
keywords, unnumbered sections and a BibTeX bibliography (Palatino font).

Files:
- `essay_2.tex` – the template
- `sample.bib` – example bibliography
- `fish.png` – example inline image
- `essay_2.pdf` – compiled preview

Build:
```
pdflatex essay_2 && bibtex essay_2 && pdflatex essay_2 && pdflatex essay_2
```

## Attribution

The Essay template is copied unchanged from
[deedy/Latex-Templates](https://github.com/deedy/Latex-Templates/tree/master/Essay)
(commit `b616f5d`). It was originally published on
[LaTeXTemplates.com](http://www.LaTeXTemplates.com), written by Nicolas Diaz with
modifications by Vel, and is licensed under
[CC BY-NC-SA 3.0](http://creativecommons.org/licenses/by-nc-sa/3.0/).
The license notice is kept in the header of the `.tex` file.
