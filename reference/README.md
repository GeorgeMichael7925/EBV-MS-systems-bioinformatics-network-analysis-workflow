# Archived annotation

These files pin the annotation used in the reported run, so the analysis reproduces
exactly and does not drift as external databases are updated.

| File | What it is |
|---|---|
| `uniprot_to_hgnc_biomart.csv` | UniProt accession → HGNC symbol mapping retrieved from Ensembl BioMart, written by the run that produced the published results. Pass it as `annotation_cache` to skip the BioMart query. |
| `hgnc_complete_set.tsv.gz` | HGNC complete set as downloaded on 15 December 2026 (45,632 approved symbols). Pass it as `hgnc_reference` to skip the HGNC download. |

Both are written to `results/archive/` by every run, so a later run can be pinned to an
earlier one by copying them here.

Leave `annotation_cache` and `hgnc_reference` empty to fetch current annotation instead —
useful for checking how sensitive the results are to annotation updates, but the numbers
will no longer match the paper exactly.
