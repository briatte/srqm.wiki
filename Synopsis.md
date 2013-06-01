This page has more details than the [course webpage](http://f.briatte.org/teaching/quanti/) about the course contents.

| #  | Session (# of slides)| Data    | Essential commands                                           | Textbook readings    |
|:---|:---------------------|---------|:-------------------------------------------------------------|:---------------------|
| 1  | **[Introduction](Synopsis#week1do)** (24)|         | Folder navigation:    `cd`, `ls`, `mkdir`                    | F & T, ch. 1         |
|    | The topic            |         | File navigation:      `browse`, `doedit`                     | Urdan, ch. 1 |
|    | The course           |         | Command execution:    `do`, `run`, `log`                     | |
|    | Notes                |         | Command installation: `adopath`, `ssc install`, `srqm`       | |
| 2  | **[Datasets](Synopsis#week2do)**     (25)| NHIS    | Data load:            `use`, `clear`, `svyset`               | [Data `README` file][data] |
|    | Data sources         |         | Data description:     `lookfor` `d`, `codebook`              | Dataset documentation |
|    | Data structure       |         | Missing values:       `count`, `li`, `in`, `misstable`       | [Stata tutorials](http://f.briatte.org/teaching/quanti/) |
|    | Data exploration     |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           | |
| 3  | **[Variables](Synopsis#week3do)**     (7)| WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | F & T, ch. 2.1–2.4   |
|    | Definitions          |         | Tabulating:           `tab, gen()`, `tab, sum()`, `table`    | Urdan, ch. 2-3       |
|    | Issues               |         | Recoding:             `gen`, `clonevar`, `ren`, `replace`    | |
|    | Recoding             |         | Encoding:      `la`, `recode`, `irecode`, `decode`, `encode` | |
| 4  | **[Distributions](Synopsis#week4do)** (15)| NHIS    | Density:              `hist`, `kdensity`, `gr hbox`          | F & T, ch. 2.5–2.6   |
|    | Histograms           |         | Normality:            `symplot`, `pnorm`, `qnorm`            | Urdan, ch. 4-5       |
|    | Descriptors          |         | Transformations:      `gladder`                              | |
|    | Normal distribution  |         | Confidence intervals: `ci`, `prop`, `serrbar`                | |
| 5  | **[First draft](Synopsis#week5do)**  ( )| NHIS    |                                                              | F & T, ch. 5         |
|    |                      |         | Review of essential commands                                 | Urdan, ch. 6-7       |
|    |                      |         | Summary statistics tables: `stab`                            | |
|    |                      |         |                                                              | |
| 6  | **[Comparison](Synopsis#week6do)**       | ESS     |                                                              | F & T, ch. 6-7       |
|    | Estimation           |         | Comparing means:    `ttest`, `prtest`, `gr dot`, `gr bar`    | Urdan, ch. 9 and 14  |
|    | Significance         |         | Proportions:        `chi2`, `tabchi`, `V`, `spineplot`       | |
|    | Tests                |         |                                                              | |
| 7  | **[Correlation](Synopsis#week7do)**      |         |                                                              | F & T, ch. 6-7       |
|    | Scatterplots         |         | Correlation coefficients:  `corr`, `pwcorr`, `mkcorr`        | Urdan, ch. 9 and 14  |
|    | Graph matrixes       |         | Correlation matrixes:      `sc`, `gr mat`                    | |
|    |                      |         |                                                              | |
| 8  | **[Regression](Synopsis#week8do)**       | QOG     |                                                              | F & T, ch. 4         |
|    | Least squares        |         | Least squares:      `reg`, `i.`, `predict`, `rvfplot`        | Urdan ch. 13         |
|    | Specification        |         | Visualization:      `lfit`, `lfitci`, `lowess`               | |
|    | Residuals            |         |                                                              | |
| 9  | **[Revised draft](Synopsis#week9do)**    | QOG     |                                                              | F & T, ch. 8.1-8.2, 10.1 |
|    |                      |         | Review of essential commands                                 | |
|    |                      |         | Model interpretation:      `leanout`, `estout`               | |
|    |                      |         |                                                              | |
| 10 | **[Linear regression](Synopsis#week10do)**| ESS     |                                                              | F & T, ch. 9.1-9.2, 11 |
|    | Net effects          |         | Residuals:                 `rsta`, `rvpplot`, `avplot`       | |
|    | Diagnostics          |         | Specification:             `b`, `vif`, `c.`, `#`             | |
|    | Interactions         |         |                                                              | |
| 11 | **[Logistic regression](Synopsis#week11do)** | ESS  |                                                              | F & T, ch. 12.1-12.3, 13.1-13.3 |
|    | Log-link functions   |         | Odds ratios:           `tabodds`                             | |
|    | Specification        |         | Specification:         `logit`, `ologit`, `linktest`         | |
|    | Diagnostics          |         |                                                              | |
| 12 | **[Final paper](Synopsis#week12do)**      | GSS     |                                                              | Everything not read so far |
|    |                      |         | Marginal effects: `margins`, `marginsplot`                   | |
|    |                      |         | Extensions: `vce(cluster)`, `bootstrap`, and some demos      | |
|    |                      |         |                                                              | |

[data]: https://github.com/briatte/srqm/blob/master/data/README.md

__Note:__ the final deadline is usually one week after the last week of class.

The typical code structure for the course do-files contains the following elements:

- PROLOGUE
  - header
  - setup
- DATA DESCRIPTION
  - `use`
  - _Dependent variable_
  - _Breakdowns_ (if any)
  - _INDEPENDENT VARIABLES_
  - _FINALIZING_ (`misstable`, subsetting)
  - _Normality_
  - _Export summary statistics_
- ASSOCIATION TESTS
  - (#) DV-IV relationships
  - (#) IV-IV relationships
  - _Covariates_
- REGRESSION MODELS
  - (#) Models with DV
  - _Models with covariates_
  - _Export regression results_
- END

Approximate do-file lengths:

* Week 1: ~ 600 (Stata basics)
* Weeks 2-5: 400 (data, distributions)
* Weeks 6-8: 300 (association tests)
* Weeks 9-12: 500-600 (linear and logistic regression models)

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

~ 380 lines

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
* EXPORT SUMMARY STATISTICS
* END

~ 380 lines

## `week6.do`

_Note:_ the length is correct, but the large header should be replaced by in-code explanations.

* DATA DESCRIPTION
  * Dependent variable: Justifiability of torture in event of preventing terrorism
  * Subsetting
* SIGNIFICANCE TESTS
  * IV: Age
  * IV: Gender
  * IV: Income deciles
  * IV: Education
  * IV: Religious faith
  * IV: Political positioning
  * IV: Media exposure
* END

~ 300 lines

# `week7.do`

* DATA DESCRIPTION
  * Finalized sample
* CORRELATION
  * (1) Fertility rates and schooling years
  * (2) Schooling years and (log) Gross Domestic Product
  * (3) Corruption and human development
  * (4) Female government ministers and corruption
* SCATTERPLOTS
  * Scatterplot matrixes
  * Scatterplots with marker labels
  * Scatterplots with histograms
  * Scatterplots with smoothed lines
* END

~ 300 lines

# `week8.do`

_Note_: continues `week7.do`.

* REGRESSION MODELS
  * (1) Fertility Rates and Schooling Years
  * Plotting regression results
  * Small multiples
  * Fitting a transformed IV
  * (2) Fertility Rates and (Log) Gross Domestic Product
  * Fitting 'lin-log' equations
  * (3) Corruption and Human Development
  * Fitting a quadratic term
  * (4) Fertility and Democracy
  * Fitting a dummy predictor
  * (5) Fertility and Women's Rights
  * Fitting a categorical predictor
* END

~ 300 lines

# `week9.do`

* DATA DESCRIPTION
  * Subsetting
  * Export summary statistics
* ASSOCIATION TESTS
* REGRESSION MODELS
  * Simple linear regressions
  * Multiple linear regression
  * Standardised ('beta') coefficients
  * Dummies (categorical variables)
* REGRESSION DIAGNOSTICS
  * (1) Standardized residuals
  * (2) Heteroskedasticity
  * (3) Variance inflation and interaction terms
* EXPORT MODEL RESULTS
* END

~ 500 lines

# `week10.do`

_Note:_ actually Week 11 in the course syllabus and synopsis.

* DATA DESCRIPTION
  * DV: Allow many/few immigrants of different race/ethnic group from majority
  * IVs: age, gender, country of birth, education, income, left-right scale
  * Export summary statistics
* ASSOCIATION TESTS
* REGRESSION MODELS
  * Linear regression
  * Logistic regression
  * Marginal effects
  * Sensitivity analysis
  * Export model results
* END

~ 350 lines (missing explanations and linktest, bring up to 500)

# `week11.do`

_Note:_ actually Week 10 in the course syllabus and synopsis.

~ 600 lines

# `week12.do`

~ 600 lines