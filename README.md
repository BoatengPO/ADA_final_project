# Psychosocial Vulnerability and Multimorbidity Among Adults Aged 65 and Older (BRFSS 2023)

## Project Description

This repository includes the dataset and R Markdown code for my Advanced Data Analysis
final project. The project examines whether psychosocial vulnerability (PVI), based on
loneliness and lack of social and emotional support, is associated with the number of
chronic conditions and cardiometabolic conditions among adults aged 65 and older, and
whether sex modifies these associations.

The data come from the 2023 Behavioral Risk Factor Surveillance System (BRFSS), Centers
for Disease Control and Prevention (CDC), for the 33 states and the District of Columbia
that fielded the Social Determinants and Health Equity module:
https://www.cdc.gov/brfss/annual_data/annual_2023.html. BRFSS data are public and
de-identified.

## Files Included

- `data/brfss2023_pvi_extract.csv`: dataset used for the analysis (259,101 respondents in
  the 34 module jurisdictions, 29 variables). It is an extract of the full CDC file
  (`LLCP2023.XPT`, about 1 GB), which is too large for GitHub.
- `analysis.Rmd`: R Markdown code for the full analysis
- `analysis.html`: knitted output of `analysis.Rmd`, with all results (download and open in a browser)
- `README.md`: this file

Running the code creates an `output/` folder with the result tables and figures.

## What the Code Does

- Makes the data extract from the CDC file (section 0; runs only if the extract is missing)
- Reads in the dataset and checks that all needed variables are present
- Cleans and recodes variables: the eight chronic conditions and their count, the
  cardiometabolic count, loneliness, lack of support, PVI (low, moderate, high) and
  covariates; sets "don't know" and "refused" to missing
- Defines the analytic sample (adults aged 65 and older with complete data, n = 81,020)
  and compares included and excluded respondents
- Sets up the BRFSS survey design (strata, primary sampling units, final weight)
- Creates weighted summary statistics by PVI level (Table 1)
- Fits survey-weighted quasi-Poisson regression models to estimate count ratios,
  unadjusted and adjusted for age, sex, race and ethnicity, education, marital status,
  living alone, veteran status, urban-rural residence and state
- Tests for trend and for effect modification by sex (PVI x sex interaction, Wald test)
- Checks model assumptions (dispersion, log-linearity of PVI)
- Runs sensitivity analyses: adding frequent mental distress, adding household income,
  and multiple imputation (10 datasets)
- Creates figures: sample flow diagram, mean number of conditions by PVI, and count
  ratios across analyses

## How to Run the Code

1. Download or clone this repository to your computer.
2. Install R and the packages used:
   `install.packages(c("dplyr", "survey", "mice", "mitools", "rmarkdown", "knitr", "haven"))`
3. Open `analysis.Rmd` in RStudio.
4. Make sure your working directory is set to the folder where the files are saved
   (Session > Set Working Directory > To Source File Location).
5. Knit the file, or run the chunks in order. Multiple imputation takes several hours;
   to skip it, run:
   `rmarkdown::render("analysis.Rmd", params = list(run_mi = FALSE))`

Analysis run in R 4.5.2 with survey 4.5, mice 3.19.0, mitools 2.4, dplyr 1.2.1,
rmarkdown 2.30 and knitr 1.51.

## Author

- Name: Prince Obed Boateng
- Course: Advanced Data Analysis, Bursky School of Public Health, Washington University in St. Louis
- Date: November 2026
