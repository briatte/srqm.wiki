## Timeline

| #  | Topics           | Data    | Essential commands                                           | Project                             |
|:---|:-----------------|---------|:-------------------------------------------------------------|-------------------------------------|
| 1  | **Stata**        |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | **Introduction** (*)                |
|    |                  |         | File navigation:      `browse`, `do edit`                    |                                     |
|    |                  |         | Command execution:    `do`, `run`, `log`                     |                                     |
|    |                  |         | Command installation: `adopath`, `ssc install`               |                                     |
| 2  | **Datasets**     | NHIS    | Data load:            `use`, `clear`, `svyset`               | **[Project timeline][planning]**    |
|    |                  |         | Data description:     `lookfor` `d`, `codebook`, `ren`       |                                     |
|    |                  |         | Missing values:       `count`, `li`, `in`, `misstable`       |                                     |
|    |                  |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           |                                     |
| 3  | **Variables**    | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | **[Project registration][projects]**|
|    |                  |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`   |                                     |
|    |                  |         | Recoding:             `gen`, `replace`, `recode`, `irecode`  |                                     |
|    |                  |         | Encoding:             `la`, `decode`, `encode`               |                                     |
| 4  | **Distributions** | NHIS   | Density:              `hist`, `kdensity`, `gr hbox`          | **[Project template][template]**    |
|    |                  |         | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` |                                     |
| 5  | **Estimation**   | NHIS    | Confidence intervals: `ci`, `prop`, `serrbar`                | **Draft No. 1**                     |
|    |                  |         | Project tools:        `stab`, `repl`                         |                                     |
| 6  | **Comparison**   | ESS     | Comparing means:    `ttest`, `prtest`, `gr dot`, `gr bar`    |                                     |
|    |                  |         | Proportions:        `chi2`, `tabchi`, `tabodds`, `spineplot` |                                     |
| 7  | **Correlation**  | QOG     | Correlation coefficients:  `corr`, `pwcorr`, `mkcorr`        |                                     |
|    |                  |         | Correlation matrixes:      `sc`, `gr mat`                    |                                     |
| 8  | **Modelling**    | QOG     | Ordinary least squares:  `reg`, `i.`, `predict`, `rvfplot`   |                                     |
|    |                  |         | Visualization:             `lfit`, `lfitci`, `lowess`        |                                     |
| 9  | **Linear regression**   | ESS | Standardized coefficients: `beta`                         | **Draft No. 2**                     |
|    |                         |     | Model interpretation:      `leanout`, `estout`            |                                     |
| 10 | **Logistic regression** | ESS | Log-odds, odds ratios:   `tabodds`, `logit`               |                                     |
|    |                         |     | Marginal effects:        `margins`, `marginsplot`         |                                     |
| 11 | **Diagnostics**  |        QOG | Residuals:                  `rsta`, , `avplot`            |                                     |
|    |                  |            | Interactions:               `c.`, `#`, `vif`, `collin`    |                                     |
| 12 | **Extensions**   |        GSS | Ordered logistic regression: `ologit`                     | **Final paper**                     |
|    |                  |            | Corrected standard errors: `bootstrap`, `cluster`, `xt`   |                                     |

# Sections

Sections are (course sessions), slides parts and *Stata Guide* segments. The final breakdown is not ready yet.

- Introduction (course logistics and Stata setup)
   - Stata Guide (1) session 1
- Part I: Data visualization (univariate; 2--4)
   - Stata Guide (2) sessions 2 and 3: variables and datasets
   - Stata Guide (3) session 4: distributions and normality
- Part II: Hypothesis tests (bivariate)
   - Stata Guide (4) sessions 5 and 6: comparison of means and proportions
   - Stata Guide (5) sessions 8 and 9: correlation and least squares
- Part III: Regression models (multivariate)
   - Stata Guide (6) sessions 9 and 11: linear regression
   - Stata Guide (7) sessions 10 and 12: logistic regression
- Paper instructions
   - Stata Guide (8) sessions 5, 9 and 12: paper guide
  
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
