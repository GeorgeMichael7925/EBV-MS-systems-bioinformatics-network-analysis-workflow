# Input data

The notebook expects these four files in this folder. They are **not redistributed
here** where the provider's licence does not allow it — download them from the sources
below. `../results/archive/input_manifest.csv` holds the MD5 checksum of each file as
used in the reported run, so you can confirm you have the same version.

| File | Source | Version / access date |
|---|---|---|
| `human_disease_stacked11082025.tsv` | DISEASES (JensenLab), https://diseases.jensenlab.org/Downloads — "human_disease_textmining_filtered" / integrated channel | downloaded 11 August 2025 |
| `mondo_filtered_diseases_bottom_level.csv` | Derived from MONDO (https://mondo.monarchinitiative.org/), bottom-level autoimmune and neurodegenerative terms with their DOIDs | MONDO release [fill in] |
| `df_DO_not_MONDO.csv` | Derived from the Disease Ontology (https://disease-ontology.org/), terms absent from the MONDO selection | DO release [fill in] |
| `matched_with_all_phi14082025_1.tsv` | Merged PHISTO (http://phisto.org/) and VirHostNet (https://virhostnet.prabi.fr/) herpesvirus–human protein–protein interactions | merged 14 August 2025 |

## Expected columns

The notebook validates the columns it needs on load and stops with a clear message if a
file is missing or shaped differently, so a mismatch will not fail silently.

## Note on the derived files

`mondo_filtered_diseases_bottom_level.csv` and `df_DO_not_MONDO.csv` are selections made
for this study rather than straight downloads. [Describe briefly how the selection was
made, or point to the script that produced it, so a reader can rebuild it.]
