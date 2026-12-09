# Corporate Innovation and Future Stock Returns

**ACCT3112 Final Project | The University of Hong Kong | November 2026**

**Authors:** Xi Cheng, Zhou Zhengyu and Xie Hongyi

## Research questions

1. Do companies with more granted patents earn higher subsequent market-adjusted stock returns?
2. Do citations within six months of a patent grant provide additional information about returns after controlling for the number of grants?

The project matches WRDS US Patents records with Compustat financial statements and CRSP monthly stock and market returns. We count patent grants in calendar year t, form the sample at the end of June in t+1, and measure cumulative market-adjusted returns from July in t+1 to June in t+2.

## Main findings

The quantity analysis uses 14,670 company-year observations from 3,300 companies with matched grants and twelve usable monthly returns in the 2011–2019 grant cohorts.

| Annual grants | Company-years | Mean 12-month CAR |
| --- | ---: | ---: |
| 1 | 3,305 | 2.32% |
| 2–5 | 4,642 | 3.33% |
| 6 or more | 6,723 | 4.96% |

The coefficient on log(1 + patent count) remains positive after controlling for firm size, operating profitability and grant year. The six-month citation analysis uses 12,936 company-years in the 2011–2018 grant cohorts. The citation coefficient has a conventional two-sided p-value of 0.45. These findings are associations and may reflect differences in risk or other firm characteristics.

## Project materials

- [Final research report (PDF)](final_report.pdf)
- [Research poster (PDF)](project_poster.pdf)
- [Report source (R Markdown)](final_report.Rmd)
- [Poster source (R Markdown)](project_poster.Rmd)

These are the team's final V5 report and poster files.

## Reproduction

Both R Markdown files use R, RStudio/rmarkdown, knitr, dplyr (version 1.1 or later), ggplot2, tidyr and XeLaTeX. The poster requires the Latin Modern Sans fonts supplied by the TeX distribution.

For authorized researchers who have access to the saved company-year panel, place `part_abc_company_year_candidates.rds` alongside the two R Markdown files, or set the `merged_rds` parameter to its location. Knit the report and poster in fresh R sessions.

To rebuild the panel from authorized WRDS exports, set `rebuild_raw: true` in `final_report.Rmd`. Point `raw_dir` to the directory containing the eight inputs listed in the setup chunk. Raw mode also requires readr and lubridate. Set the poster's `merged_rds` parameter to the rebuilt panel after the report saves it.

The company-level dataset and source database exports require authorized access under the relevant WRDS and data-provider terms. They are supplied separately through the course's submission process. The PDF report and poster include the aggregate results, and the R Markdown sources document the analysis.
