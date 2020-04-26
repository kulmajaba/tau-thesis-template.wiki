This template uses Biblatex to handle reference formatting. You'll find examples on how to create references in `references.bib` and examples of citing the references throughout the document.

Supported styles are numerical and author-year (defined in `main.tex` in the `\documentclass` command)

- Particles in author names: https://academia.stackexchange.com/questions/15326/how-to-deal-with-particles-in-a-last-name-in-a-reference-list
  - In references.bib: `author = {Abby Muricho Onencan and Bartel {Van de Walle}}`
- Page numbers: In Finnish the abbreviation is "s." and in English, the abbreviation is either "p." (number of pages) or "pp." (range of pages).
  - In references.bib: `language = {english}`
- Pagetotal
  - In references.bib: `pagetotal = {300}`
- To print all references, regardless of usage: `\nocite{*}` before `\printbibliography`

## Biblatex specifics

- adddot: after a shortened word, otherwise addperiod