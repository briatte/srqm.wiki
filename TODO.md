## Stata Guide v.2, outline

- Introduction (logistics, setup)
   - Stata Guide (1) session 1: topic, Stata, setup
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

## Stata Guide v.2, detail

(Half-updated from last meeting with Ivo, needs more work.)

### Chapter 1

Prologue.

1. __The topic__: quantitative methods; course outline; this guide.
2. __Stata__: statistical software; command line programming; writing scripts (do-files).
3. __Course setup__: teaching material; working directory; course setup.

### Chapter 2

Introduction: __data structure__.

1. Essential skills: __data exploration__; variable types, missing values and conditional operators, recoding
2. __Additional skills__: conversion, merge, rescaling
3. __Advanced skills__: survey weights, reshaping, aggregation

### Chapter 3

Introduction: …

1. __Descriptive statistics__: central tendency, dispersion, export summary stats tables
2. Visualizing distributions: __histograms__; facets, quantiles, normality
3. __FIRST DRAFT__

### Chapter 4

Introduction: estimation; significance of significance tests

1. __Confidence intervals__: CLT, LLN, 95% CI
2. __Hypothesis tests__: null hypothesis, means, proportions
3. __Nonparametric tests__: crosstabulations, Chi-squared test, odds ratio

### Chapter 5

Introduction: linear fits.

1. __Correlation__: visualization, measure, export
2. __Least squares__: simple linear regression (section from draft)
3. __REVISED DRAFT__

### Chapter 6

Introduction: linear models.

1. (section from draft)
2. (section from draft) 
3. (section from draft) 

### Chapter 7

Introduction: log-link functions.

1. …
2. …
3. …

### Chapter 8

Final paper guidelines.

For book:

1. Cluster analysis: PCA/MCA
2. Enhanced models: longitudinal, multilevel
3. Other units: spatial dyads, network nodes

* * *

(older list)

## Wiki

Find a way to migrate wiki pages where it makes most sense:

* R to `ida`
* Stata to `srqm`
* else to website (incl. data, viz, math, stats books)

## Code

- add exp() and lowess

## For Part II

- http://www.kenbenoit.net/courses/iqrm/IQRM_Week7_Comparing.pdf
- http://personalpages.manchester.ac.uk/staff/mark.lunt/stats/4_Hypothesis_testing_and_power/practical.pdf
- http://gabrielr.bol.ucla.edu/soc210a_f09/w6.pdf
- http://gabrielr.bol.ucla.edu/soc210a_f09/w7.pdf
- http://faculty.washington.edu/cadolph/321/321lec8.pdf

## Week 11: `logit` models

- http://www.stata.com/capabilities/logistic-regression/
- http://data.princeton.edu/wws509/stata/c3s8.html

1. `predict` Pearson residuals: `rsta`
2. `collin` instead of vif? no: `vif, uncentered`
3. `lroc` along with `linktest`?
4. `ologit`

- http://personalpages.manchester.ac.uk/staff/mark.lunt/stats/7_Binary/slides.pdf
- ... and http://people.umass.edu/~biep640w/pdf/5.%20%20Logistic%20Regression%20Diagnostics.pdf

    cap net install collin, from("http://www.ats.ucla.edu/stat/stata/ado/analysis/")

(Nah, probably unnecessary.)

## Week 12: Count models (?)

- http://www.dartmouth.edu/~blnchflr/papers/02_sjoe002.pdf
- http://www.ats.ucla.edu/stat/stata/dae/nbreg.htm
- http://www.soc.umn.edu/~knoke/pages/NotesS8811_LogisticRegression2011.pdf
- http://data.princeton.edu/wws509/stata/overdispersion.html

## Emails

1. A0 setup: bring laptop and empty USB key
2. A1 instructions, FAQ, feedback and grade
3. A2 instructions, FAQ, feedback and grade
4. A3 instructions, FAQ, feedback and grade