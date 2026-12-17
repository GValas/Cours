# Cours

Bibliothèque de cours pour la préparation de l'agrégation externe de mathématiques
(et, à venir, bibliothèque de physique L1–M1). Chaque document est fourni en source
LaTeX (`.tex`) et en PDF compilé.

## Mathématiques

- `maths/edition-reliee/` : l'édition reliée complète « Bibliothèque de cours »
  (carte des dépendances, leçons L01–L35, annexes A01–A15, manuel de synthèse M99),
  version du 17 décembre 2026, 2 777 pages.
- `maths/manuel-synthese/` : le manuel de synthèse seul (13 chapitres, 162 pages),
  enrichi le 17 décembre 2026 (intuitions, exemples, figures), et la note de revue
  qui décrit ces ajouts.

## Compilation

`pdflatex`, trois passes (pour les renvois). Paquets TeX Live nécessaires :
`texlive-latex-extra`, `texlive-lang-french`, `texlive-science`,
`texlive-pictures`, `cm-super`.
