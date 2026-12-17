# SOCI_quant_502

# Collective Consciousness in the Streets and in the Commons

## Project overview

This project examines the relationship between offline collective action and online knowledge-seeking through two public data archives: the Crowd Counting Consortium (CCC) and Wikimedia Clickstream.

The central research question is:

**How do the Wikipedia pages people click on from the "Climate change" article change during months with major U.S. climate protests?**

The analysis tracks environmental and climate protest activity in the United States alongside monthly article-to-article referral patterns on English Wikipedia. It asks whether the destinations readers visit from the climate article change during months with unusually high levels of climate protest activity.

The project covers December 2017 through April 2026. It identifies protest-wave months using the 90th percentile of monthly climate and environmental protest counts, then compares changes in Wikipedia reading patterns during wave months with matched non-wave months.

The full analysis, including data cleaning, methodological decisions, visualizations, and interpretation, is documented in [`final/Data_Story.qmd`](final/Data_Story.qmd).

## Repository structure

The repository is organized to separate source data, processed data, analytical scripts, and the final research document.

## Repository structure

| Location | Contents |
|---|---|
| `archive/` | Previous drafts and project materials |
| `data/raw/ccc/` | Original Crowd Counting Consortium datasets |
| `data/raw/clickstream/` | Temporary Wikimedia Clickstream downloads |
| `data/processed/` | Processed datasets and filtered monthly Clickstream files |
| `final/` | Final data story, bibliography, and rendered PDF |
| `scripts/` | R scripts for downloading and processing Clickstream data |
| `Soci 502 Quant.Rproj` | RStudio project file |
| `README.md` | Project overview, data documentation, and reproduction instructions |
| `LICENSE` | Repository licensing information |
| `.gitignore` | Files and directories excluded from Git tracking |

Some generated files, including `needed_months.rds`, the monthly processed Clickstream files, and the rendered PDF, are created or updated during the analysis. The archive contains earlier project materials and is not required to reproduce the final analysis.

## Data sources

### 1. Crowd Counting Consortium

The Crowd Counting Consortium is a collaborative research project associated with Harvard Kennedy School and the University of Connecticut. It documents political demonstrations across the United States using publicly available reporting.

The project uses three CCC datasets, covering 2017 onward:

| File | Coverage |
|---|---|
| `ccc_compiled_20172020.csv` | 2017–2020 |
| `ccc_compiled_20212024.csv.gz` | 2021–2024 |
| `ccc-phase3-public.csv` | 2025 onward |

The raw files are stored in `data/raw/ccc/`.

Source: [Harvard Dataverse: Crowd Counting Consortium](https://dataverse.harvard.edu/dataverse/crowdcountingconsortium/).

### 2. Wikimedia Clickstream

Wikimedia Clickstream provides monthly records of transitions between articles on English Wikipedia. Each record identifies a previous page (`prev`), a destination page (`curr`), a transition type (`type`), and the number of recorded clicks (`n`).

The analysis uses transitions originating from the English Wikipedia article on climate change. Because the article was renamed from *Global warming* to *Climate change* in August 2020, the analysis uses the former title before August 2020 and the latter title afterward.

Only transitions classified as `link` are included in the analysis. Wikimedia's published Clickstream data suppresses transitions occurring fewer than ten times in a month.

Source: [Wikimedia Clickstream monthly dumps](https://dumps.wikimedia.org/other/clickstream/).

The original monthly Clickstream downloads are not stored in the repository because of their size. Instead, the repository retains the filtered monthly `.rds` files used in the analysis. If a required processed file is missing, the download script retrieves the corresponding monthly source file, filters it, and saves the result locally.

## Reproducing the analysis

### Requirements

To reproduce the project, you will need:

- R version 4.1 or later.
- RStudio (recommended).
- Quarto.
- A LaTeX distribution for PDF rendering, such as TinyTeX.
- An internet connection if any required processed Clickstream files need to be downloaded.

The analysis uses the following R packages:

- `tidyverse`
- `lubridate`
- `scales`
- `knitr`
- `rmarkdown`

The resulting PDF will be saved in the `final/` directory.

The QMD contains the complete cleaning, analysis, validation checks, and visualization code. The supporting download script executes the retrieval and filtering of Wikimedia Clickstream files.

## References

The full bibliographic information for the CCC and Wikimedia datasets is provided in `final/data.bib`. Package citations are generated during rendering.

## AI statement

Claude was used throughout this assignment to troubleshoot individual code chunks, primarily by working through error messages and helping resolve problems with downloading, cleaning, and processing Wikimedia Clickstream data. It was also used to help organize the repository's file structure and update file paths following the reorganization.