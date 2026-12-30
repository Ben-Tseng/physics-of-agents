# Overleaf package

This self-contained package mirrors the canonical manuscript for Overleaf.

- Main document: `main.tex`
- Compiler: XeLaTeX (`latexmkrc` sets PDF mode 5)
- Font: XeLaTeX default Latin Modern, avoiding machine-specific font paths
- Bibliography: BibTeX with `IEEEtran`
- Figures: local files under `figures/`

The canonical editable source remains `paper/MANUSCRIPT.md`. Regenerate this
package after future manuscript changes so the local and Overleaf versions do
not drift.
