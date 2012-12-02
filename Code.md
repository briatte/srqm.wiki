## Timeline

| Sections   | Topics           | Data    | Essential commands                                           | Project                             |
|:-----------|:-----------------|---------|:-------------------------------------------------------------|-------------------------------------|
| (1) I.1    | **Stata**        |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | **Introduction** (*)                |
|     |                         |         | File navigation:      `browse`, `do edit`                    |                                     |
|     |                         |         | Command execution:    `do`, `run`, `log`                     |                                     |
|     |                         |         | Command installation: `adopath`, `ssc install`               |                                     |
| (2) I.2   | **Datasets**      | NHIS    | Data load:            `use`, `clear`, `svyset`               | **[Project timeline][planning]**    |
|     |                         |         | Data description:     `lookfor` `d`, `codebook`, `ren`       |                                     |
|     |                         |         | Missing values:       `count`, `li`, `in`, `misstable`       |                                     |
|     |                         |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           |                                     |
| (3) I.3   | **Variables**     | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | **[Project registration][projects]**|
|     |                         |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`   |                                     |
|     |                         |         | Recoding:             `gen`, `replace`, `recode`, `irecode`  |                                     |
|     |                         |         | Encoding:             `la`, `decode`, `encode`               |                                     |
| (4) I.4   | **Distributions** | NHIS    | Density:              `hist`, `kdensity`, `gr hbox`          | **[Project template][template]**    |
|            |                  |         | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` |                                     |
| (5) II.1   | **Estimation**   | NHIS    | Confidence intervals: `ci`, `prop`, `serrbar`                | **Draft No. 1**                     |
|            |                  |         | Project tools:        `stab`, `repl`                         |                                     |
| (6) II.2   | **Comparison**   | ESS     | Comparing means:    `ttest`, `prtest`, `gr dot`, `gr bar`    |                                     |
|            |                  |         | Proportions:        `chi2`, `tabchi`, `tabodds`, `spineplot` |                                     |
| (7) II.3   | **Correlation**  | QOG     | Correlation coefficients:  `corr`, `pwcorr`, `mkcorr`        |                                     |
|            |                  |         | Correlation matrixes:      `sc`, `gr mat`                    |                                     |
| (8) II.4   | **Modelling**    | QOG     | Ordinary least squares:  `reg`, `i.`, `predict`, `rvfplot`   |                                     |
|            |                  |         | Visualization:             `lfit`, `lfitci`, `lowess`        |                                     |
| (9) III.1  | **Linear regression**   | ESS | Standardized coefficients: `beta`                         | **Draft No. 2**                     |
|            |                         |     | Model interpretation:      `leanout`, `estout`            |                                     |
| (10) III.2 | **Logistic regression** | ESS | Log-odds, odds ratios:   `tabodds`, `logit`               |                                     |
|            |                         |     | Marginal effects:        `margins`, `marginsplot`         |                                     |
| (11) III.3 | **Diagnostics**  |        QOG | Residuals:                  `rsta`, , `avplot`            |                                     |
|            |                  |            | Interactions:               `c.`, `#`, `vif`, `collin`    |                                     |
| (12) III.4 | **Extensions**   |        GSS | Ordered logistic regression: `ologit`                     | **Final paper**                     |
|            |                  |            | Corrected standard errors: `bootstrap`, `cluster`, `xt`   |                                     |

# Sections

Sections are (course sessions), slides parts and *Stata Guide* segments. The final breakdown is not ready yet.

- Introduction
  1. Introduction (course logistics and Stata setup)
- Part Ia: Data visualization
  2. Datasets
  3. Variables
  4. Distributions
- Part Ib: Estimation
  5. Draft 1
- Part IIa: Hypothesis tests
  6. Comparison
  7. Correlation
- Part IIb: OLS
  8. Draft 2
- Part IIIa: Regression models
  9. Linear (include OLS)
  10. Logistic
- Part IIIb: Extensions
  11. Diagnostics
  12. Advanced modelling
- Final paper instructions

(*) Slides: introduction, setup, logistics (pick up student representative and upload contact details to ENTG; review slides and material).

[planning]: http://goo.gl/BJHkQ
[projects]: http://goo.gl/brYmB
[template]: http://goo.gl/7u8oa

# Structure of do-files

- __// Header__
- setup
- __Data description__
  - `use`
  - _Depedent variable_
  - _Breakdowns_ (if any)
  - _Independent variables_
  - _Subsetting_
  - _Normality_
  - _Export summary statistics_
- __Association tests__
  - (#) DV-IV relationships
  - (#) IV-IV relationships
  - _Covariates_
- __Regression models__
  - (#) Models with DV
  - _Models with covariates_
  - _Export regression results_
- __// End__
