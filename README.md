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

## Data processing and analytical decisions

The analysis is organized into four stages.

### 1. Cleaning the protest records

The three CCC datasets use different column names for their issue classifications. The analysis combines these into a single `topic` variable using the first available value across `issue_tags`, `issues`, and `issue_tags_summary`.

Events are classified as climate or environmental protests when their issue tags contain either "climate" or "environment". This approach retains multi-issue demonstrations, recognizing that environmental politics frequently intersects with other forms of collective action.

Events without an issue classification, approximately 2.4% of the combined records, are excluded. The analysis acknowledges that missing classifications are distributed unevenly across years.

### 2. Identifying protest waves

Monthly climate and environmental protest counts are calculated from December 2017 through April 2026.

A protest-wave month is defined as a month at or above the 90th percentile of monthly protest counts. This produces 11 wave months across the 101-month study period.

The threshold is an analytical choice rather than an established definition of a protest wave. It provides a consistent way to identify months of unusually high protest activity within the observed study period.

### 3. Selecting comparison months

The analysis compares changes in Wikipedia destinations from the month preceding a given month to that month itself.

Wave months immediately following another wave month are excluded from the comparison design, since their preceding month would also be classified as a protest wave. This leaves 10 eligible wave-month comparisons.

Each eligible wave comparison is matched with a non-wave comparison from the same calendar month, selecting the closest available year. Comparison months are not reused, and months immediately preceding wave months are excluded from the non-wave candidate pool.

The resulting design contains 10 matched sets, comprising 20 month-to-month comparisons and 40 distinct months.

### 4. Measuring changes in Wikipedia reading patterns

For each comparison, the analysis identifies the ten most-clicked destination articles in the preceding and subsequent months.

The primary measure is top-ten overlap: the number of destination articles appearing in both monthly top-ten lists. Scores range from zero to ten. A higher score indicates greater continuity in the most-visited destinations, while a lower score indicates more turnover.

The analysis compares median overlap between wave and non-wave comparisons and examines the number of new destinations entering the top ten.

Anomalous destination counts identified in December 2025 and January 2026 are also examined. Twenty-two destination pages are flagged using a comparison with neighbouring months. The analysis checks whether excluding these observations changes the median overlap results.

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

## Reproducibility and limitations

Several decisions are important to interpreting and reproducing the analysis.

1. The CCC records public demonstrations documented through available reporting. They do not represent every protest or every form of environmental political activity.

2. The classification of climate and environmental demonstrations depends on the issue tags supplied by CCC. The inclusion of multi-issue events and exclusion of untagged events are documented analytical decisions that may affect the resulting monthly counts.

3. Wikimedia Clickstream records page transitions rather than individual readers. It cannot establish whether readers participated in protests, what motivated their searches, or whether protest activity directly influenced their reading behaviour.

These limitations are discussed further in the final data story.

## References

The full bibliographic information for the CCC and Wikimedia datasets is provided in `final/data.bib`. Package citations are generated during rendering.

## AI statement

Claude was used throughout this assignment to troubleshoot individual code chunks, primarily by working through error messages and helping resolve problems with downloading, cleaning, and processing Wikimedia Clickstream data. It was also used to help organize the repository's file structure and update file paths following the reorganization.