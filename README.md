# NYC Shooting Trends, 2016–2025

Exploratory data analysis and interactive visualization of a decade of recorded shooting incidents in New York City.

**[Explore the interactive report](https://mualladalgin.github.io/nyc-shooting-trends-analysis/)** (available once GitHub Pages is enabled) · [Analysis source](nyc-shooting-analysis.qmd)

## Overview

This project investigates pandemic-era changes, population-adjusted differences across boroughs, seasonal and hourly patterns, fatality patterns, and missing data in NYPD records.

## Methods and tools

- R and tidyverse: data acquisition, cleaning, incident deduplication, joins and aggregation.
- ggplot2, Plotly and patchwork: static and interactive visualizations.
- Population normalization: incidents per 100,000 residents for geographic and temporal comparisons.
- Chi-square and proportion tests: comparisons of incident timing across periods.
- naniar: missing-data exploration; Quarto: reproducible reporting.

## Key findings from the original analysis

- Recorded incidents rose sharply in 2020–2021 and subsequently declined.
- Recovery varied across boroughs; the Bronx remained above its pre-2020 rate in the study period.
- Incident counts showed seasonal and time-of-day patterns.
- Missing offender and location information varied across years and boroughs, limiting interpretation.

These findings are observational, not causal. Counts by time or location do not measure individual risk without exposure denominators.

## Data sources

- [NYC Open Data — shooting incidents](https://data.cityofnewyork.us/resource/5ucz-vwe8.csv)
- [Victim records](https://data.cityofnewyork.us/resource/pztn-9bne.csv) and [offender records](https://data.cityofnewyork.us/resource/gdk4-mbsv.csv)
- [NYC Department of City Planning — population estimates](https://www.nyc.gov/content/planning/pages/our-work/reports/nyc-population-estimate-trends)

## Reproduce the report

Install R and Quarto, then install the R dependencies:

```r
install.packages(c("tidyverse", "plotly", "patchwork", "scales", "paletteer", "naniar", "prismatic", "ggrepel", "rmarkdown"))
```

From the repository root, run `quarto render`. The report is written to `docs/index.html`. The source downloads public data on first run; results may change as the upstream datasets are updated.

## Contributors

Collaborative project by Mualla Dalgin, Rebecca Goldrup and Jessica Pinto. This portfolio edition preserves the original team analysis and attribution.
