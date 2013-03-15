The typical structure goes like this:

- __PROLOGUE__
  - header
  - setup
- __DATA DESCRIPTION__
  - `use`
  - _Dependent variable_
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
- __END__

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

## `week6.do`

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

~ 260 lines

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

~ 290 lines