# United_States_Gun_Violence_Research
Statistical analysis of 389,850 U.S. gun violence incidents (2014–2023) using R, Quarto, and Census population data. Explores annual, seasonal, and geographic patterns; computes population-adjusted state rates; examines domestic violence mentions; and uses Monte Carlo permutation tests to compare weekday/weekend injuries and fatality outcomes.
# U.S. Gun Violence Statistical Analysis (2014–2023)

### Statistical Computing and Graphics with R | Grand Valley State University

**Researchers:** David Nganga and Caroline Alexander
**Course:** STA 518 – Statistical Computing and Graphics with R
**Tools:** R, RStudio, Quarto, ggplot2, dplyr, lubridate, stringr, flextable, and broom

## Project Overview

This research examines patterns in gun violence incidents across the United States between January 1, 2014, and December 31, 2023. Using Gun Violence Archive records and U.S. Census Bureau population estimates, the study investigates temporal trends, geographic differences, injury and fatality distributions, and incidents mentioning domestic violence.

The project applies statistical computing, data visualization, and Monte Carlo permutation testing to identify meaningful relationships within recorded gun violence data.

## Research Objectives

The study addresses five objectives:

1. Examine annual, monthly, and weekday patterns in gun violence incidents.
2. Compare geographic distributions using population-adjusted state-level rates.
3. Analyze the frequency and variability of fatalities and injuries.
4. Identify incident descriptions mentioning domestic violence.
5. Evaluate differences in injury and fatality outcomes through permutation testing.

## Data Sources

**Gun Violence Archive (GVA):** The primary dataset contains 389,850 recorded incidents, including information about incident dates, geographic locations, fatalities, injuries, and incident characteristics.

**U.S. Census Bureau:** American Community Survey population estimates support geographic comparisons and the calculation of rates per 100,000 residents.

Data cleaning included missing-value assessment, duplicate verification, date manipulation, text standardization, geographic identifier validation, and recovery of missing county names using Census reference data.

## Methodology

The analysis was conducted using R and documented through Quarto.

Descriptive statistics were calculated using `dplyr`, while `ggplot2` supported annual trend charts, histograms, boxplots, bar charts, and monthly heatmaps.

The `stringr` package was used to identify domestic violence terminology in incident descriptions. Census population estimates were integrated to support population-adjusted geographic analysis.

Two Monte Carlo permutation tests were conducted using reproducible random samples of 5,000 incidents and 500 permutations per test.

## Key Findings

The dataset recorded **389,850 incidents, 143,325 victims killed, and 305,283 victims injured** during the study period.

Annual recorded incidents increased from 27,091 in 2014 to a peak of 48,474 in 2021 before declining to 43,623 in 2023.

Domestic violence terminology appeared in 23,058 incident records.

Both permutation tests produced statistically significant results:

| Research Comparison                                       | t-Statistic | p-Value |
| --------------------------------------------------------- | ----------: | ------: |
| Weekday versus weekend injuries                           |      -5.041 |  0.0020 |
| Domestic violence mentions versus nonmentions: fatalities |       5.492 |  0.0020 |

These findings describe statistical associations rather than causal relationships.

## Limitations

The study relies on recorded incidents, which may be affected by reporting completeness, geographic differences, and missing information. Domestic violence detection depends on available textual descriptions. The permutation tests also assume exchangeability, which may be affected by temporal and geographic clustering.

## Reproducibility

The repository contains the Quarto source document, rendered research report, and supporting analysis materials. Users can reproduce the analysis in RStudio using the required packages and appropriately obtained source datasets.

## License and Attribution

Project code is available under the MIT License, subject to inclusion of the repository's license file. Original datasets remain subject to their providers' respective terms.

**Data sources:** [Gun Violence Archive](https://www.gunviolencearchive.org/) | [U.S. Census Bureau](https://www.census.gov/programs-surveys/acs)
