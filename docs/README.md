# EBV–MS systems bioinformatics: network analysis workflow

Analyses, figures and tables for the article **"Systems Bioinformatics Investigation of
the EBV–MS Axis: Integrative Network Analysis of Epstein–Barr Virus and Multiple
Sclerosis Subtypes"**.

Multiple sclerosis (MS) is a complex neuroinflammatory disease with both autoimmune and
neurodegenerative components, for which viral exposures — particularly Epstein–Barr virus
(EBV) — have been strongly implicated. In this study, we applied an integrative
network-based approach to investigate the molecular relationships between EBV and MS
subtypes (relapsing–remitting [RRMS], secondary progressive [SPMS] and primary
progressive [PPMS] MS). Using gene–disease associations (DISEASES confidence score ≥ 2.5)
and virus–host protein–protein interaction datasets, we constructed disease–disease,
virus–virus and integrated virus–disease networks.

![Workflow](docs/figure1_workflow.png)

## Contents

- [What this repository contains](#what-this-repository-contains)
- [Repository structure](#repository-structure)
- [Input data](#input-data)
- [Requirements](#requirements)
- [Reproducing the analysis](#reproducing-the-analysis)
- [Parameters](#parameters)
- [Outputs](#outputs)
- [Reproducibility notes](#reproducibility-notes)
- [Citation](#citation)
- [Licence](#licence)
- [Contact](#contact)

## What this repository contains

A single R Markdown notebook, `EBV_MS_network_analysis.Rmd`, that runs the whole analysis
end to end — from the raw gene–disease and virus–host interaction files to every figure
and table in the paper — together with the outputs of the reported run.

The harmonized dataset behind the paper comprises **338 diseases**, **50 viral entities**
and **4,248 unique human genes**. The disease–disease network has 338 nodes and 791 edges
(227 nodes in 133 connected components); the virus–virus network has 50 nodes and 244
edges (49 connected, 1 isolated).

## Repository structure

```
.
├── EBV_MS_network_analysis.Rmd   analysis notebook (the whole workflow)
├── README.md
├── CITATION.cff                  how to cite this repository
├── LICENSE                       licence for the code
├── THIRD_PARTY_DATA.md           sources and licences of the input data
├── renv.lock                     exact package versions (optional but recommended)
├── data/                         input files — see data/README.md (not redistributed)
├── reference/                    archived annotation that pins the run
│   ├── uniprot_to_hgnc_biomart.csv
│   └── hgnc_complete_set.tsv.gz
├── results/                      outputs of the reported run
│   ├── tables/                   Tables 1–5 and supplementary tables (CSV)
│   ├── figures/                  Figures 2–9 and S1–S3 (PNG 300 dpi + PDF)
│   ├── cytoscape/                node and edge tables for every network figure
│   ├── enrichment/               enrichment results, inputs and annotation metadata
│   ├── symbol_audit/             gene-symbol audit and sensitivity checks
│   └── archive/                  input manifest (MD5), session info, package versions
└── docs/                         knitted notebook and the workflow figure
```

## Input data

Four files are needed. They are **not redistributed here** where the source licence does
not allow it; `data/README.md` gives the download location, version and access date for
each, and `results/archive/` holds their MD5 checksums so you can confirm you have the
same files.

| File | Source |
|---|---|
| `human_disease_stacked11082025.tsv` | DISEASES (JensenLab) gene–disease associations |
| `mondo_filtered_diseases_bottom_level.csv` | Bottom-level autoimmune and neurodegenerative diseases from MONDO, with DOIDs |
| `df_DO_not_MONDO.csv` | Additional Disease Ontology diseases not in MONDO |
| `matched_with_all_phi14082025_1.tsv` | Merged PHISTO + VirHostNet herpesvirus–human protein–protein interactions |

## Requirements

R ≥ 4.3 (the reported run used R 4.5.0) and:

- **Core:** readr, dplyr, tibble, stringr, Matrix, igraph, tidygraph, ggraph, ggplot2,
  scales, UpSetR, HGNChelper
- **Annotation:** biomaRt (skipped when `annotation_cache` is set)
- **Enrichment:** clusterProfiler, ReactomePA, org.Hs.eg.db, patchwork
  (skipped when `run_enrichment = FALSE`)

```r
install.packages(c("rmarkdown", "readr", "dplyr", "tibble", "stringr", "Matrix",
                   "igraph", "tidygraph", "ggraph", "ggplot2", "scales", "UpSetR",
                   "HGNChelper", "patchwork"))
BiocManager::install(c("biomaRt", "clusterProfiler", "ReactomePA", "org.Hs.eg.db"))
```

## Reproducing the analysis

Put the four input files in `data/` and knit:

```r
rmarkdown::render(
  "EBV_MS_network_analysis.Rmd",
  params = list(
    data_dir         = "data",
    results_dir      = "results",
    annotation_cache = "reference/uniprot_to_hgnc_biomart.csv",
    hgnc_reference   = "reference/hgnc_complete_set.tsv.gz"
  )
)
```

Setting `annotation_cache` and `hgnc_reference` to the files in `reference/` reproduces
the reported run exactly and needs no network access except for KEGG. Leaving them empty
queries Ensembl BioMart and HGNC for current annotation, which will drift over time.

## Parameters

| Parameter | Default | Purpose |
|---|---|---|
| `data_dir` | `"."` | Folder holding the four input files |
| `results_dir` | `""` | Output folder; defaults to `<data_dir>/results` |
| `annotation_cache` | `""` | Archived UniProt→HGNC mapping; skips the BioMart query |
| `hgnc_reference` | `""` | Archived HGNC complete set; skips the HGNC download |
| `ensembl_host` | `"https://e116.ensembl.org"` | Ensembl site queried with BioMart |
| `category_column` | `""` | Column holding the autoimmune / neurodegenerative category; empty = detect automatically |
| `run_enrichment` | `TRUE` | Set `FALSE` to skip the functional enrichment (Figures S1–S3) |
| `enrichment_top_n` | `10` | Terms per database shown in Figures S1–S3 (`Inf` = all significant) |

## Outputs

| Paper item | File in `results/` |
|---|---|
| Table 1 | `tables/Table_1_MS_subtype_topology.csv` |
| Table 4 | `tables/Table_4_virus_topology_top14.csv` |
| Table 5 | `tables/Table_5_MS_subtype_virus_shared_genes.csv` |
| Figures 2–9 | `figures/` (PNG at 300 dpi and PDF) |
| Figures S1–S3 | `figures/` |
| Data flow and symbol handling | `tables/Supp_disease_data_flow.csv`, `tables/Supp_virus_host_data_flow.csv`, `tables/Supp_*_symbol_resolution.csv` |
| Network summaries | `tables/Supp_disease_network_summary.csv`, `tables/Supp_virus_network_summary.csv` |
| Run provenance | `archive/run_summary.txt`, `archive/session_info.txt` |

## Reproducibility notes

- **Random seeds.** The notebook sets a global seed and seeds the Louvain community
  detection separately, so the reported community structure is reproducible.
- **Gene symbols.** Symbols are standardized with HGNChelper 0.8.15 and, where that
  leaves a symbol unresolved, against the HGNC complete set. Where one UniProt accession
  maps to several genes, the gene HGNC links to that accession is preferred, then an
  approved non-readthrough gene, with remaining ties broken alphabetically. Every
  rename, removal and tie is recorded in `results/symbol_audit/`.
- **Ensembl BioMart.** Since July 2026 `www.ensembl.org` runs the new Ensembl platform,
  which has no BioMart, and the Asia and US East mirrors are retired. BioMart is frozen
  at release 116 on the archive servers, so `ensembl_host` defaults to
  `https://e116.ensembl.org` (`https://e115.ensembl.org` is Ensembl's fallback). The
  archived mapping in `reference/` removes this dependency entirely.
- **Package versions.** `results/archive/session_info.txt` records the exact versions of
  the reported run; `renv.lock` can restore them with `renv::restore()`.

## Citation

If you use this code or data, please cite the article and this repository:

> Michael G., Afxenti S., Torres Cleuren Y. N., Torkildsen Ø., Spyrou G. M. Systems
> Bioinformatics Investigation of the EBV–MS Axis: Integrative Network Analysis of
> Epstein–Barr Virus and Multiple Sclerosis Subtypes. [journal], [year]. doi:[DOI]

See `CITATION.cff` for machine-readable metadata.

## Licence

Code in this repository is released under [choose a licence — MIT and GPL-3.0 are the
usual choices for research code]. The input datasets keep the licences of their original
providers; see `THIRD_PARTY_DATA.md`.

## Contact

George M. Spyrou — georges@cing.ac.cy
Bioinformatics Department, The Cyprus Institute of Neurology & Genetics, Nicosia, Cyprus
