## Course structure

| #  | Session, slides      | Data    | Essential commands                                           | Handbook readings (excluding opt.)  |
|:---|:---------------------|---------|:-------------------------------------------------------------|:------------------------------------|
| 1  | **Introduction**     |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | Feinstein and Thomas, ch. 1         |
|    | The topic            |         | File navigation:      `browse`, `doedit`                     | Urdan, ch. 1                        |
|    | The course           |         | Command execution:    `do`, `run`, `log`                     | |
|    | Notes                |         | Command installation: `adopath`, `ssc install`, `srqm`       | |
| 2  | **Datasets**         | NHIS    | Data load:            `use`, `clear`, `svyset`               | Dataset documentation               |
|    | Data sources         |         | Data description:     `lookfor` `d`, `codebook`              | Dataset codebooks                   |
|    | Data structure       |         | Missing values:       `count`, `li`, `in`, `misstable`       | |
|    | Data exploration     |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           | |
| 3  | **Variables**        | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | Feinstein and Thomas, ch. 2.1–2.4   |
|    | Definitions          |         | Tabulating:           `tab, gen()`, `tab, sum()`, `table`    | Urdan, ch. 2-3                      |
|    | Issues               |         | Recoding:             `gen`, `clonevar`, `ren`, `replace`    | |
|    | Recoding             |         | Encoding:      `la`, `recode`, `irecode`, `decode`, `encode` | |
| 4  | **Distributions**    | NHIS    | Density:              `hist`, `kdensity`, `gr hbox`          | Feinstein and Thomas, ch. 2.5–2.6   |
|    | Histograms           |         | Normality:            `symplot`, `pnorm`, `qnorm`            | Urdan, ch. 4-5                      |
|    | Descriptors          |         | Transformations:      `gladder`                              | |
|    | Normal distribution  |         | Confidence intervals: `ci`, `prop`, `serrbar`                | |
| 5  | **First draft**      | NHIS    |                                                              | Feinstein and Thomas, ch. 5         |
|    |                      |         | Review of essential commands                                 | Urdan, ch. 6-7                      |
|    |                      |         | Summary statistics tables: `stab`                            | |
|    |                      |         |                                                              | |
| 6  | **Comparison**       | ESS     |                                                              | Feinstein and Thomas, ch. 6-7       |
|    |  Estimation          |         | Comparing means:    `ttest`, `prtest`, `gr dot`, `gr bar`    | Urdan, ch. 9 and 14                 |
|    |  Significance        |         | Proportions:        `chi2`, `tabchi`, `V`, `spineplot`       | |
|    |  Tests               |         |                                                              | |
| 7  |  **Correlation**     |         |                                                              | Feinstein and Thomas, ch. 6-7       |
|    |                      |         | Correlation coefficients:  `corr`, `pwcorr`, `mkcorr`        | Urdan, ch. 9 and 14                 |
|    |                      |         | Correlation matrixes:      `sc`, `gr mat`                    | |
|    |                      |         |                                                              | |
| 8  | **Regression**       | QOG     |                                                              | Feinstein and Thomas, ch. 4         |
|    |                      |         | Least squares:      `reg`, `i.`, `predict`, `rvfplot`        | Urdan ch. 13                        |
|    |                      |         | Visualization:      `lfit`, `lfitci`, `lowess`               | |
|    |                      |         |                                                              | |
| 9  | **Revised draft**    | QOG     |                                                              | Feinstein and Thomas, ch. 8.1-8.2, 10.1 |
|    |                      |         | Review of essential commands                                 | |
|    |                      |         | Model interpretation:      `leanout`, `estout`               | |
|    |                      |         |                                                              | |
| 10 | **Linear regression**| ESS     |                                                              | Feinstein and Thomas, ch. 9.1-9.2, 11 |
|    |                      |         | Residuals:                 `rsta`, `rvpplot`, `avplot`       | |
|    |                      |         | Specification:             `b`, `vif`, `c.`, `#`             | |
|    |                      |         |                                                              | |
| 11 | **Logistic regression** | ESS  |                                                              | Feinstein and Thomas, ch. 12.1-12.3, 13.1-13.3 |
|    |                      |         | Odds ratios:           `tabodds`                             | |
|    |                      |         | Specification:         `logit`, `ologit`, `linktest`         | |
|    |                      |         |                                                              | |
| 12 | **Final paper**      | GSS     |                                                              | Everything not read so far |
|    |                      |         | Marginal effects: `margins`, `marginsplot`                   | |
|    |                      |         | Panel effects: `xtset`,  `xtreg`, `xtlogit`, `re`, `fe`      | |
|    |                      |         |                                                              | |

