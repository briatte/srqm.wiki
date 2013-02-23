## Course structure

| #  | Session, slides      | Data    | Essential commands                                           | Readings (missing Stata Guide)      |
|:---|:---------------------|---------|:-------------------------------------------------------------|:------------------------------------|
| 1  | **Introduction**     |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | Feinstein and Thomas, ch. 1         |
|    | The topic            |         | File navigation:      `browse`, `doedit`                     | Urdan, ch. 1                        |
|    | The course           |         | Command execution:    `do`, `run`, `log`                     | __Setup 1/2__                       |
|    | Notes                |         | Command installation: `adopath`, `ssc install`, `srqm`       | __Elect delegate__                  |
| 2  | **Datasets**         | NHIS    | Data load:            `use`, `clear`, `svyset`               | Dataset documentation               |
|    | Data sources         |         | Data description:     `lookfor` `d`, `codebook`              | Dataset codebooks                   |
|    | Data structure       |         | Missing values:       `count`, `li`, `in`, `misstable`       | __Setup 2/2__                       |
|    | Data exploration     |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           | __Set coursework__                  |
| 3  | **Variables**        | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | Feinstein and Thomas, ch. 2.1–2.4   |
|    | Definitions          |         | Tabulating:           `tab, gen()`, `tab, sum()`, `table`    | Urdan, ch. 2-3                      |
|    | Issues               |         | Recoding:             `gen`, `clonevar`, `ren`, `replace`    | __Groups 1/2__                      |
|    | Recoding             |         | Encoding:      `la`, `recode`, `irecode`, `decode`, `encode` | __Set keywords and deadlines__      |
| 4  | **Distributions**    | NHIS    |                                                              | Feinstein and Thomas, ch. 2.5–2.6   |
|    | Histograms           |         | Density:              `hist`, `kdensity`, `gr hbox`          | Urdan, ch. 4-5                      |
|    | Descriptors          |         | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` | __Groups 2/2__                      |
|    | Normal distribution  |         |                                                              | __Show template and examples__      |
| 5  | **Estimation**       | NHIS    |                                                              | Feinstein and Thomas, ch. 5         |
|    | Review               |         |                                                              | Urdan, ch. 6-7                      |
|    | Confidence intervals |         | Confidence intervals: `ci`, `prop`, `serrbar`                |                                     |
|    | __Draft #1__         |         | Summary statistics tables: `stab`                            | __Set draft #1 instructions__       |
| 6  | **Comparison**       | ESS     |                                                              | Feedback #1                         |
|    |                      |         | Comparing means:    `ttest`, `prtest`, `gr dot`, `gr bar`    |                                     |
|    |                      |         | Proportions:        `chi2`, `tabchi`, `V`, `spineplot`       |                                     |
|    |                      |         |                                                              |                                     |
| 7  | **Correlation**      | QOG     |                                                              | Revisions #1                        |
|    |                      |         | Correlation coefficients:  `corr`, `pwcorr`, `mkcorr`        |                                     |
|    |                      |         | Correlation matrixes:      `sc`, `gr mat`                    |                                     |
|    |                      |         |                                                              |                                     |
| 8  | **Regression**       | QOG     |                                                              | Template #2                         |
|    |                      |         | Least squares:  `reg`, `i.`, `predict`, `rvfplot`            |                                     |
|    |                      |         | Visualization:             `lfit`, `lfitci`, `lowess`        |                                     |
|    |                      |         |                                                              |                                     |
| 9  | **Linear regression** | ESS    |                                                              | __Paper #2__                        |
|    |                      |         | Standardized coefficients: `beta`                            |                                     |
|    |                      |         | Model interpretation:      `leanout`, `estout`               |                                     |
|    | __Draft #2__         |         |                                                              |                                     |
| 10 | **Logistic regression** | ESS  |                                                              | Feedback #2                         |
|    |                      |         | Odds ratios:             `tabodds`                           |                                     |
|    |                      |         | Marginal effects:        `logit`, `ologit`                   |                                     |
|    |                      |         |                                                              |                                     |
| 11 | **Diagnostics**      | QOG     |                                                              | Revisions #2                        |
|    |                      |         | Residuals:                  `rsta`, `avplot`                 |                                     |
|    |                      |         | Interactions:               `vif`, `collin`, `c.`, `#`       |                                     |
|    |                      |         |                                                              |                                     |
| 12 | **Specification**    | GSS     |                                                              | Template #3                         |
|    |                      |         | Marginal effects: `margins`, `marginsplot`                   |                                     |
|    |                      |         | Panel effects: `xtset`,  `xtreg`, `xtlogit`, `re`, `fe`      |                                     |
|    |                      |         |                                                              |                                     |
|    | __Final paper__      |         |                                                              |                                     |
| 13 |                      |         |                                                              | __Paper #3__                        |

Note: the `repl` command is still in the works.

[projects]: http://goo.gl/fvd3L
[readings]: http://f.briatte.org/teaching/quanti/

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
* SAMPLING ERROR
* EXPORT RESULTS
* END

~ 380 lines