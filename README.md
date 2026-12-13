# SOCI_quant_502

## CCC Data

Raw CCC protest data are in `data/raw/ccc/`, downloaded from the CCC website https://dataverse.harvard.edu/dataverse/crowdcountingconsortium/:

- `ccc_compiled_20172020.csv`
- `ccc_compiled_20212024.csv.gz` (gzipped because the original was over GitHub's 100 MB limit)
- `ccc-phase3-public.csv` (2025, as available at download)

## Cleaning and definitions

- The three CCC phases name the topic column differently, so they were combined into one `topic` column.
- Events with no topic (~2.4%) were dropped. Only "environment" or "climate" events were kept, then counted per month.
- A **protest wave** is a month in the top 10% of monthly counts (an arbitrary cutoff; sensitivity tests are a next step).
- The study window runs from December 2017 to the last full month of CCC data.

## Wikipedia Data

The raw clickstream files (40 months of Wikimedia dumps) are not included.
data/processed/clickstream/ has the filtered results.

## AI Statement

This semester has taught me about the nuances of artificial intelligence. Admittedly, before this class, I have sort of trolley problemed my underderstanding of AI and through that an outright rejection would absolve me of having to understand this new technology. The AI chatbot Claude was used throughout this assignment to troubleshoot individual code chunks, primarily through pasting error messages into Claude for help debugging and for figuring out how to download, clean, then use the clickstream data without making other users of my data story have to download all of the click stream data. Claude was also used to aid reorganizing my file structure, helping to write code for my terminal to put my files into folders that made sense and to fix my pathways where needed (e.g. moving my data into the data folder then altering what file my code calls). 
