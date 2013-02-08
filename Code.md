## Timeline

| #  | Topics           | Data    | Essential commands                                           | Project                             |
|:---|:-----------------|---------|:-------------------------------------------------------------|-------------------------------------|
| 1  | **Introduction** |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | setup (1/2)                         |
|    |                  |         | File navigation:      `browse`, `doedit`                     | __delegate__                        |
|    |                  |         | Command execution:    `do`, `run`, `log`                     |                                     |
|    |                  |         | Command installation: `adopath`, `ssc install`               |                                     |
| 2  | **Datasets**     | NHIS    | Data load:            `use`, `clear`, `svyset`               | setup (2/2)                         |
|    |                  |         | Data description:     `lookfor` `d`, `codebook`              | __coursework__                      |
|    |                  |         | Missing values:       `count`, `li`, `in`, `misstable`       |                                     |
|    |                  |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           |                                     |
| 3  | **Variables**    | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | [projects][projects] (1/3)          |
|    |                  |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`   | keywords, groups (1/2), __deadline__|
|    |                  |         | Recoding:             `gen`, `clonevar`, `ren`, `replace`    |                                     |
|    |                  |         | Encoding:             `la`, `recode`, `irecode`, `decode`, `encode` |                              |
| 4  | **Distributions** | NHIS   | Density:              `hist`, `kdensity`, `gr hbox`          | [projects][projects] (2/3)          |
|    |                  |         | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` | groups (2/2), examples, __template__|
| 5  | **Estimation**   | NHIS    | Confidence intervals: `ci`, `prop`, `serrbar`                | [projects][projects] (3/3)          |
|    |                  |         | Project tools:        `stab`, `repl`                         | projects, sharing, __draft #1__     |
| 6  | **Comparison**   | ESS     | Comparing means:    `ttest`, `prtest`, `gr dot`, `gr bar`    |                                     |
|    |                  |         | Proportions:        `chi2`, `tabchi`, `tabodds`, `spineplot` |                                     |
| 7  | **Correlation**  | QOG     | Correlation coefficients:  `corr`, `pwcorr`, `mkcorr`        |                                     |
|    |                  |         | Correlation matrixes:      `sc`, `gr mat`                    |                                     |
| 8  | **Modelling**    | QOG     | Ordinary least squares:  `reg`, `i.`, `predict`, `rvfplot`   | **Draft No. 2**                     |
|    |                  |         | Visualization:             `lfit`, `lfitci`, `lowess`        | Prelude to regression models        |
| 9  | **Linear regression**   | ESS | Standardized coefficients: `beta`                         |                                     |
|    |                         |     | Model interpretation:      `leanout`, `estout`            |                                     |
| 10 | **Logistic regression** | ESS | Log-odds, odds ratios:   `tabodds`, `logit`, `ologit`     |                                     |
|    |                         |     | Marginal effects:        `margins`, `marginsplot`         |                                     |
| 11 | **Diagnostics**  |        QOG | Residuals:                  `rsta`, , `avplot`            |                                     |
|    |                  |            | Interactions:               `c.`, `#`, `vif`, `collin`    |                                     |
| 12 | **Final paper**  |        GSS | Linear and logistic regression                            | **Final paper**                     |
|    |                  |            | Feedback and extensions                                   |                                     |

(*) Slides: introduction, setup, logistics (pick up student representative and upload contact details to ENTG; review slides and material).

[projects]: http://goo.gl/fvd3L
[readings]: http://f.briatte.org/teaching/quanti/
[planning]: http://goo.gl/BJHkQ
[projects2012]: http://goo.gl/brYmB
[template]: http://goo.gl/7u8oa

# Sections

Sections are (course sessions), slides parts and *Stata Guide* segments. The final breakdown is not ready yet.

- Introduction (course logistics and Stata setup)
   - Stata Guide (1) session 1
- Part I: Data visualization (univariate; 2--4)
   - Stata Guide (2) sessions 2 and 3: variables and datasets
   - Stata Guide (3) session 4: distributions and normality
- Part II: Hypothesis tests (bivariate)
   - Stata Guide (4) sessions 5 and 6: comparison of means and proportions
   - Stata Guide (5) sessions 7 and 8: correlation and least squares
- Part III: Regression models (multivariate)
   - Stata Guide (6) sessions 9 and 11: linear regression
   - Stata Guide (7) sessions 10 and 12: logistic regression
- Paper instructions
   - Stata Guide (8) sessions 5, 9 and 12: paper guide

# Slides

Sessions start with theory, review or example, end with readings or instructions

1. Intro                                  --
  - 1.1 (intro) course
  - 1.2 (intro) setup
  - 1.3 (intro) Stata
  - 1.4 readings: SG 1
2. Data                                   --
  - 2.1 (theory) types
  - 2.2 Sources
  - 2.3 Variables
  - 2.4 __projects__ (list, template)
3. Variables                              --
  - 3.1 (theory) types
  - 3.2 Recodes
  - 3.3 Descriptive stats
  - 3.4 readings: SG 2
4. Distributions                          --
  - 4.1 (review) of variable types
  - 4.2 Normality
  - 4.3 Transformations
  - 4.4 readings: SG 3
5. Estimation                             -- The Prophecy
  - 5.1 (review) of data, vars, distribs
  - 5.2 Standard error
  - 5.3 Confidence intervals
  - 5.4 __Draft 1__
6. Comparison                             -- half-done
  - 6.1 (theory) sig. tests
  - 6.2 t-test
  - 6.3 Chi^2
  - 6.4 readings: SG 4
7. Correlation                            -- done
  - 7.1 (review) of sig. tests
  - 7.2 correlation
  - 7.3 export matrixes
  - 7.4 readings: SG 5
8. Modelling                              -- done
  - 8.1 (example) model
  - 8.2 OLS
  - 8.3 `reg` output
  - 8.4 __Draft 2__
9. Linear                                 -- done
  - 9.1 (theory) linear model
  - 9.2 dummies
  - 9.3 beta coeffs
  - 9.4 readings: SG 6.1
10. Logistic                              --
  - 10.1 (theory) logistic model
  - 10.2 `logit` model
  - 10.3 `margins`
  - 10.4 readings: SG 7.1
11. Diagnostics                           -- done
  - 11.1 (review) of regression models
  - 11.2 residuals (`rsta`)
  - 11.3 interactions (`vif`, `collin`)
  - 11.4 readings: SG 6.2 and 7.2
12. __Final draft__                       -- done
  - 12.1 Structure
  - 12.2 Examples
  - 12.3 Mistakes
  - 12.4 THIS IS STATA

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
