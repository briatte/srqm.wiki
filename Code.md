## Timeline

| #  | Topics           | Data    | Essential commands                                           | Projects                            |
|:---|:-----------------|---------|:-------------------------------------------------------------|:------------------------------------|
| 1  | **Introduction** |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | [Setup](readings) (1/2)             |
|    |                  |         | File navigation:      `browse`, `doedit`                     | __Elect delegate__                  |
|    |                  |         | Command execution:    `do`, `run`, `log`                     |                                     |
|    |                  |         | Command installation: `adopath`, `ssc install`               |                                     |
| 2  | **Datasets**     | NHIS    | Data load:            `use`, `clear`, `svyset`               | [Setup](readings) (2/2)             |
|    |                  |         | Data description:     `lookfor` `d`, `codebook`              | __Set coursework__                  |
|    |                  |         | Missing values:       `count`, `li`, `in`, `misstable`       |                                     |
|    |                  |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           |                                     |
| 3  | **Variables**    | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | [Projects][Projects] (1/3)          |
|    |                  |         | Tabulating:           `tab, gen()`, `tab, sum()`, `table`    | Deadlines, keywords, draft groups   |
|    |                  |         | Recoding:             `gen`, `clonevar`, `ren`, `replace`    |                                     |
|    |                  |         | Encoding:      `la`, `recode`, `irecode`, `decode`, `encode` |                                     |
| 4  | **Distributions** | NHIS   | _Review: data management_                                    | [Projects][projects] (2/3)          |
|    |                   |        | Density:              `hist`, `kdensity`, `gr hbox`          | Template #1, examples, final groups |
|    |                   |        | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` |                                     |
| 5  | **Estimation**   | NHIS    | _Review: distributions and variable transformation_          | [Projects][projects] (3/3)          |
|    |                  |         | Confidence intervals: `ci`, `prop`, `serrbar`                | __Paper #1__; sharing; final projects |
|    |                  |         | Project tools:        `stab`, `repl`                         |                                     |
| 6  | **Comparison**   | ESS     | _Review: estimation and inference_                           | Feedback #1                         |
|    |                  |         | Comparing means:    `ttest`, `prtest`, `gr dot`, `gr bar`    |                                     |
|    |                  |         | Proportions:        `chi2`, `tabchi`, `V`, `spineplot`       |                                     |
| 7  | **Correlation**  | QOG     | _Review: comparison and significance tests_                  | Revisions #1                        |
|    |                  |         | Correlation coefficients:  `corr`, `pwcorr`, `mkcorr`        |                                     |
|    |                  |         | Correlation matrixes:      `sc`, `gr mat`                    |                                     |
| 8  | **Modelling**    | QOG     | _Review: correlation and significance tests_                 | Template #2                         |
|    |                  |         | Least squares:  `reg`, `i.`, `predict`, `rvfplot`            |                                     |
|    |                  |         | Visualization:             `lfit`, `lfitci`, `lowess`        |                                     |
| 9  | **Linear regression**   | ESS | _Review: linear fitting_                                  | __Paper #2__                        |
|    |                         |     | Standardized coefficients: `beta`                         |                                     |
|    |                         |     | Model interpretation:      `leanout`, `estout`            |                                     |
| 10 | **Logistic regression** | ESS | _Review: regression modelling_                            | Feedback #2                         |
|    |                         |     | Odds ratios:             `tabodds`                        |                                     |
|    |                         |     | Marginal effects:        `logit`, `ologit`                |                                     |
| 11 | **Diagnostics**  |        QOG | _Review: linear and logistic regression_                  | Revisions #2                        |
|    |                  |            | Residuals:                  `rsta`, `avplot`              |                                     |
|    |                  |            | Interactions:               `vif`, `collin`, `c.`, `#`    |                                     |
| 12 | **Final paper**  |        GSS | _Review: Linear and logistic regression_                  | Template #3                         |
|    |                  |            | Marginal effects: `margins`, `marginsplot`                |                                     |
|    |                  |            | Panel effects: `xtset`,  `xtreg`, `xtlogit`, `re`, `fe`   |                                     |
| 13 |                  |            |                                                           | __Paper #3__                        |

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
* EXPORT RESULTS
* END

~ 340 lines