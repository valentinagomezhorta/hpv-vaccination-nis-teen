# Provider recommendations and adolescent HPV vaccination in the United States

**Valentina Gomez** · MPH capstone in Epidemiology and Biostatistics  
CUNY Graduate School of Public Health and Health Policy · 2026

[View the annotated R analysis](Gomez_Capstone_Analysis.Rmd) · [Get the CDC data](https://www.cdc.gov/nis/php/datasets-teen/index.html)

Among 63,389 U.S. adolescents aged 13–17, HPV vaccination was more common when a parent reported that a health care provider had recommended the vaccine. I examined whether the strength of that association differed by maternal education and Hispanic ethnicity.

## Key findings

From 2020 to 2023, the estimated percentage of parents reporting a provider recommendation fell from **81.8% to 77.5%**, a decline of 4.3 percentage points.

| Provider-verified outcome | Adjusted prevalence ratio (95% CI) |
| --- | --- |
| HPV vaccine initiation (at least one dose) | 1.43 (1.38–1.48) |
| Up-to-date HPV vaccination | 1.63 (1.56–1.71) |

Each estimate compares adolescents whose parents reported a recommendation with those whose parents reported none. For example, after adjustment, initiation was **43% more prevalent** in the first group.

### How did the association vary across groups?

For vaccine initiation, the adjusted prevalence ratio was 1.11 among adolescents whose mothers had fewer than 12 years of education and 1.59 among those whose mothers were college graduates. It was 1.21 among Hispanic adolescents and 1.54 among non-Hispanic adolescents. Each comparison of recommendation versus no recommendation was made **within** the named group.

Both maternal education and Hispanic ethnicity modified the association for each vaccination outcome on the prevalence ratio scale (all interaction tests *p* < 0.001).

## Study design and analysis

I pooled four annual public-use files from the CDC’s National Immunization Survey–Teen (NIS-Teen) for a repeated cross-sectional analysis. Parents reported whether a provider recommended vaccination. Provider records established vaccination status.

| Sample selection | Records remaining |
| --- | ---: |
| Pooled records, 2020–2023 | 176,702 |
| Adequate provider data and valid provider-phase weight | 70,776 |
| Nonmissing recommendation response | 65,275 |
| Complete data for the planned analyses | 63,389 |

I harmonized annual variables in R and incorporated provider-phase weights, strata and primary sampling units. I fitted survey-weighted modified Poisson models with robust variance to estimate adjusted prevalence ratios and 95% confidence intervals. The overall models adjusted for age, sex, race and ethnicity, Census region, insurance, household poverty and survey year. I tested each potential effect modifier in a separate interaction model.

**Interpretation.** The survey cannot establish whether a recommendation preceded vaccination. Differences in reported recommendations could reflect how often providers offered them, how parents understood them or what parents recalled. These data cannot distinguish those explanations or establish causality.

## Reproduce the analysis

1. Download the **Dataset** and **R Input Statements** for each year from 2020 through 2023 on the [CDC NIS-Teen data page](https://www.cdc.gov/nis/php/datasets-teen/index.html). Follow the annual instructions to import each dataset into R. The raw data are not included here.
2. Create a folder named `data` beside `Gomez_Capstone_Analysis.Rmd`. Save each imported data frame with the matching name below. The analysis starts from these four R workspaces.

| Year | R object | File |
| --- | --- | --- |
| 2020 | `NISTEENPUF20` | `data/NISTEENPUF20.RData` |
| 2021 | `NISTEENPUF21` | `data/NISTEENPUF21.RData` |
| 2022 | `NISTEENPUF22` | `data/NISTEENPUF22.RData` |
| 2023 | `NISTEENPUF23` | `data/NISTEENPUF23.RData` |

For example, once the 2020 data frame is named `NISTEENPUF20`, run `save(NISTEENPUF20, file = "data/NISTEENPUF20.RData")` from the project folder. Repeat for each year.

3. Install the required packages in R.

```r
install.packages(c(
  "rmarkdown", "knitr", "tidyverse", "readxl", "survey", "srvyr",
  "kableExtra", "ggplot2", "dplyr", "DiagrammeR", "DiagrammeRsvg", "rsvg"
))
```

4. Use a fresh R session in RStudio with the project folder as the working directory. The tables use LaTeX, so PDF rendering requires a LaTeX installation such as TinyTeX.

```r
rmarkdown::render("Gomez_Capstone_Analysis.Rmd", output_format = "pdf_document")
```

5. Check the sample counts against the table above. The report includes model results, tables, trend figures, a sample flowchart and `sessionInfo()` for the R environment. Rendering also writes `sample_flowchart.png` to the project folder.
