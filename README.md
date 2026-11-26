# Supplementary material

**Mapping the Research Gap: A Bibliometric Analysis of Distributed Ledger Technology for Data Provenance in Military and Intelligence Contexts**

Duarte Polido Torrão, Carlos Bernardino, and Antonia Mariș. International Conference on Military Communication and Information Systems (ICMCIS 2027), Tartu, Estonia.

This repository holds the material needed to reproduce the science mapping reported in the paper.

## Contents

| File | Description |
|---|---|
| `scopus_query.txt` | Boolean query applied to the TITLE-ABS-KEY fields of Scopus |
| `scopus_records_93.csv` | The 93 records of the corpus, identified by Scopus EID and DOI, with year, document type, title, and source |
| `vosviewer_thesaurus.txt` | Thesaurus file loaded in VOSviewer to merge spelling and synonym variants |
| `figures/fig1_keyword_cooccurrence_clusters.png` | Keyword co-occurrence network with clusters (Fig. 1 of the paper) |
| `figures/fig2_keyword_overlay_publication_year.png` | Publication-year overlay of the same network (Fig. 2) |
| `figures/fig3_country_coauthorship.png` | Co-authorship network by country (Fig. 3) |

Only bibliographic identifiers are shared. Abstracts and keywords are not redistributed, in accordance with the Scopus terms of use. The full records can be retrieved from Scopus with the EIDs listed here.

## Corpus

- Database: Scopus
- Fields searched: title, abstract, and keywords (TITLE-ABS-KEY)
- Limits: journal articles and conference papers, publication years 2022 to 2026, final publication stage, no language filter
- Export date: 18 December 2025
- Records: 93 (55 conference papers and 38 journal articles)

## Reproducing the maps in VOSviewer 1.6.20

1. Import `scopus_records_93.csv` after retrieving the full records from Scopus in CSV format.
2. Keyword co-occurrence (Fig. 1 and Fig. 2)
   - Type of analysis: co-occurrence
   - Unit of analysis: all keywords
   - Counting method: full counting
   - Thesaurus file: `vosviewer_thesaurus.txt`
   - Minimum number of occurrences of a keyword: 5 (34 of 914 keywords retained)
   - Normalisation: association strength
   - Layout and clustering: VOS mapping and the default modularity-based clustering
   - Overlay: average publication year (score), as exported by VOSviewer
3. Country co-authorship (Fig. 3)
   - Type of analysis: co-authorship
   - Unit of analysis: countries
   - Counting method: full counting
   - Minimum number of documents of a country: 5 (6 of 35 countries retained)

## Licence

The query, the thesaurus, the record list, and the figures are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0).
