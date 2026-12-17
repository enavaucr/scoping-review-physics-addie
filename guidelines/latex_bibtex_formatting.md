# LaTeX and BibTeX Formatting Guidelines

## Purpose
Preserve syntactic integrity, Frontiers template compliance (`FrontiersinHarvard` v3.4), and Crossref-verified bibliographic accuracy in `manuscript/main.tex` and `manuscript/references.bib`.

## LaTeX Standards (`manuscript/main.tex`)
1. **Encoding:** UTF-8 throughout.
2. **Template:** Official `FrontiersinHarvard.cls` (v3.4) in `\onecolumn` submission mode with `\linenumbers` and `onehalfspacing`.
3. **Citations (`natbib` / `Frontiers-Harvard`):**
   - Parenthetical citation: `\citep{key}` -> (Author, year).
   - Narrative citation: `\citet{key}` -> Author (year).
   - Citation inside existing parentheses: `\citealt{key}`.
   - Every citation key must exist in `references.bib`, and `references.bib` must contain zero uncited orphan entries.
4. **Figures and Tables:**
   - Use `booktabs` (`\toprule`, `\midrule`, `\bottomrule`) and `xltabular` for multi-page tables.
   - Multi-panel figures use bold uppercase panel markers `\textbf{(A)}`, `\textbf{(B)}` in captions.

## BibTeX Standards (`manuscript/references.bib`)
1. **Verified DOIs:** Every entry (except open-access books lacking DOIs) must carry a Crossref-verified DOI.
2. **Acronym Protection:** Enclose acronyms and proper nouns in braces within titles: `{PRISMA}`, `{ADDIE}`, `{STEM}`, `{LabsLand}`, `{VISIR}`, `{HIVE}`, `{Planck}`, `{Wien}`, `{LabVIEW}`, `{UNED}`.
3. **Conference Series Journals:** *Journal of Physics: Conference Series* articles use `@article` (matching Crossref `journal-article` type).
