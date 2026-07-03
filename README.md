# Elsevier (elsarticle) — Modular LaTeX Template

A clean, ready-to-use **Elsevier** paper template with a **modular file
structure**: every part of the paper (front matter, each section,
references) lives in its own file under `sections/`, so the main file stays
short and the paper is easy to navigate and version-control.

Both official Elsevier column layouts are provided as **separate,
self-contained folders** — pick whichever your target journal wants, or
whichever you find easier to read while writing:

| Folder | Layout | Use when… |
|---|---|---|
| [`single-column/`](single-column/) | 1 column | Drafting, review copies, or journals that request a single-column layout. |
| [`two-column/`](two-column/) | 2 columns | Journals that request a two-column camera-ready layout (the most common final Elsevier format). |

Each folder is a **complete, independent project** — it ships with its own
`elsarticle.cls`, bibliography styles, and `sections/`. You only ever need
one of the two folders; copy it out on its own if you like.

---

## Quick start

1. Open the [`single-column/`](single-column/) or [`two-column/`](two-column/)
   folder — see each folder's own README for details.
2. Edit the files under `sections/` and `references.bib`.
3. Compile `main.tex` (not the files inside `sections/`):
   ```bash
   latexmk -pdf main.tex
   ```
   or upload the folder to [Overleaf](https://www.overleaf.com) and set
   `main.tex` as the main document.

## Requirements

You only need a LaTeX distribution — nothing else to install.

- **Overleaf** — works immediately, nothing to set up.
- **TeX Live (full)** — works out of the box.
- **MiKTeX** — works too; let it auto-install any missing package on first
  compile.

`elsarticle.cls` and all three `.bst` bibliography styles are bundled in
both folders, so there's nothing extra to download from CTAN.

## Switching layout later

The two folders share the same `sections/*.tex` content structure, so if
you start in one and later need to switch, copy your edited `sections/`
files and `references.bib` into the other folder — only the
`\documentclass` line in `main.tex` differs between them.

## License

`elsarticle.cls` and the `.bst` files are Elsevier/STM Document Engineering
property, distributed under the LaTeX Project Public License (LPPL); they
are included in both folders for convenience. The skeleton/example content
in `sections/` and the READMEs are released under the [MIT License](LICENSE)
— use, modify, and redistribute freely.
