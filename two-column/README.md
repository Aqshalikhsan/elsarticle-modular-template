# elsarticle — Two-column variant

Self-contained Elsevier `elsarticle` project, preconfigured for a
**2-column** layout (`\documentclass[final,3p,times,twocolumn]{elsarticle}`
in `main.tex`). Need 1 column instead? Use the sibling
[`../single-column/`](../single-column/) folder.

## Folder structure

```
two-column/
├── main.tex                    # MAIN file — wires everything together (compile this)
├── sections/
│   ├── 00_frontmatter.tex      # title, authors, affiliations, abstract, keywords
│   ├── 01_introduction.tex
│   ├── 02_methods.tex          # equation / figure / table examples
│   ├── 03_results.tex
│   ├── 04_discussion.tex
│   ├── 05_conclusion.tex
│   ├── 06_acknowledgment.tex
│   └── 07_appendix.tex
├── figures/                    # put all figures/images here
├── references.bib              # BibTeX database
├── elsarticle.cls              # Elsevier document class
├── elsarticle-num.bst          # numbered citation style [1]      (default)
├── elsarticle-num-names.bst    # numbered + author name, e.g. Jones et al. [1]
├── elsarticle-harv.bst         # author-year (Harvard) style
└── latexmkrc                   # lets `latexmk` build with one command
```

## How to build

Compile **`main.tex`** (not the files in `sections/` — those have no
preamble of their own).

```bash
latexmk -pdf main.tex
```

or by hand:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

In an editor (VS Code + LaTeX Workshop, TeXstudio, Overleaf, …) set
**`main.tex`** as the root/main document. Each section file already carries
a `% !TEX root = ../main.tex` magic comment so "compile from any file"
works too.

> **Overleaf:** upload this `two-column/` folder (not the whole repo) and
> set `main.tex` as the main file.

## How to edit

- **Add a section** — create `sections/08_foo.tex`, then add
  `\input{sections/08_foo}` to `main.tex` at the right spot.
- **Figures** — put the image in `figures/` and use
  `\includegraphics[width=0.8\linewidth]{name}` (no extension needed).
  In a 2-column layout, use the `figure*`/`table*` environments for
  figures/tables that should span both columns.
  `\graphicspath{{figures/}}` is already set in `main.tex`.
- **Tables** — see `sections/02_methods.tex` for a `booktabs`-style example.
- **References** — add entries to `references.bib` and cite them with
  `\cite{key}` (or `\citep{key}` / `\citet{key}` if you switch to the
  `authoryear` class option). BibTeX generates the bibliography
  automatically from `\bibliography{references}` at the end of `main.tex`.
- **Journal layout / citation style** — `main.tex` has commented
  `\documentclass[...]{elsarticle}` alternatives (`1p`, `3p`, `5p`, all
  two-column) near the top. Uncomment the one your target journal's
  "Guide for Authors" asks for, and match `\bibliographystyle{...}` to it
  (`elsarticle-num` by default; `elsarticle-harv` if you use `authoryear`).

## License

`elsarticle.cls` and the `.bst` files are Elsevier/STM Document Engineering
property, distributed under the LaTeX Project Public License (LPPL). The
skeleton/example content in `sections/` is released under the repository's
[MIT License](../LICENSE).