Notes:

* the final deadline is usually one week after the last class.
* the `repl` command is in the works and might be added later.

## Code structure

- __/* Header */__
- setup
- __DATA DESCRIPTION__
  - `use`
  - _Depedent variable_
  - _Breakdowns_ (if any)
  - _INDEPENDENT VARIABLES_
  - _FINALIZING_ (`misstable`, subsetting)
  - _Normality_
  - _Export summary statistics_
- __ASSOCIATION TESTS__
  - (#) DV-IV relationships
  - (#) IV-IV relationships
  - _Covariates_
- __REGRESSION MODELS__
  - (#) Models with DV
  - _Models with covariates_
  - _Export regression results_
- __// End__

## `week1.do`

* Comments
* Practice
* Interface
* WARM-UP EXERCISE
* COMMANDS
  * Tip (1): Get to learn some syntax
  * Tip (2): Run all lines in sequential order
  * Tip (3): Keyboard shortcuts for Mac / Win
  * Tip (4): Command navigation
  * Tip (5): Run multiple lines together
* SETUP
  * (1) Memory
  * (2) Screen breaks
  * (3) Additional commands
  * (4) Working directory
  * (5) Log
* DATASETS
  * (1) List datasets
  * (2) European Social Survey Round 4, 2008
  * (3) Quality of Government, 2011
  * (4) World Values Survey, 2000
  * (5) General Social Survey, 2010
  * (6) Search across datasets
* HELP
* END

~ 580 lines

## `week2.do`

* DATA DESCRIPTION
  * Finding variables
  * Subsetting to cross-sectional format
  * Survey weights
* VARIABLE MANIPULATION
  * Dependent variable: Body Mass Index
  * Labelling a variable
  * Summary statistics
  * Visualization
  * Logical expressions
* INDEPENDENT VARIABLES
  * Summarizing over categories
  * Visualization over categories
* FINALIZING A DATASET
  * Patterns of missing values
  * Subsetting
* END

~ 380 lines

## `week3.do`

* DATA DESCRIPTION
  * Dependent variable: Support for sharia law
  * Recoding to dummies
  * Stacked plots with dummies
* INDEPENDENT VARIABLES
  * IV: Gender
  * IV: Age
  * IV: Education
  * IV: Employment status
  * IV: Household composition
  * IV: City size
* FINALIZING THE DATASET
* END

~ 370 lines

## `week4.do`

* DATA DESCRIPTION
  * Dependent variable: Body Mass Index
  * Independent variables
* DISTRIBUTION
  * Standard deviation
  * Outliers
* NORMALITY
  * Visual assessment
  * Formal assessment
  * Variable transformation
  * Comparison plot
* SAMPLING ERROR
  * Confidence intervals with means
  * Confidence intervals with proportions
* END

~ 390 lines

## `week5.do`

* DATA DESCRIPTION
  * Dependent variable: Body Mass Index
  * Breakdowns
  * Independent variables
  * Subsetting
  * Normality
* CONFIDENCE INTERVALS
  * IV: Age
  * IV: Gender
  * IV: Race
  * IV: Education
  * IV: Income
  * IV: Health insurance
  * IV: Health affordability
* EXPORT RESULTS
* END

~ 340 lines