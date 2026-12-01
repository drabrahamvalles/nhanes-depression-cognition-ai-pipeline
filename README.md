# Depressive symptoms and cognitive function in older adults

## About this repository

I led this study, from defining the clinical research question and designing the study
to selecting variables, setting exclusion criteria, and verifying the statistical results.
I used AI-assisted coding workflows to accelerate R script implementation, debugging,
and Quarto report generation. Anthropic Claude helped draft and review the analysis
plan, and OpenAI Codex implemented and tested the code.

### My role as project lead

- Defined the clinical research question on depressive symptoms and cognitive performance in older adults.
- Designed the cross-sectional study, selected the variables, and set the exclusion criteria.
- Evaluated which NHANES cycles had suitable cognitive data and approved the statistical analysis plan before implementation.
- Independently verified all statistical outputs and reviewed how the report presented effect estimates, sample sizes, and p-values.
- Published the repository after completing the review.

> Code developed with AI assistance; study design and analytic decisions by the author.

AGENTS.md contains the instructions the AI agent followed.

## Data and methods

We linked the public NHANES 2011–2012 and 2013–2014 demographics, depression screener, and cognitive functioning files by `SEQN`. The final analytic sample included 3,184 U.S. adults aged 60 and older. The survey design uses four-year examination weights, strata, and primary sampling units. Survey-weighted linear regressions relate each test score to continuous PHQ-9, adjusting for age, sex, education, and race and ethnicity. Each model includes participants from the analytic sample with an observed score for that test.

## Main finding

A higher PHQ-9 score was associated with lower adjusted scores on CERAD learning, CERAD delayed recall, animal fluency, and the Digit Symbol Substitution Test (DSST). For DSST, each additional PHQ-9 point was associated with a 0.60-point lower score (95% CI, 0.39 to 0.81 points lower).

![Weighted mean animal fluency and DSST scores with 95% confidence intervals across three PHQ-9 categories](figures/fluency_dsst_by_phq9.png)

## Limitations

The cross-sectional design cannot establish temporal order or causality. Public-use ages of 80 years and older are recorded as 80, limiting age adjustment in the oldest group. The data describe 2011–2014, and missing test scores may affect who is represented in each model.

## Reproduce the analysis

Install R and Quarto. From the repository root, restore the R packages and run the scripts in order.

```sh
Rscript -e 'renv::restore()'
Rscript R/01_download.R
Rscript R/02_clean.R
Rscript R/03_analysis.R
Rscript R/04_figures.R
```

Rebuild the self-contained HTML report.

```sh
quarto render report/report.qmd
mkdir -p docs
mv report/report.html docs/index.html
```

