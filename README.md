# Integrating Instructional Design and Remote Experimentation in Modern Physics Education
## A PRISMA-ScR Scoping Review on ADDIE, Ultra-Concurrent Laboratories, and Conceptual Difficulties

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25546663.svg)](https://doi.org/10.5281/zenodo.25546663)
[![PRISMA-ScR](https://img.shields.io/badge/Methodology-PRISMA--ScR-blue.svg)](http://www.prisma-statement.org/Extensions/ScopingReviews)
[![Target Journal](https://img.shields.io/badge/Target%20Journal-Frontiers%20in%20Education-005a9c.svg)](https://www.frontiersin.org/journals/education)
[![ADDIE Model](https://img.shields.io/badge/Instructional%20Design-ADDIE%20Framework-orange.svg)](https://link.springer.com/book/10.1007/978-0-387-09506-6)
[![License: CC BY 4.0](https://img.shields.io/badge/Data%20%26%20Text-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![License: MIT](https://img.shields.io/badge/Code-MIT-brightgreen.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-brightgreen.svg)](https://www.python.org/)

---

## Authors

* **Eduardo Arias-Navarro** $^{1,*}$ (`earias@uned.ac.cr`) *(Corresponding Author)*
* **Tomás Rojas-Solórzano** $^{2}$
* **Carlos Arguedas-Matarrita** $^{1}$
* **Cesar Mora-Ley** $^{3}$

**Affiliations:**  
$^{1}$ Remote Experimentation Laboratory (LER), Universidad Estatal a Distancia (UNED), San José, Costa Rica.  
$^{2}$ Universidad de Costa Rica (UCR), San José, Costa Rica.  
$^{3}$ Center for Research in Applied Science and Advanced Technology (CICATA), Legaria Unit, Instituto Politécnico Nacional (IPN), Mexico City, Mexico.

---

## Repository Overview

This repository hosts the open replication datasets, reproducible Python bibliometric notebook, 22-item PRISMA-ScR audit checklist, high-resolution 300 DPI figures, and official **Frontiers in Education** LaTeX manuscript (`FrontiersinHarvard` v3.4) supporting our scoping review conducted under **PRISMA-ScR** (Tricco et al., 2018; Peters et al., 2020).

The study establishes an empirical baseline for the **Analysis phase of the ADDIE instructional design framework** in distance higher education by mapping the intersection of three distinct domains:

1. **Systematic Instructional Design:** Application of the iterative **ADDIE** framework (*Analysis, Design, Development, Implementation, Evaluation*), guided inquiry, and constructive alignment in distance STEM laboratories.
2. **Remote and Ultra-Concurrent Experimentation:** Architectural evolution from sequential real-time remote laboratories (RL) to **Ultra-Concurrent Laboratories (UCL)** offering simultaneous, timer-free access while preserving authentic metrological noise.
3. **Conceptual Difficulties in Modern Physics:** Persistent alternative conceptions in **atomic emission/absorption spectra** (deterministic Bohr orbits, one-line-to-one-level misconception) and **blackbody thermal radiation** (Planck's law, Wien's displacement law, and continuous vs. discrete spectra).

---

## Verified PRISMA-ScR Metrics

* **Primary Electronic Databases (last searched January 15, 2026):** Scopus ($n = 641$), ERIC ($n = 586$), Web of Science Core Collection ($n = 530$), and Springer Nature Link ($n = 192$).
* **Raw Records Identified:** $N = 1,949$.
* **Duplicates Removed:** $n = 329$ (inter-database redundancy rate: $16.88\%$).
* **Unique Records Screened:** $N = 1,620$ ($n = 1,500$ within the 2005–2026 window).
* **Full-Text Reports Assessed:** $n = 115$ ($n = 90$ excluded with documented reasons).
* **Final Synthesized Corpus:** **$N = 25$ included studies** (three-way intersection *UCL × Formal ADDIE in Modern Physics*: **$0/25$**).

---

## Folder Structure

```text
scoping-review-physics-addie/
│
├── bibliometric_analysis_prisma.ipynb           # Reproducible Jupyter Notebook (metrics & 300 DPI English figures)
├── README.md                                    # Project documentation and replication guide
├── LICENSE                                      # Dual license (CC BY 4.0 for data/manuscript; MIT for code)
├── .gitignore                                   # Exclusion rules for build and cache artifacts
│
├── data/                                        # Audited datasets, traceability matrices, and raw exports
│   ├── deduplicated_corpus_prisma.csv           # Deduplicated unique corpus metadata (N = 1,620)
│   ├── included_25_studies_verified.csv         # Audited matrix of the 25 included studies with verified DOIs
│   ├── included_25_studies_traceability.csv     # Record-level source export traceability matrix
│   ├── database_extraction_summary.csv          # Summary of raw counts by database (N = 1,949)
│   └── raw_exports/                             # Primary database exports used for PRISMA-ScR (N = 1,949)
│       ├── export_9f18aa7a...csv                # Scopus (n = 641)
│       ├── savedrecs.xls                        # Web of Science Core Collection (n = 530)
│       ├── ERIC2026-10-30_*.nbib (3 files)      # ERIC (n = 586)
│       └── SearchResults(1).csv                 # Springer Nature Link (n = 192)
│
├── figures/                                     # High-resolution publication figures (300 DPI, PNG)
│   ├── fig_prisma_flow_diagram.png              # Figure 1: PRISMA-ScR flow diagram
│   ├── fig_temporal_and_sources.png             # Figure 2: (A) Temporal evolution & (B) Top 12 venues
│   ├── fig_geographical_world_map.png           # Figure 3: Global choropleth map of scientific output
│   ├── fig_geographical_ranking.png             # Figure 4: Top 15 most productive countries
│   ├── fig_heatmap_facets_countries.png         # Figure 5: Multidimensional facets × countries heatmap
│   └── fig_technopedagogical_maturity_25.png    # Figure 6: Techno-pedagogical maturity matrix (N = 25)
│
├── manuscript/                                  # Frontiers in Education LaTeX sources & compiled PDF
│   ├── main.tex                                 # English manuscript (FrontiersinHarvard v3.4)
│   ├── main.pdf                                 # Compiled English manuscript (24 pages)
│   ├── references.bib                           # Curated BibTeX database (46 Crossref-verified references)
│   ├── FrontiersinHarvard.cls                   # Official Frontiers Harvard class file
│   ├── Frontiers-Harvard.bst                    # Official Frontiers Harvard bibliography style
│   └── logo1.eps / logo1.pdf                    # Official Frontiers header logo
│
├── prisma_protocol/                             # PRISMA-ScR reporting compliance documentation
│   └── PRISMA_ScR_Checklist_22_items.md         # Complete 22-item PRISMA-ScR audit checklist
│
└── guidelines/                                  # Methodological and editorial standards
    ├── prisma_scr_methodology.md                # PRISMA-ScR and PCC protocol guidelines
    ├── academic_writing_standards.md            # Scientific terminology and style conventions
    └── latex_bibtex_formatting.md               # LaTeX and BibTeX consistency rules
```

> **PRISMA-ScR Provenance Note:** The `data/raw_exports/` folder includes the six primary export files from *Scopus* (`n = 641`), *Web of Science Core Collection* (`n = 530`), *ERIC* (`n = 586`, 3 `.nbib` files), and *Springer Nature Link* (`n = 192`) that underpin the `N = 1,949` raw records, automated deduplication, and `N = 25` study traceability matrix.

---

## Computational Replication

### Prerequisites
* Python 3.10 or higher
* Required packages:
```bash
pip install pandas numpy matplotlib seaborn plotly kaleido pillow openpyxl xlrd jupyter
```

### Running the Notebook
```bash
jupyter notebook bibliometric_analysis_prisma.ipynb
```

---

## Synthesized Included Studies ($N = 25$)

All 25 included studies were verified against Crossref DOIs and mapped across three thematic axes (Table 3 of the manuscript):

* **Axis 1 — Systematic Instructional Design (IDs 01–08):** Fatmaryanti et al. (2024), Lee & Hong (2024), Branch (2009), Spatioti et al. (2023), Husnaini & Chen (2019), Ishafit et al. (2020), Tho & Yeung (2018), Lockett et al. (2026).
* **Axis 2 — Remote and Ultra-Concurrent Laboratory Paradigms (IDs 09–18):** Arguedas-Matarrita et al. (2021b), Arias-Navarro et al. (2024), Arguedas-Matarrita et al. (2022), Orduña et al. (2018), Arguedas-Matarrita et al. (2021a), Esquembre (2015), Caetano (2021), Caetano et al. (2022), Rosen & Kelly (2023), Arguedas-Matarrita & Concari (2016).
* **Axis 3 — Conceptual Difficulties in Atomic Spectra and Blackbody Radiation (IDs 19–25):** Meintzer et al. (2017), Savall-Alemany et al. (2016), Savall-Alemany et al. (2019), Ivanjek et al. (2020), Kreiter & Zutin (2016), Kardaras & Kallery (2020), Bezen et al. (2021).

---

## Citation

If you use these datasets, visualizations, or replication scripts, please cite the Zenodo archive and manuscript:

> enavaucr. (2026). *enavaucr/scoping-review-physics-addie: v1.0.1 - PRISMA-ScR Scoping Review (ADDIE & Ultra-Concurrent Labs)* (Version v1.0.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25546663

```bibtex
@software{enavaucr_2026_25546663,
  author       = {enavaucr and Arias-Navarro, Eduardo and Rojas-Sol{'o}rzano, Tom{'a}s and Arguedas-Matarrita, Carlos and Mora-Ley, Cesar},
  title        = {enavaucr/scoping-review-physics-addie: v1.0.1 - PRISMA-ScR Scoping Review (ADDIE \& Ultra-Concurrent Labs)},
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {v1.0.1},
  doi          = {10.5281/zenodo.25546663},
  url          = {https://doi.org/10.5281/zenodo.25546663}
}
```

---

## License

* **Datasets, Manuscript, Checklist, and Figures:** Distributed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
* **Source Code (Python / Jupyter Notebook):** Distributed under the [MIT License](https://opensource.org/licenses/MIT).
