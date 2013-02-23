## Course structure

| #  | Session, slides      | Data    | Essential commands                                           | Textbook readings    |
|:---|:---------------------|---------|:-------------------------------------------------------------|:---------------------|
| 1  | **Introduction**     |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | F & T, ch. 1         |
|    | The topic            |         | File navigation:      `browse`, `doedit`                     | Urdan, ch. 1 |
|    | The course           |         | Command execution:    `do`, `run`, `log`                     | |
|    | Notes                |         | Command installation: `adopath`, `ssc install`, `srqm`       | |
| 2  | **Datasets**         | NHIS    | Data load:            `use`, `clear`, `svyset`               | [Data `README` file][data] |
|    | Data sources         |         | Data description:     `lookfor` `d`, `codebook`              | Dataset documentation |
|    | Data structure       |         | Missing values:       `count`, `li`, `in`, `misstable`       | |
|    | Data exploration     |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           | |
| 3  | **Variables**        | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | F & T, ch. 2.1–2.4   |
|    | Definitions          |         | Tabulating:           `tab, gen()`, `tab, sum()`, `table`    | Urdan, ch. 2-3       |
|    | Issues               |         | Recoding:             `gen`, `clonevar`, `ren`, `replace`    | |
|    | Recoding             |         | Encoding:      `la`, `recode`, `irecode`, `decode`, `encode` | |
| 4  | **Distributions**    | NHIS    | Density:              `hist`, `kdensity`, `gr hbox`          | F & T, ch. 2.5–2.6   |
|    | Histograms           |         | Normality:            `symplot`, `pnorm`, `qnorm`            | Urdan, ch. 4-5       |
|    | Descriptors          |         | Transformations:      `gladder`                              | |
|    | Normal distribution  |         | Confidence intervals: `ci`, `prop`, `serrbar`                | |
| 5  | **First draft**      | NHIS    |                                                              | F & T, ch. 5         |
|    |                      |         | Review of essential commands                                 | Urdan, ch. 6-7       |
|    |                      |         | Summary statistics tables: `stab`                            | |
|    |                      |         |                                                              | |
| 6  | **Comparison**       | ESS     |                                                              | F & T, ch. 6-7       |
|    |  Estimation          |         | Comparing means:    `ttest`, `prtest`, `gr dot`, `gr bar`    | Urdan, ch. 9 and 14  |
|    |  Significance        |         | Proportions:        `chi2`, `tabchi`, `V`, `spineplot`       | |
|    |  Tests               |         |                                                              | |
| 7  |  **Correlation**     |         |                                                              | F & T, ch. 6-7       |
|    |                      |         | Correlation coefficients:  `corr`, `pwcorr`, `mkcorr`        | Urdan, ch. 9 and 14  |
|    |                      |         | Correlation matrixes:      `sc`, `gr mat`                    | |
|    |                      |         |                                                              | |
| 8  | **Regression**       | QOG     |                                                              | F & T, ch. 4         |
|    |                      |         | Least squares:      `reg`, `i.`, `predict`, `rvfplot`        | Urdan ch. 13         |
|    |                      |         | Visualization:      `lfit`, `lfitci`, `lowess`               | |
|    |                      |         |                                                              | |
| 9  | **Revised draft**    | QOG     |                                                              | F & T, ch. 8.1-8.2, 10.1 |
|    |                      |         | Review of essential commands                                 | |
|    |                      |         | Model interpretation:      `leanout`, `estout`               | |
|    |                      |         |                                                              | |
| 10 | **Linear regression**| ESS     |                                                              | F & T, ch. 9.1-9.2, 11 |
|    |                      |         | Residuals:                 `rsta`, `rvpplot`, `avplot`       | |
|    |                      |         | Specification:             `b`, `vif`, `c.`, `#`             | |
|    |                      |         |                                                              | |
| 11 | **Logistic regression** | ESS  |                                                              | F & T, ch. 12.1-12.3, 13.1-13.3 |
|    |                      |         | Odds ratios:           `tabodds`                             | |
|    |                      |         | Specification:         `logit`, `ologit`, `linktest`         | |
|    |                      |         |                                                              | |
| 12 | **Final paper**      | GSS     |                                                              | Everything not read so far |
|    |                      |         | Marginal effects: `margins`, `marginsplot`                   | |
|    |                      |         | Panel effects: `xtset`,  `xtreg`, `xtlogit`, `re`, `fe`      | |
|    |                      |         |                                                              | |

[data]: https://github.com/briatte/srqm/blob/master/data/README.md

Notes:

* the final deadline is usually one week after the last class.
* the `repl` command is in the works and might be added later.

# Slides

This is my own little draft synopsis. The handbook readings are shown on the [course website](http://f.briatte.org/teaching/quanti/).

1. Introduction (24 slides): __setup__
2. Datasets (25 slides): __data 1/2__
3. Variables (7 slides): __data 2/2, univariates 1/2__
4. Distributions (15 slides): __univariates 2/2__
5. Estimation ( slides): __draft #1, bivariates 1/2__
6. Comparison ( slides): __feedback #1, bivariates 2/2__
  - Significance
  - *t*-test
  - Chi^2
  - Practice
7. Correlation ( slides): __bivariates 2/3, OLS 1/2__
  - (review): sig. tests
  - Correlation
  - Exporting the matrix
  - Practice

Next is draft:

8. Regression ( slides): __OLS 2/2, multiple regression 1/5__
  - (review): model
  - 8.2 OLS
  - 8.3 `reg` output
  - 8.4 __Draft 2__
9. Interactions ( slides): __draft #2, multiple regression 2/5__
  - 9.1 (theory) linear model
  - 9.2 dummies
  - 9.3 beta coeffs
  - Draft #2
10. Linear ( slides): __feedback #2, multiple regression 3/5__
11. Logistic ( slides): __multiple regression 4/5__
  - 10.1 (theory) logistic model
  - 10.2 `logit` model
  - 10.3 `margins`
  - 10.4 readings: SG 7.1
12. Specification ( slides): __final paper, multiple regression 5/5__
  - (review): regression models
  - Residuals (`rsta`)
  - Interactions (`vif`, `collin`)
  - Readings: SG 6.2 and 7.2

# Stata Guide v.2

- Introduction (logistics, setup)
   - Stata Guide (1) session 1
- Part I: Data visualization (univariate; 2--4)
   - Stata Guide (2) sessions 2 and 3: datasets and variables
   - Stata Guide (3) sessions 4 and 5: distributions and normality
- Part II: Hypothesis tests (bivariate)
   - Stata Guide (4) session 6: means and proportions
   - Stata Guide (5) sessions 7 and 8: correlation and least squares
- Part III: Regression models (multivariate)
   - Stata Guide (6) sessions 9 and 11: linear regression
   - Stata Guide (7) sessions 10 and 12: logistic regression
- Paper instructions
   - Stata Guide (8) sessions 5, 9 and 12: paper guidelines