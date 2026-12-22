# Results

Outputs of the run reported in the paper. A fresh run writes the same folder structure.

| Folder | Content |
|---|---|
| `tables/` | Tables 1–5 and the supplementary tables, as CSV |
| `figures/` | Figures 2–9 and S1–S3, each as PNG at 300 dpi and as PDF |
| `cytoscape/` | Node and edge tables for every network figure, for re-drawing in Cytoscape |
| `enrichment/` | GO, KEGG and Reactome results, the input gene sets and annotation metadata |
| `symbol_audit/` | Every gene symbol renamed or removed by the HGNC rules, ties between genes mapped to one UniProt accession, and the sensitivity of the virus network to those rules |
| `archive/` | Input manifest with MD5 checksums, the UniProt→HGNC mapping and HGNC reference used, session information, package versions and an index of all outputs |

`archive/run_summary.txt` is the quickest way to see what a given run did: R and package
versions, the annotation source, the HGNC download date and the headline counts.
